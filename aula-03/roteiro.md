# Aula 03 — Integração, sistema e aceitação (Níveis de teste II)

Conhecimentos: 1.3.2 Integração · 1.3.3 Sistema · 1.3.4 Aceitação · CT1, CT2 · Socioemocional: pensamento analítico.
Slides: repositório `teste-software-aula-03`.

| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Integração, sistema e aceitação | embaralhar + Ken Burns |
| 2 | revisao | Revisão da Aula 02 | quiz (3) |
| 3 | sonda | Mars Climate Orbiter (23/09/1999): lbf·s × N·s | passos |
| 4 | impacto1 | Peças boas ≠ sistema bom | impacto |
| 5 | niveis | Mapa dos 4 níveis | passos |
| 6 | integracao | Integração de componentes × de sistemas | passos |
| 7 | estrategias | Big bang, top-down, bottom-up, sanduíche | árvore SVG animada por botão |
| 8 | stubdriver | Stub × driver | entradas laterais |
| 9 | codint | pytest + Flask test client + SQLite em memória | passos |
| 10 | quiz1 | Integração e estratégias | quiz (4) |
| 11 | sistema | Teste de sistema | passos |
| 12 | e2e | Playwright (Python) + Selenium/Cypress | passos |
| 13 | sorvete | Pirâmide × casquinha de sorvete | passos |
| 14 | impacto2 | Quem diz que está pronto? | impacto |
| 15 | aceitacao | UAT, operacional, contratual, regulatório, alfa/beta | passos |
| 16 | alfabeta | Alfa × beta | entradas laterais |
| 17 | gherkin | Montar cenário Dado/Quando/Então | jogo de ordenação |
| 18 | classifica | Qual é o nível? (8 situações) | jogo com placar |
| 19 | tabela | Os 4 níveis lado a lado | linhas por passo |
| 20 | quizfinal | 5 questões | quiz + confete |
| 21 | pratica | Pirâmide do projeto + integração + Gherkin + Playwright | passos |
| 22 | fim | Software pronto é software aceito por quem usa | digitar |

Imagens (codex): capa, sonda, integracao, sistema, aceitacao.
Nota: custo do MCO omitido de propósito — a fonte oficial só dá US$ 235,9 mi para MCO + Mars Polar Lander juntos.

## Revisão 2026-12-02 — foco DEV CODE
Por decisão da professora, a aula usa **só o teste visual do DEV CODE** (estilo Selenium IDE). Exemplos em pytest/Jest/Playwright/GitHub Actions foram trocados por réplicas da tela de teste do DEV CODE (`deck/devcode.css` + `deck/devcode.js`) e pelo site-alvo **Escola Nota10** (`tsf-site-pratica`). Ver `specs/01-devcode-teste-de-software.md`.
- Stub/driver sem código; "Integração no DEV CODE" (login → cadastro → lista, sem Abrir página); "Teste de sistema no DEV CODE" (suíte Sistema); novo slide "Do Gherkin ao DEV CODE"; Prática no DEV CODE.
