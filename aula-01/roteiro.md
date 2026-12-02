# Aula 01 — Por que testar? (Definição e tipos)

Conhecimentos: 1.1 Definição · 1.2 Tipos (funcionais / não funcionais) · CT1 · Socioemocional: pensamento analítico.
Slides: repositório `teste-software-aula-01` (index.html, img/, deck/).

| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Por que testar? | embaralhar + Ken Burns |
| 2 | gancho | Avião sem software testado? | votação da turma |
| 3 | ariane | Ariane 5: 37 s, ~US$ 370 mi | contador |
| 4 | numeros | CrowdStrike 8,5 mi PCs · Knight 45 min/US$ 460 mi · CISQ US$ 2,41 tri | contadores |
| 5 | cacabug | Encontrar 3 bugs num código Python | clique nas linhas |
| 6 | roteiro | Agenda | passos |
| 7 | definicao | Myers + ISTQB | passos |
| 8 | edf | Erro → defeito → falha | passos |
| 9 | quiz1 | 3 questões erro/defeito/falha | quiz |
| 10 | vv | Verificação × validação (Boehm) | entradas laterais |
| 11 | principios | 7 princípios ISTQB | passos |
| 12 | quiz2 | 4 questões princípios | quiz |
| 13 | impacto | “Funciona” é suficiente? | impacto |
| 14 | funcional | O QUE o sistema faz | passos |
| 15 | naofuncional | COMO o sistema faz | passos |
| 16 | iso | 9 características ISO/IEC 25010:2023 | pop escalonado |
| 17 | classifica | Jogo F ou NF (10 requisitos) | jogo com placar |
| 18 | custo | Regra 1-10-100 | barras animadas |
| 19 | quizfinal | 5 questões | quiz + confete |
| 20 | desafio | Prática em duplas: detetives de bugs | passos |
| 21 | fim | Testar é pensar como quem quer quebrar | digitar |

Imagens (codex / gpt-image): capa, foguete, funcional, naofuncional, detetive.

## Revisão 2026-12-02 — foco DEV CODE
Por decisão da professora, a aula usa **só o teste visual do DEV CODE** (estilo Selenium IDE). Exemplos em pytest/Jest/Playwright/GitHub Actions foram trocados por réplicas da tela de teste do DEV CODE (`deck/devcode.css` + `deck/devcode.js`) e pelo site-alvo **Escola Nota10** (`tsf-site-pratica`). Ver `specs/01-devcode-teste-de-software.md`.
- Slide 5 (cacabug): réplica interativa da calculadora "bugado" (4 bugs, 1 não funcional). Novo slide "devcode": caso de login no DEV CODE. Prática: explorar o bugado + gravar o 1º caso.
