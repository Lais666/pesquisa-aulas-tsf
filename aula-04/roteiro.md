# Aula 04 — Técnicas I: regressão e teste paralelo

Conhecimentos: 1.4.1 Regressão · 1.4.6 Paralelo · CT1, CT4 · Socioemocional: autonomia.
Slides: repositório `teste-software-aula-04`. Pesquisa: agy (`pesquisa/pesquisa-agy.md`).

| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Regressão e teste paralelo | embaralhar + Ken Burns |
| 2 | revisao | Revisão da Aula 03 | quiz (3) |
| 3 | gancho | Consertou um bug, criou dois | impacto + imagem |
| 4 | definicao | Regressão (ISTQB) e suas causas | passos |
| 5 | reteste | Reteste (confirmação) × regressão | entradas laterais |
| 6 | simulador | v1 → v2 (regressão) → v3 (corrigida) | rodar suíte com luzes |
| 7 | quando | Gatilhos para rodar regressão | pop |
| 8 | selecao | Tudo, risco, impacto, prioridade, smoke | passos + barra de custo |
| 9 | mapa | Grafo de dependências: o que retestar | clique no módulo |
| 10 | quiz1 | Reteste, regressão, impacto, smoke | quiz (4) |
| 11 | marcadores | pytest markers, -m, --lf, -k | passos |
| 12 | ci | GitHub Actions rodando a suíte | passo |
| 13 | flaky | Testes instáveis: causas e tratamento | rodar 10× |
| 14 | impacto2 | 2.000 testes em fila: 40 min | impacto |
| 15 | corrida | Serial × 4 workers (pytest -n auto) | corrida animada |
| 16 | indep | Independência para rodar em paralelo | entradas laterais |
| 17 | sistemas | Teste paralelo de sistemas (antigo × novo) | passos |
| 18 | comparador | Comparar saídas da migração do boletim | botão comparar |
| 19 | resumo | Regressão × execução paralela × paralelo de sistemas | linhas por passo |
| 20 | quizfinal | 5 questões | quiz + confete |
| 21 | pratica | Marcadores, testes de regressão, xdist, CI | passos |
| 22 | fim | O bug que já aconteceu não pode voltar | digitar |

Imagens (codex): capa, conserto, esteira, paralelo.

## Revisão 2026-12-02 — foco DEV CODE
Por decisão da professora, a aula usa **só o teste visual do DEV CODE** (estilo Selenium IDE). Exemplos em pytest/Jest/Playwright/GitHub Actions foram trocados por réplicas da tela de teste do DEV CODE (`deck/devcode.css` + `deck/devcode.js`) e pelo site-alvo **Escola Nota10** (`tsf-site-pratica`). Ver `specs/01-devcode-teste-de-software.md`.
- Simulador com URL base v1/v2/v3; "Organizando a regressão" (Smoke/Regressão, Executar caso·suíte·tudo, Pular); "Relatório" do DEV CODE no lugar do GitHub Actions; flaky com causas do DEV CODE; Selenium Grid no slide de execução paralela; independência pela sessão compartilhada; comparador antigo × novo do Escola Nota10 (6, 8, 4).
