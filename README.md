# 🧪 QA Agents Toolkit

Conjunto de subagentes e skills do [Claude Code](https://claude.com/claude-code) que cobrem o ciclo de QA de ponta a ponta: montar uma suíte Playwright do zero, escrever testes, explorar a aplicação atrás de bugs, triar falhas e gerar release notes.

Nasceu do meu dia a dia como QA: as tarefas que eu repetia em todo projeto viraram agentes que posso levar para qualquer repositório.

> **Exemplo real:** a suíte [catpoker_automacao_playwright](https://github.com/Yurimatheussd/catpoker_automacao_playwright) foi construída com esses agentes, testando o [Cat Poker](https://github.com/Yurimatheussd/catPoker), uma aplicação em tempo real (WebSocket) rodando em produção.

## Fluxo

```text
/bootstrap-automation  →  /write-tests  →  /explore  →  /bug-report  →  /release-notes
   monta a suíte          cobre fluxos     caça bugs      documenta       resume o ciclo
```

## Agentes

| Agente | Skill | O que faz |
| --- | --- | --- |
| `automation-bootstrapper` | `/bootstrap-automation` | Monta do zero uma suíte Playwright (TypeScript) para qualquer site, a partir da URL e dos dados de login: config, Page Objects, mapa de seletores, documentação e testes smoke. |
| `test-writer` | `/write-tests` | Escreve ou atualiza specs Playwright em uma suíte existente. |
| `explorer` | `/explore` | Faz teste exploratório livre na aplicação, procurando casos extremos que os testes roteirizados não cobrem. Registra os achados em `reports/exploratory/`. |
| `bug-hunter` | `/bug-report` | Analisa falhas de teste e achados de exploração e gera relatórios de bug estruturados, com severidade, em `reports/bugs/`. |
| `release-notes-writer` | `/release-notes` | Gera release notes do ciclo com cobertura, resultado da execução, bugs encontrados e corrigidos e uma recomendação final (liberar, liberar com ressalvas ou não liberar). |

## Como usar

Requisitos: [Claude Code](https://claude.com/claude-code) e Node.js (para o Playwright).

```bash
git clone https://github.com/Yurimatheussd/qa-agents-toolkit.git
cp -r qa-agents-toolkit/.claude/agents qa-agents-toolkit/.claude/skills seu-projeto/.claude/
```

Depois, dentro do seu projeto, é só chamar a skill no Claude Code:

```text
/bootstrap-automation https://meu-site.com
/explore área de checkout
/bug-report
```

Os agentes perguntam o que faltar (URL, login, ambiente, fluxos prioritários) antes de mexer em arquivos. Senhas nunca são digitadas no chat: ficam em um `.env` local.

## Licença

[MIT](LICENSE)

---

## English

[Claude Code](https://claude.com/claude-code) subagents and skills covering the QA cycle end to end: scaffold a Playwright (TypeScript) suite from scratch, write tests, run exploratory testing, triage failures and generate release notes.

**Real example:** [catpoker_automacao_playwright](https://github.com/Yurimatheussd/catpoker_automacao_playwright), built with these agents against [Cat Poker](https://github.com/Yurimatheussd/catPoker), a real-time (WebSocket) app running in production.

| Agent | Skill | What it does |
| --- | --- | --- |
| `automation-bootstrapper` | `/bootstrap-automation` | Scaffolds a new Playwright suite for any site from its URL and login details. |
| `test-writer` | `/write-tests` | Writes or updates Playwright specs in an existing suite. |
| `explorer` | `/explore` | Runs free-form exploratory testing, hunting for edge cases scripted tests miss. |
| `bug-hunter` | `/bug-report` | Turns test failures and exploratory findings into structured bug reports. |
| `release-notes-writer` | `/release-notes` | Summarizes coverage, results and bugs for a test cycle, with a release recommendation. |

**Usage:** copy `.claude/agents/` and `.claude/skills/` into your project and call the skills from Claude Code.
