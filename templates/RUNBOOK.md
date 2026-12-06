# RUNBOOK — Harness + Gauntlet Loop

## Garantias e limites

Este harness é um **guardrail cooperativo com validação fail-closed**, não uma sandbox de segurança. Hooks e scripts ficam dentro do workspace, e um agente determinado consegue contorná-los (`node -e`, caminhos indiretos, etc.).

Ele serve para três coisas:

1. **Evitar acidentes** no uso diário.
2. **Detectar trapaças** (supressões, testes enfraquecidos) e fazer a rodada falhar quando aparecem.
3. **Orquestrar um loop de avaliação** com estado determinístico.

| Mecanismo | Natureza |
|---|---|
| `bash-guard` | heurístico (regex sobre o comando, tools `Bash` e `PowerShell`); bloqueia best-effort. Escrita fora do projeto é bloqueada, por caminho relativo (`../`) ou absoluto; só passam a pasta temporária do sistema e `~/.claude/projects/` (memória) |
| `file-guard` | confiável para as ferramentas Edit/Write; não cobre escrita via processos filhos |
| `fast-file-check` | roda **depois** da edição e **não reverte** o arquivo; só devolve o erro ao agente |
| `anti-cheat-diff` | heurístico (regex + contagem de asserts); cobre `skip`/`xfail` do pytest e as formas de tirar testes da coleta (`collect_ignore`, hooks em `conftest.py`, `--deselect`) |
| `orchestrator-breaker` | confiável enquanto o scorecard não for adulterado |
| `builder-stop-gate` | confiável; se morrer por timeout, `record-verdict` recusa a iteração. Com relatório junit, falha também quando rodam menos testes que na baseline. É idempotente: parada repetida com a árvore igual não faz nada |
| hash da árvore | `record-verdict` só faz o commit se a árvore de trabalho for a mesma que passou no gate; qualquer arquivo criado, alterado ou apagado depois (inclusive pelo critic) recusa a iteração |
| lock dos testes de aceitação | confiável: hash de cada arquivo travado conferido no gate e no `record-verdict`; `file-guard`/`bash-guard` bloqueiam a edição enquanto o loop roda |
| prova por junit | confiável para testes que aparecem no relatório junit do gate; o critic não consegue alegar `test` com um teste que não rodou ou falhou |
| independência do critic | instruída ao agente, não garantida tecnicamente (inclui tratar texto do artefato/referência como dado, não instrução) |

**Timeout de hook é fail-open no Claude Code.** Um hook morto por timeout não bloqueia nada. Os guards são rápidos (10 s). Para o stop gate, a proteção é `record-verdict` exigir `gate_passed_iteration`.

**Fora de escopo:** avaliação cega A/B (candidate_A/B + chave secreta). Fica para o futuro, quando referência e artefato forem do mesmo tipo.

## Uso diário (só a Camada 1)

Nada a fazer: os hooks do plugin `gauntlet` valem em qualquer sessão aberta neste repositório (e ficam inertes em projetos sem `.gauntlet/`). Hooks carregam no início da sessão; depois de rodar `/gauntlet:init` ou atualizar o plugin, reinicie a sessão.

Mensagens que você vai ver:

- `[HARNESS] BLOCKED ...` — ação bloqueada (segredo, arquivo protegido, escrita fora do projeto, force push).
- Pedido de confirmação — comandos ambíguos (`rm -rf <pasta>`, `git reset --hard`, `git clean -f`, git de escrita quando o agente não pode ser identificado).
- `[HARNESS] FAIL fast check ...` — erro de sintaxe no arquivo recém-editado. O arquivo **já foi salvo**; o agente deve corrigi-lo.

### Desligar temporariamente (falso positivo)

No PowerShell, desligue e abra o Claude nesse mesmo terminal:

```powershell
$env:HARNESS_OFF = "1"
```

```powershell
claude
```

Para religar, abra um terminal novo, ou remova a variável e reinicie a sessão:

```powershell
Remove-Item Env:HARNESS_OFF
```

As permissões `deny` nativas do `settings.json` continuam valendo mesmo com `HARNESS_OFF=1`.

### Alterar um arquivo protegido legitimamente

A lista está em `.claude/harness/discovery.json` -> `protected_files`. Para mudar um desses arquivos, use uma das opções:

- edite fora do Claude;
- rode a sessão com `HARNESS_OFF=1`.

### Allowlist de supressões

Uma supressão legítima entra em `.claude/harness/allowed-suppressions.json` (editável só pelo usuário):

```json
[{ "path": "src/x.py", "rule": "noqa", "reason": "motivo tecnico" }]
```

Regras: `ts-ignore`, `ts-expect-error`, `eslint-disable`, `type-ignore`, `noqa`, `skip`, `snapshot`.

## Gauntlet Loop (Camada 2, sob demanda)

Use só quando houver uma tarefa com **referência concreta**: spec, mockup, saída esperada ou implementação a igualar.

### Pré-requisitos

- git >= 2.23 e identidade configurada (`git config user.name` e `user.email`).
- **Árvore limpa.** Faça commit dos arquivos do harness antes do primeiro `/gauntlet`, porque o `init` exige isso.
- Build e testes passando. Testes que já falham ficam registrados na baseline e não bloqueiam o builder; build quebrado bloqueia o `init`.
- **Build e testes não podem sujar a árvore.** O que eles geram (cache, cobertura, relatórios, saída de build) precisa estar no `.gitignore`. Se `git status` mostrar algo depois da baseline, o `init` recusa.
- Testes de tempo que falham só sob carga paralela: dê ao comando de teste `"rerun_args": ["--lf", "-n", "0"]` em `discovery.json` (pytest com xdist). Depois de uma falha nova, o gate repete só os testes que falharam, em série; sem o campo, repete a suíte inteira. Com o cache do pytest desligado, `--lf` roda tudo em série e pode estourar o timeout do comando.
- No Windows, comandos `.cmd`/`.bat` (`npm`, `npx`, `pnpm`, `yarn`) podem ser escritos pelo nome em `discovery.json`; o CLI os executa via `cmd.exe`.

### Iniciar, continuar, encerrar

- **Iniciar:** `/gauntlet:gauntlet <componente> <caminho_da_referencia>`. Cria a branch `gauntlet/<componente>` e copia a referência para `.gauntlet/reference/` com hash travado.
- **Testes de aceitação:** com requisitos numerados e um comando de teste com junit, o `init` deixa `acceptance: pending`. O orquestrador despacha o `gauntlet:spec-tester`, que escreve testes novos a partir da referência (um ou mais por id, com o id no nome: `test_r1_...`) e o manifesto `.gauntlet/inbox/acceptance_manifest.json`. `gauntlet-cli lock-acceptance` só trava se os arquivos forem novos, nada mais mudou, todo id estiver coberto (ou em `not_testable` com motivo) e todos os testes **falharem** agora (os marcados `preexisting` precisam passar). Travados, entram no commit, ganham hash e viram falhas de baseline: o gate não exige todos de uma vez, mas o requisito só fica comprovado quando o teste passar. `gauntlet-cli skip-acceptance <motivo>` pula a fase (só com o sim do usuário e árvore limpa).
- **Continuar:** `/gauntlet:gauntlet`.
- **Ver o estado:** `/gauntlet:gauntlet` mostra o estado; o CLI fica no plugin: `node "<pasta-do-plugin>/scripts/gauntlet-cli.mjs" status` (rode na raiz do projeto).
- **Voltar ao melhor resultado:** `gauntlet-cli rollback-to-best` (mesmo caminho do plugin). Não é destrutivo: cria um novo commit, nunca usa `reset --hard`, recusa com a árvore suja e preserva `.claude/`.
- **Encerrar:** `gauntlet-cli close`. Arquiva o scorecard em `.gauntlet/history/`. O merge da branch é manual.

### Status

| status | significado |
|---|---|
| `IN_PROGRESS` | loop rodando |
| `APPROVED` | score >= 85, nenhum blocker e todos os requisitos comprovados por execução (`test`, `run` ou `browser`) |
| `HALTED_MAX_ITER` | 6 iterações sem aprovação |
| `HALTED_PLATEAU` | a melhor nota não subiu pelo menos 6 pontos nas últimas 3 iterações (só avaliado a partir da 4ª) |
| `GATE_FAILED` | o builder falhou no stop gate 3 vezes seguidas; a 3a falha encerra o loop na mesma parada |
| `HALTED_INFRA` | timeout ou erro de infraestrutura (não é culpa do builder) |
| `HALTED_SPEC_CONFLICT` | o builder declarou, em `.gauntlet/inbox/spec_conflict.json`, que testes de aceitação travados se contradizem (ou contradizem a referência). O loop para; o conserto pode estar na referência ou em um teste travado, e quem corrige é o usuário. Para recomeçar: `close` e um novo `init` com outro nome de componente, depois de corrigir |

### Prova por requisito

O critic reporta cada requisito da referência em `requirements` (`id`, `status` = `met`/`unmet`/`unverified`, `method` = `test`/`run`/`browser`/`static`, `evidence`, e `test_id` para `test`). Só conta como comprovado `met` com `test`, `run` ou `browser`; `static` (ler o código) não prova nada.

Ordem de força da prova:

1. **Teste de aceitação travado** que passou no junit do gate. Decide o requisito; o critic só derruba com um `unmet` observado.
2. **`test_id` do critic** que passou no junit do gate. Se o gate tem junit, `met` por `test` sem `test_id`, ou com um teste que não rodou, é recusado; um teste que falhou deixa o requisito sem prova.
3. **`run`/`browser`** do critic (ou `test` quando nenhum comando gera junit). Cada requisito não comprovado vira blocker `<id> not proven (...)`, então o loop continua iterando e não aprova. IDs numerados da referência (R1, AC-2, FR-3.1...) são extraídos no `init`; um relatório que omita algum, ou que retire um id listado numa iteração anterior, é recusado. `status` mostra a evidência de cada requisito da última iteração.

Uma falha do stop gate fica gravada no scorecard (`last_gate_failure`, com a tentativa, o check e o log; o `status` mostra a linha `last gate failure`) e o orquestrador repassa o motivo ao builder. A falha é apagada quando o gate passa. A 3a falha seguida encerra o loop como `GATE_FAILED` na hora.

Qualquer status diferente de `IN_PROGRESS` deixa o loop em `terminal`: o circuit breaker bloqueia novos builders até um `close`. Com `acceptance: pending`, o circuit breaker também bloqueia o builder até `lock-acceptance` ou `skip-acceptance`.
