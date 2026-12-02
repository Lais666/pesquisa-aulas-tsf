# Aula 02 — Teste unitário (Níveis de teste I)

Conhecimentos: 1.3 Níveis · 1.3.1 Unitário · CT1, CT4 · Socioemocional: autogestão.
Slides: repositório `teste-software-aula-02`.

| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Teste unitário | embaralhar + Ken Burns |
| 2 | revisao | Revisão da Aula 01 | quiz (3) |
| 3 | carro | O carro não liga: onde está o defeito? | impacto + passo |
| 4 | niveis | 4 níveis de teste | passos |
| 5 | piramide | Pirâmide de testes (Cohn/Fowler) | passos de baixo p/ cima |
| 6 | unidade | O que é unidade (ISTQB: teste de componente) | passos |
| 7 | porque | Rápido, preciso, documenta, dá coragem | pop |
| 8 | aaa | Arrange-Act-Assert | destaque do código por passo |
| 9 | aovivo | Terminal pytest simulado com o bug da Aula 01 | botões rodar/corrigir |
| 10 | quiz1 | Níveis, pirâmide, AAA | quiz (4) |
| 11 | recursos | assert, pytest.raises, parametrize | passos |
| 12 | bordas | Jogo de valores-limite (0–10, ≥ 6) | clique nos valores |
| 13 | first | Princípios FIRST | passos |
| 14 | impacto | E se depende do banco? | impacto |
| 15 | dubles | Dummy, stub, spy, mock, fake | passos |
| 16 | mock | unittest.mock + assert_called_once_with | — |
| 17 | quiz2 | Dublês, FIRST, limites | quiz (4) |
| 18 | tdd | Red → Green → Refactor (Kent Beck) | passos |
| 19 | cobertura | 100% de cobertura ≠ sem bugs | barra animada |
| 20 | jest | pytest × Jest lado a lado | entradas laterais |
| 21 | quizfinal | 5 questões | quiz + confete |
| 22 | pratica | TDD da média em duplas | passos |
| 23 | fim | Código sem teste é código que você torce para funcionar | digitar |

Imagens (codex): capa, piramide, dubles, tdd.

## Revisão 2026-12-02 — foco DEV CODE
Por decisão da professora, a aula usa **só o teste visual do DEV CODE** (estilo Selenium IDE). Exemplos em pytest/Jest/Playwright/GitHub Actions foram trocados por réplicas da tela de teste do DEV CODE (`deck/devcode.css` + `deck/devcode.js`) e pelo site-alvo **Escola Nota10** (`tsf-site-pratica`). Ver `specs/01-devcode-teste-de-software.md`.
- AAA, "Rode o caso" (bugado × v1), Verificações, Isolar (componente-media.html), Cobertura de requisitos, Localizadores e Prática viraram DEV CODE.
