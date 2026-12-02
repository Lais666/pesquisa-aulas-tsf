# Aula 05 — Técnicas II: performance, estresse e recuperação

Conhecimentos: 1.4.2 Estresse · 1.4.3 Recuperação · 1.4.4 Performance · CT1, CT3, CT4 · Socioemocional: inteligência emocional.
Slides: repositório `teste-software-aula-05`. Pesquisa: agy (`pesquisa/pesquisa-agy.md`). Ferramenta: só o teste visual do DEV CODE.
Site-alvo: versões novas do Escola Nota10 — `lento`, `muitolento`, `sobrecarga`, `instavel`.

| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Performance, estresse e recuperação | embaralhar + Ken Burns |
| 2 | revisao | Revisão da Aula 04 | quiz (3) |
| 3 | gancho | Ingressos às 10h, 10h01 fora do ar | impacto + imagem |
| 4 | tecnicas | 3 perguntas, 3 técnicas (não funcionais, ISO 25010) | pop |
| 5 | espera | 0,1 s · 1 s · 3 s · 10 s (Nielsen) | sinta a espera |
| 6 | requisito | Requisito mensurável (o quê + tempo + % + carga) | entradas laterais |
| 7 | p95 | A média engana: média × p95 | gráfico interativo |
| 8 | mede | DEV CODE mostra ok · N ms por etapa (v1 × lento) | rodar caso |
| 9 | armadilha | Verificar texto lê uma vez → Aguardar elemento | rodar errado × certo |
| 10 | timeout | Limite de 10 s por etapa (muitolento) | rodar caso |
| 11 | quiz1 | Requisito, p95, Aguardar, timeout | quiz (4) |
| 12 | impacto2 | 5.000 alunos ao mesmo tempo | impacto |
| 13 | tipos | Carga, estresse, pico, resistência | curvas animadas |
| 14 | ruptura | Ponto de ruptura | slider de usuários |
| 15 | ferramentas | k6, JMeter, Locust × DEV CODE (1 usuário) | pop |
| 16 | estresse | Escola Nota10 sobrecarga: ruptura com 40 alunos | tabela + caso |
| 17 | quiz2 | Tipos de teste | quiz (4) |
| 18 | recuperacao | Queda, rede, dados, backup, caos (Chaos Monkey) | passos |
| 19 | rtorpo | RTO e RPO na linha do tempo | passos |
| 20 | recdc | Recuperação no DEV CODE (instavel) | rodar caso |
| 21 | resumo | As três técnicas no DEV CODE | linhas |
| 22 | quizfinal | 5 questões | quiz + confete |
| 23 | pratica | Requisitos, suíte Performance, ruptura, recuperação | passos |
| 24 | fim | Lento também é quebrado | digitar |

Fato do DEV CODE usado na aula (código-fonte): “Verificar texto” espera só o elemento ficar visível e lê o texto uma vez; “Verificar quantidade” tenta de novo por até 10 s; cada etapa mostra “ok · N ms”; o relatório mostra a duração de cada caso.
Imagens (codex): capa, fila, cronometro, ponte, recuperacao.
