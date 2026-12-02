# Aula 06 — Técnicas III: teste de segurança

Conhecimentos: 1.4.5 Segurança · CT1, CT4 · Socioemocional: pensamento analítico.
Slides: repositório `teste-software-aula-06`. Pesquisa: agy (`pesquisa/pesquisa-agy.md`). Ferramenta: só o teste visual do DEV CODE.
Site-alvo: versões `inseguro` (falhas propositais) e `seguro` do Escola Nota10. **Testes só no laboratório.**

| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Teste de segurança | embaralhar + Ken Burns |
| 2 | revisao | Revisão da Aula 05 | quiz (3) |
| 3 | etica | Regra nº 1: autorização · art. 154-A CP (Leis 12.737/2012 e 14.155/2021) | passos |
| 4 | gancho | Funciona perfeitamente e qualquer um vê as notas | impacto |
| 5 | cia | Confidencialidade, integridade, disponibilidade | clique revela exemplo |
| 6 | owasp | OWASP Top 10:2025 (destaque A01, A05, A07) | passos |
| 7 | acesso | Abrir alunos.html sem login (inseguro × seguro) | rodar caso |
| 8 | front | O navegador não é cofre: validar no servidor | passo |
| 9 | quiz1 | Ética, CIA, controle de acesso, front-end | quiz (4) |
| 10 | login | Enumeração e força bruta | login interativo inseguro × seguro |
| 11 | authdc | Casos: mensagem genérica, bloqueio após 3 erros | rodar caso |
| 12 | impacto2 | E se o nome do aluno for um código? | impacto |
| 13 | xss | XSS (simulado, nada executa no slide) | salvar inseguro × seguro |
| 14 | xssdc | Caso XSS: Verificar título não virou HACKEADO | rodar caso |
| 15 | sql | Injeção de SQL e consulta parametrizada (conceito; Juice Shop) | 3 botões |
| 16 | quiz2 | Enumeração, força bruta, XSS | quiz (4) |
| 17 | outras | Checklist: senha visível, LGPD, erro detalhado, https, sair, campos | passos |
| 18 | ferramentas | OWASP ZAP, Burp, Juice Shop, DEV CODE (regressão de segurança) | pop |
| 19 | relato | Relato de vulnerabilidade responsável | ficha |
| 20 | resumo | Falha → caso no DEV CODE → verificação | linhas |
| 21 | quizfinal | 5 questões | quiz + confete |
| 22 | pratica | Suíte Segurança + relato | passos |
| 23 | fim | Segurança não é recurso. É requisito. | digitar |

Código de teste do XSS (só no laboratório): `<img src=x onerror="document.title='HACKEADO'">` — inofensivo, só troca o título.
Correção feita no site: todas as versões agora escapam o nome na lista (antes, a v1 também estava vulnerável sem querer); só a `inseguro` mantém o XSS.
Imagens (codex): capa, porta, etica, xss, escudo.
