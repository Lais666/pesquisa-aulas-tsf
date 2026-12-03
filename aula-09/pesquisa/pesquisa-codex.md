# Aula 09 — Execução II: ferramentas de gestão de teste e defeitos

**Curso:** Técnico SENAI — Teste de Software  
**Carga horária:** 4h30 (270 minutos)  
**Conhecimentos:** 3.4.1 Ferramentas de gestão de teste; 3.4.2 Ferramentas de gestão de defeitos  
**Capacidade socioemocional:** inteligência emocional  
**Contexto prático:** teste visual do **DEV CODE** no site **Escola Nota10** e registro dos defeitos no **GitHub Issues**.

> Nota metodológica: este texto usa “defeito” para a falha interna do produto e “falha” para o comportamento incorreto observado durante a execução, em linha com o ISTQB. No cotidiano, “bug”, “defeito” e “issue” são usados de forma mais flexível. Uma observação ainda não analisada pode ser chamada de anomalia ou incidente, pois talvez seja problema de requisito, dados, ambiente ou teste — e não do código.

## 1. Objetivos de aprendizagem

Ao final da aula, o estudante deverá ser capaz de:

1. explicar a finalidade de uma ferramenta de gestão de testes;
2. diferenciar plano, suíte, caso, execução e ciclo de teste;
3. relacionar os recursos do DEV CODE a esses artefatos;
4. descrever e aplicar um ciclo de vida de defeito;
5. distinguir severidade de prioridade e justificar ambas;
6. redigir um relato de bug reproduzível, objetivo e sustentado por evidências;
7. registrar e acompanhar defeitos com GitHub Issues, labels, milestones, assignees, templates e Projects;
8. calcular e interpretar métricas simples de defeitos;
9. comunicar problemas de produto sem atacar pessoas e responder profissionalmente a divergências.

## 2. Roteiro sugerido para 4h30

| Tempo | Bloco | Estratégia e entrega |
|---:|---|---|
| 0–15 min | Abertura | Mostrar um relatório DEV CODE com passou/falhou/pulou. Pergunta: “um teste falhou; já podemos afirmar que há bug?” |
| 15–55 min | Gestão de teste | Conceitos, artefatos, rastreabilidade, comparação de ferramentas e mapeamento do DEV CODE. |
| 55–80 min | Demonstração | Montar suíte e casos do Escola Nota10; executar e ler relatório HTML/capturas. |
| 80–90 min | Pausa | 10 min. |
| 90–125 min | Gestão e ciclo do defeito | Estados, transições, papéis e triagem. Dinâmica com cartões de status. |
| 125–155 min | Severidade × prioridade | Classificação coletiva de cenários do Escola Nota10. |
| 155–190 min | Bom relato de bug | Anatomia, erros comuns e reescrita de um relato ruim. |
| 190–200 min | Pausa | 10 min. |
| 200–235 min | GitHub Issues na prática | Template, labels, milestone, assignee, issue e board/Project. |
| 235–250 min | Métricas | Cálculos com o resultado da turma e leitura crítica. |
| 250–262 min | Inteligência emocional | Role-play: bug rejeitado e resposta sem culpa. |
| 262–270 min | Quiz e fechamento | Quiz individual ou em equipes; gabarito comentado depois da entrega. |

## 3. Gestão de teste: transformar execução em informação

### 3.1 O que é

Gestão de teste é o conjunto de atividades para **planejar, organizar, acompanhar, controlar e comunicar** o trabalho de teste. Uma ferramenta de gestão de teste funciona como fonte de verdade para responder:

- o que precisa ser testado e por quê;
- quais riscos, requisitos ou funcionalidades cada teste cobre;
- quais casos existem, sua versão, dados e pré-condições;
- quem executará, em qual versão e ambiente;
- o que passou, falhou, ficou bloqueado ou não foi executado;
- quais defeitos surgiram e a quais execuções estão ligados;
- se a qualidade observada permite recomendar ou não a entrega.

O ISTQB inclui entre os tipos de suporte ferramental as ferramentas de gestão de teste e de defeitos e destaca que relatórios e métricas auxiliam monitoramento e controle. A ferramenta não substitui raciocínio de teste: ela organiza decisões, histórico, evidências e rastreabilidade. Fonte-base: [ISTQB CTFL v4.0.1, seções 5.3 e 6.1](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf).

### 3.2 Vocabulário essencial

| Artefato | Pergunta que responde | Exemplo no Escola Nota10 |
|---|---|---|
| **Plano de teste** | O que, como, quando, por quem e com quais critérios testaremos? | Escopo: login, cadastro, média e situação; Chrome; ambiente de homologação; critérios de entrada/saída; riscos; responsáveis. |
| **Suíte de teste** | Como agrupamos casos relacionados? | Suítes `Autenticação`, `Cadastro de aluno` e `Notas e situação`. |
| **Caso de teste** | Qual cenário verificável, com pré-condições, dados, ações e resultado esperado? | CT-MED-03: notas 7,0; 6,0; 8,0 → média esperada 7,0 e situação “Aprovado”. |
| **Execução / test run** | O que aconteceu ao rodar casos específicos em uma versão e ambiente? | Execução da regressão em 03/12, build 1.4, Chrome 131: 12 passaram, 2 falharam, 1 pulou. |
| **Ciclo de teste** | Qual esforço de execução possui um objetivo e janela definidos? | Ciclo “Regressão do Sprint 4”, contendo os casos selecionados, responsáveis, ambiente e resultados. |

**Distinção importante:** um caso é a especificação reutilizável; uma execução é o registro histórico daquele caso em uma combinação concreta de versão, data, executor e ambiente. Alterar o caso depois não deve reescrever o que aconteceu no passado. Na documentação do Qase, por exemplo, o plano é um modelo reutilizável e o run contém os resultados: [Qase — Test Plans](https://docs.qase.io/en/articles/5563703-test-plans) e [Qase — Test Runs](https://docs.qase.io/en/articles/5563702-test-runs).

### 3.3 Exemplo de plano enxuto

**Objetivo:** verificar as jornadas críticas do Escola Nota10 antes da entrega da versão 1.4.  
**Escopo:** login; cadastro/edição de aluno; registro de quatro notas; cálculo da média; situação final.  
**Fora do escopo:** carga, segurança ofensiva e acessibilidade completa.  
**Ambiente:** homologação, Windows 11, Chrome, banco com massa controlada.  
**Riscos:** usuário não entra; aluno não é salvo; média incorreta; situação incompatível com a regra.  
**Entrada:** build implantada, ambiente disponível, credenciais e massa fornecidas.  
**Saída:** 100% dos casos críticos executados; nenhum defeito crítico/bloqueador aberto; resultados publicados.  
**Entregáveis:** suíte DEV CODE, relatório HTML, capturas e Issues ligadas ao milestone da versão.  
**Papéis:** aluno/testador executa e relata; colega faz triagem cruzada; professor/Product Owner esclarece regra; desenvolvedor simulado recebe e corrige.

### 3.4 Ferramentas conhecidas

| Ferramenta | Perfil | Conceitos/forças relevantes |
|---|---|---|
| **TestLink** | Web, código aberto, tradicional | Projetos, planos, builds, suítes, casos, requisitos, execução e relatórios. O manual define suíte como unidade organizadora e plano como base da execução: [manual do TestLink](https://wiki.openoffice.org/w/images/1/1b/Testlink_user_manual.pdf). |
| **Zephyr** | Gestão de teste integrada ao ecossistema Jira | Casos, biblioteca e ciclos; atribuição de execução, ambiente, status, defeitos e progresso. A SmartBear define ciclo como conjunto focado de casos para um objetivo: [Zephyr — Test Cycles](https://support.smartbear.com/zephyr/docs/dc/test-cycles/). |
| **Xray** | Aplicativo de gestão de testes nativo do Jira | Tipos próprios como Test, Test Set, Test Plan e Test Execution; bom para rastrear requisitos, testes, execuções e bugs dentro do Jira. Ver [Xray — Planning Tests](https://docs.getxray.app/space/XRAY/301403858) e [Test Sets vs Test Plans](https://docs.getxray.app/space/XRAY/301474179/Test%20Sets%20vs%20Test%20Plans). |
| **TestRail** | Produto dedicado, web | Repositório de casos, seções/suítes, runs, plans, milestones, atribuições e relatórios; suítes organizam casos por área funcional: [TestRail — Test Suites](https://support.testrail.com/hc/en-us/articles/33359301314708-Test-suites). |
| **Qase** | SaaS moderno, com APIs e integrações | Repositório, suítes, casos, planos, runs, ambientes, configurações, defeitos e dashboards. O caso guarda cenário, passos, dados e esperado: [Qase — Test Cases](https://docs.qase.io/en/articles/5563704-test-cases); suítes são pastas organizacionais: [Test Suites](https://docs.qase.io/en/articles/5563705-test-suites). |

Não há “melhor ferramenta” universal. A escolha depende de orçamento, tamanho da equipe, integração com Jira/GitHub/CI, testes manuais e automatizados, permissões, relatórios, auditoria e curva de aprendizagem.

### 3.5 O que o DEV CODE cumpre — e o que não cumpre sozinho

No contexto informado, o teste visual do DEV CODE funciona como uma IDE semelhante ao Selenium IDE:

| Necessidade de gestão | Como o DEV CODE atende | Limite / complemento necessário |
|---|---|---|
| Organizar testes | Suítes, casos e etapas | Pode não conter plano formal, risco, requisito, versão e aprovação. |
| Especificar procedimento | Etapas de interação visual | Confirmar se cada etapa registra dados e esperado de forma explícita. |
| Executar | Reproduz ações no site e registra o resultado | Falha pode ser defeito do produto, seletor frágil, espera inadequada, dado ou ambiente. |
| Status | Passou, falhou e pulou | “Pulou” não equivale a passou; deve ter motivo: dependência, bloqueio ou decisão. |
| Evidência | Captura de tela e relatório HTML | A imagem mostra o sintoma, mas não substitui passos, ambiente, esperado e obtido. |
| Histórico | Relatório da execução | Se relatórios não forem centralizados/versionados, perde-se tendência e rastreabilidade. |
| Defeito | Evidência pode sustentar o relato | GitHub Issues fará triagem, responsável, prioridade, workflow, discussão e encerramento. |

Assim, a solução didática é uma **cadeia integrada**:

`Plano da aula → suíte/casos no DEV CODE → execução → relatório HTML/captura → análise da falha → GitHub Issue → correção → reteste no DEV CODE → fechamento da Issue`.

### 3.6 Exemplos de casos no DEV CODE

**CT-LOGIN-01 — autenticar com credenciais válidas**

- Pré-condição: usuário `professor.teste` ativo.
- Dados: senha de teste válida.
- Etapas: abrir login → preencher usuário → preencher senha → clicar Entrar.
- Esperado: redirecionar ao painel, exibir usuário autenticado e não mostrar mensagem de erro.

**CT-ALUNO-04 — impedir matrícula duplicada**

- Pré-condição: aluno de matrícula `20260015` já cadastrado.
- Etapas: abrir cadastro → preencher mesma matrícula e demais campos válidos → salvar.
- Esperado: não duplicar registro; indicar de forma clara que a matrícula já existe.

**CT-MEDIA-05 — calcular média no limite de aprovação**

- Regra a confirmar: média aritmética de quatro notas; aprovado se média ≥ 7,0.
- Dados: 7,0; 7,0; 6,9; 7,1.
- Esperado: média 7,0; situação “Aprovado”.
- Observação: valores de fronteira encontram erros em operadores `>` versus `>=` e arredondamento.

## 4. Ciclo de vida do defeito

### 4.1 Por que existe um workflow

O workflow explicita **em que ponto está o problema, quem deve agir e quais transições são válidas**. Não existe um único fluxo universal do ISTQB; o syllabus lista estados usuais como aberto, adiado, duplicado, aguardando correção, aguardando teste de confirmação, reaberto, fechado e rejeitado. Cada organização adapta nomes e regras. O MantisBT também permite workflow customizado e mapeia seus estados em aberto, resolvido e fechado: [MantisBT Admin Guide, capítulo 4](https://mantisbt.org/docs/master/en-US/Admin_Guide/Admin_Guide.pdf). O Redmine permite transições por papel e tipo de issue: [Redmine — Issue Tracking Setup](https://www.redmine.org/projects/redmine/wiki/redmineissuetrackingsetup).

### 4.2 Fluxo didático adotado

`Novo → Atribuído → Aberto/Em análise → Corrigido/Resolvido → Reteste → Fechado`

Ramificações: `Reaberto`, `Rejeitado`, `Adiado` e `Duplicado`.

| Estado | Significado | Próxima ação / responsável | Exemplo |
|---|---|---|---|
| **Novo** | Relato criado, ainda sem triagem. | Triagem confere clareza, reprodução e classificação. | Issue: cadastro aceita data futura. |
| **Atribuído** | Há uma pessoa responsável por analisar/corrigir. | Assignee investiga. | Atribuída à pessoa do módulo Alunos. |
| **Aberto / em análise** | Problema reconhecido e em investigação ou trabalho. | Reproduzir, identificar causa, corrigir. | Confirmado no Chrome e Firefox. |
| **Corrigido / resolvido** | Desenvolvimento informa que a correção está disponível em uma build. | Testador executa o mesmo caso e regressão relacionada. | Correção na build 1.4.1. |
| **Reteste** | Aguarda ou está em teste de confirmação. | Validar no ambiente/build informados. | Reexecutar CT-MEDIA-05. |
| **Fechado** | Correção confirmada ou resolução aceita. | Nenhuma, salvo regressão futura. | Média e situação agora corretas. |
| **Reaberto** | Reteste falhou, correção incompleta ou problema voltou. | Volta ao responsável com nova evidência. | Média correta na tela, errada após recarregar. |
| **Rejeitado** | Equipe decide que não é defeito válido naquela forma. | Registrar motivo: conforme requisito, não reproduzível, dados/ambiente etc. | Regra oficial diz aprovação a partir de 7,0; relato esperava 6,0. |
| **Adiado** | Defeito válido será tratado depois por decisão de risco/prioridade. | Definir versão-alvo e risco aceito. | Alinhamento cosmético vai para versão 1.5. |
| **Duplicado** | Já existe outro relato para a mesma causa/comportamento. | Vincular ao original e concentrar evidências nele. | Issues #18 e #23 descrevem a mesma falha de média. |

**Resolvido não é o mesmo que fechado.** “Resolvido/corrigido” representa a afirmação de quem implementou; “fechado” deve representar a confirmação do resultado ou uma resolução formalmente aceita. A documentação introdutória do Redmine explicita essa distinção: [Redmine — Getting Started](https://www.redmine.org/projects/redmine/wiki/Getting_Started).

### 4.3 Falha de teste não prova automaticamente defeito do produto

Antes de abrir uma Issue:

1. reproduzir manualmente ou repetir a automação;
2. conferir requisito/critério de aceitação;
3. confirmar massa, credenciais e pré-condições;
4. identificar versão, navegador e ambiente;
5. verificar se seletor ou sincronização do DEV CODE falhou;
6. procurar Issue existente;
7. preservar relatório e captura originais.

Se ainda houver dúvida, registre objetivamente como anomalia para triagem. Não esconda o achado, mas também não transforme hipótese em certeza.

## 5. Severidade × prioridade

### 5.1 Diferença

- **Severidade:** quanto o defeito afeta o produto, o usuário, os dados, a segurança ou a regra de negócio. Pergunta: **“quão grave é o impacto?”**
- **Prioridade:** quão cedo a organização precisa tratar o defeito, considerando impacto, urgência, exposição, prazo, frequência, workaround, custo e estratégia. Pergunta: **“quando devemos corrigir?”**

Bugzilla documenta claramente a separação: prioridade ordena o trabalho e severidade vai de bloqueador a trivial: [Bugzilla — Understanding a Bug](https://bugzilla.readthedocs.io/en/latest/using/understanding.html). O ISTQB recomenda que o relato contenha tanto severidade (impacto) quanto prioridade de correção: [CTFL v4.0.1, seção 5.5](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=57).

**Governança sugerida:** testador propõe severidade com evidência; Product Owner/liderança define prioridade com visão de negócio; a equipe discute conflitos. Os nomes e critérios devem estar escritos.

### 5.2 Escala didática

| Severidade | Critério | Escola Nota10 |
|---|---|---|
| **S1 Bloqueadora** | Impede uso de fluxo essencial, sem contorno. | Nenhum usuário válido consegue entrar; toda execução subsequente fica bloqueada. |
| **S2 Crítica/alta** | Regra essencial incorreta, perda/corrupção de dados ou grande impacto. | Média é calculada errada e muda “Aprovado” para “Reprovado”. |
| **S3 Média** | Função relevante falha, mas existe contorno ou impacto restrito. | Editar telefone do aluno falha, mas é possível recadastrar corretamente em ambiente de treino. |
| **S4 Baixa/cosmética** | Texto, alinhamento ou conveniência; fluxo permanece utilizável. | Botão “Salvar” desalinhado sem afetar clique. |

| Prioridade | Critério |
|---|---|
| **P0/P1 urgente** | Corrigir imediatamente/antes da entrega; risco inaceitável. |
| **P2 alta** | Planejar no ciclo atual. |
| **P3 média** | Corrigir quando itens críticos estiverem controlados. |
| **P4 baixa** | Backlog; pode ser adiado conscientemente. |

### 5.3 Combinações que quebram a falsa equivalência

1. **Alta severidade + alta prioridade:** login indisponível para todos.
2. **Alta severidade + prioridade menor:** exclusão de aluno causa perda de dados, mas a função está escondida, sem acesso em produção e só será lançada no próximo semestre. Continua grave; a urgência pode ser menor com controle efetivo.
3. **Baixa severidade + alta prioridade:** nome da escola ou data da prova está grafado errado na página inicial exibida durante uma apresentação pública amanhã.
4. **Baixa severidade + baixa prioridade:** espaçamento de 2 px em uma tela administrativa rara.
5. **Média severidade + alta prioridade:** validação de matrícula aceita letras; campanha de importação começa hoje e pode gerar muitos cadastros inválidos.

## 6. Anatomia de um bom relato de bug

O objetivo não é provar que alguém errou. É permitir que outra pessoa **entenda, reproduza, avalie, corrija e reteste** com o mínimo de ambiguidade. O ISTQB cita título, objeto/ambiente, contexto, descrição e passos, logs/capturas, esperado, obtido, severidade, prioridade, status e referências como conteúdo útil do relato: [CTFL v4.0.1, seção 5.5](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=57).

### 6.1 Campos

1. **Título específico:** módulo + condição + comportamento. Ex.: `[Média] Situação fica “Reprovado” quando a média calculada é exatamente 7,0`.
2. **Pré-condições:** estado inicial indispensável.
3. **Passos numerados:** ações mínimas, completas e na ordem.
4. **Dados de teste:** valores exatos, sem expor senha real ou dado pessoal.
5. **Resultado esperado:** derivado de requisito/regra, citando a fonte quando possível.
6. **Resultado obtido:** fato observado, sem explicar causa ainda desconhecida.
7. **Ambiente:** URL/ambiente, build/commit, navegador e versão, SO, data/hora; conta/perfil não sensível.
8. **Evidência:** captura, vídeo curto, console/log, relatório HTML e ID do caso/execução.
9. **Reprodutibilidade:** por exemplo, 3/3 tentativas.
10. **Severidade proposta e justificativa:** impacto, não emoção.
11. **Relações:** caso DEV CODE, requisito, milestone, issue duplicada ou dependência.

### 6.2 Exemplo completo aplicado

```markdown
## Descrição
Ao salvar quatro notas cuja média aritmética é exatamente 7,0, o sistema
exibe a situação como "Reprovado".

## Pré-condições
- Usuário professor autenticado
- Aluno de teste matrícula 20260015 cadastrado

## Passos para reproduzir
1. Abrir Alunos > Notas.
2. Selecionar a matrícula 20260015.
3. Informar N1=7,0, N2=7,0, N3=6,9 e N4=7,1.
4. Clicar em Salvar.
5. Reabrir o boletim do aluno.

## Resultado esperado
Média 7,0 e situação "Aprovado", conforme regra RN-07: média >= 7,0.

## Resultado obtido
Média 7,0 e situação "Reprovado".

## Ambiente
- Homologação, build 1.4.0, 03/12/2026 14:35 BRT
- Windows 11 24H2; Chrome 131

## Evidências
- Relatório DEV CODE: execucao-regressao-2026-12-03.html
- Captura: ct-media-05-falha.png
- Caso: CT-MEDIA-05
- Reprodução: 3/3

## Classificação proposta
- Severidade: S2 Alta — altera decisão acadêmica do aluno.
- Prioridade: a definir na triagem; sugestão P1 antes da publicação das notas.
```

### 6.3 Erros comuns e como corrigir

| Relato ruim | Problema | Melhor abordagem |
|---|---|---|
| “Cadastro não funciona” | Vago e não reproduzível. | Indicar campo, dado, ação e sintoma. |
| “O dev quebrou a média de novo” | Culpa, generalização e nenhuma evidência. | “Na build 1.4, média 7,0 resulta em Reprovado; 3/3.” |
| “Esperado: funcionar corretamente” | Não define comportamento verificável. | Informar valor/status/texto esperado e regra. |
| Captura sem passos | Mostra o fim, não como chegar. | Passos mínimos + dados + captura. |
| Copiar relatório enorme sem síntese | Sinal se perde no ruído. | Resumo no corpo e log integral anexado. |
| Colocar causa como fato | Tester vê o sintoma, não necessariamente a causa. | “Possível relação com arredondamento” como hipótese explícita. |
| Expor CPF/senha real | Risco de privacidade e segurança. | Massa fictícia, mascaramento e armazenamento autorizado. |
| Misturar três bugs | Dificulta atribuição, correção e fechamento. | Uma Issue por comportamento/causa independente. |
| Definir tudo como crítico | Destrói o valor da classificação. | Aplicar critérios e justificar impacto. |
| Não buscar duplicata | Fragmenta discussão e métricas. | Pesquisar antes; vincular e fechar como duplicada. |

## 7. Ferramentas de gestão de defeitos

| Ferramenta | Caracterização | Uso típico |
|---|---|---|
| **Jira** | Plataforma comercial e configurável de work items, workflows, campos, permissões e boards. Prioridade representa importância relativa e resoluções incluem Done, Won't do, Duplicate e Cannot reproduce: [Atlassian — statuses, priorities and resolutions](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/). | Times ágeis, produtos e organizações que precisam de workflow/integracões extensos. |
| **Bugzilla** | Rastreador maduro e open source, com produto/componente, severidade, prioridade, status, resolução, milestone e ambiente. | Projetos que desejam rastreamento detalhado e customizável. |
| **MantisBT** | Open source, web, simples, com projetos, categorias, estados e workflow configurável. Estados padrão incluem new, acknowledged, confirmed, assigned, resolved e closed. | Equipes que querem solução leve e auto-hospedada. |
| **Redmine** | Gestão de projetos open source com issues, tipos, versões, Gantt, tempo, repositório e workflows por papel. | Times que combinam projeto, suporte e defeitos em instalação própria. |
| **GitHub Issues** | Issues próximas ao código, pull requests e commits; labels, assignees, milestones, templates/forms e Projects. | Excelente ajuste didático e para equipes que já trabalham no GitHub. |

Separar gestão de teste de gestão de defeitos é aceitável se houver ligação entre os dois registros. Nesta aula, o ID do caso e o relatório DEV CODE entram na Issue; a URL/número da Issue pode ser anotada junto à execução.

## 8. GitHub Issues — implantação passo a passo

### 8.1 Preparar o repositório

1. Abrir o repositório do Escola Nota10.
2. Em **Settings → General → Features**, confirmar **Issues** habilitado.
3. Definir quem pode fazer triagem e quem pode atribuir/fechar.
4. Não anexar segredos, tokens, credenciais reais ou dados pessoais dos alunos.

A introdução oficial cobre criação, título/descrição, assignee, label, Project e milestone: [GitHub Docs — Quickstart for GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart).

### 8.2 Criar labels úteis

Em **Issues → Labels → New label**, criar um conjunto pequeno e não ambíguo:

- tipo: `bug`, `melhoria`, `dúvida`;
- módulo: `mod:login`, `mod:alunos`, `mod:notas`;
- severidade: `sev:S1-bloqueadora`, `sev:S2-alta`, `sev:S3-média`, `sev:S4-baixa`;
- prioridade: `prio:P1`, `prio:P2`, `prio:P3`, `prio:P4`;
- workflow, se o Project não for usado para isso: `aguarda-triagem`, `aguarda-reteste`, `adiado`;
- resolução: `duplicado`, `não-reproduzível`, `conforme-especificação`.

Não confundir label de severidade com prioridade. Labels classificam e permitem filtro; milestones agrupam por meta/versão; assignees indicam responsabilidade; Status do Project mostra andamento. Documentação: [GitHub — labels and milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work).

### 8.3 Criar milestone

1. **Issues → Milestones → New milestone**.
2. Título: `Escola Nota10 v1.4 — Aula 09`.
3. Informar objetivo, critérios e data-alvo.
4. Associar cada Issue pertinente.

O milestone mostra data, percentual e quantidades abertas/fechadas: [GitHub Docs — About milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones).

### 8.4 Criar template em `.github/ISSUE_TEMPLATE`

Opção Markdown simples: criar o arquivo **`.github/ISSUE_TEMPLATE/bug_report.md`** no repositório.

```markdown
---
name: Relato de defeito
about: Registre um comportamento incorreto reproduzível
title: "[Módulo] "
labels: ["bug", "aguarda-triagem"]
assignees: []
---

## Descrição objetiva
<!-- O que foi observado? -->

## Pré-condições
-

## Passos para reproduzir
1.
2.
3.

## Dados de teste
<!-- Use dados fictícios; não publique senhas ou dados pessoais -->

## Resultado esperado

## Resultado obtido

## Ambiente
- Ambiente/URL:
- Build/commit:
- SO:
- Navegador e versão:
- Data/hora:

## Evidências
<!-- Arraste captura/vídeo/log; informe relatório e caso DEV CODE -->
- Caso DEV CODE:
- Relatório de execução:
- Reprodutibilidade: __/__

## Severidade proposta e justificativa
- [ ] S1 Bloqueadora
- [ ] S2 Alta
- [ ] S3 Média
- [ ] S4 Baixa
- Justificativa:

## Informações adicionais
<!-- Requisito, issue relacionada, hipótese claramente identificada etc. -->
```

O GitHub aceita templates Markdown e formulários YAML; o template pode preencher título, labels e assignees. Instruções oficiais: [Configuring issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) e [Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue).

### 8.5 Abrir e triar uma Issue

1. Pesquisar por palavras-chave e labels para evitar duplicata.
2. **Issues → New issue → Relato de defeito**.
3. Preencher todos os dados verificáveis e anexar evidências.
4. Aplicar módulo e severidade proposta.
5. Ligar ao milestone e ao Project.
6. Submeter; o GitHub gera número e URL únicos.
7. Na triagem, tentar reproduzir, esclarecer requisito, ajustar severidade/prioridade e escolher assignee.
8. Se duplicada, comentar `Duplicada de #N`, transportar evidência útil e fechar com a resolução adequada.
9. A correção deve citar a Issue no pull request/commit quando possível.
10. Quando houver build corrigida, mover para **Reteste**, executar o mesmo caso e regressão próxima.
11. Se passou, comentar ambiente/build/evidência e fechar; se falhou, reabrir com o novo resultado.

### 8.6 Configurar GitHub Projects como kanban

1. No perfil/organização, abrir **Projects → New project**.
2. Escolher layout **Board**.
3. Nome: `Qualidade — Escola Nota10`.
4. Usar o campo **Status** com colunas: `Triagem`, `Pronto`, `Em correção`, `Reteste`, `Fechado`.
5. Adicionar campos opcionais: severidade, prioridade, módulo e ciclo.
6. Adicionar Issues; agrupar por Status e filtrar pelo milestone da aula.
7. Criar automações simples, se disponíveis: item novo → Triagem; Issue fechada → Fechado.
8. Manter uma única fonte para cada informação; não duplicar prioridade em vários campos sem necessidade.

Projects são planilhas/boards customizáveis integrados a Issues e PRs; dados como assignees, milestones e labels se mantêm atualizados: [GitHub Docs — Planning and tracking work](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/planning-and-tracking-work-for-your-team-or-project) e [Best practices for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects).

### 8.7 Como representar o workflow no GitHub

GitHub Issues abertas/fechadas, isoladamente, não oferecem todos os estados didáticos. Use:

- **aberta/fechada** para situação global;
- **Status do Project** para Triagem → Em correção → Reteste → Fechado;
- **assignee** para dono da próxima ação;
- **labels** para tipo, módulo, severidade, prioridade e resoluções excepcionais;
- **milestone** para versão/entrega;
- **comentários** como histórico de decisão e evidência de reteste.

Evite usar simultaneamente três mecanismos diferentes para o mesmo “status”; isso cria divergências.

## 9. Métricas simples de defeitos

Métrica sem definição operacional vira número decorativo. Antes de calcular, fixe período, escopo, status incluídos, unidade de tamanho e tratamento de duplicados/rejeitados.

### 9.1 Taxa de defeitos

Há várias definições válidas. Para a aula, adote e nomeie uma:

**Taxa por casos executados**  
`defeitos válidos encontrados / casos executados × 100`

Exemplo: 6 defeitos válidos em 40 casos executados → `6/40 × 100 = 15%` ou **15 defeitos a cada 100 casos executados**.

Não interprete automaticamente taxa maior como equipe pior: pode significar testes melhores, versão mais arriscada ou critérios diferentes. Não confundir com **taxa de falha de casos**, pois várias falhas podem ter uma única causa e um caso pode revelar mais de um defeito.

### 9.2 Densidade de defeitos

`defeitos confirmados / tamanho do produto`

Unidades possíveis: defeitos por mil linhas de código (KLOC), story point, requisito, tela ou módulo. Para uma aula sem acesso confiável ao código, use por funcionalidade/tela e declare a limitação.

Exemplo: módulo Notas tem 5 defeitos em 4 funcionalidades avaliadas → **1,25 defeito/funcionalidade**. Isso ajuda a comparar concentração e orientar regressão, mas só é justo se o denominador for medido do mesmo modo.

### 9.3 Abertos × fechados

Por dia ou ciclo, conte:

- abertos no período;
- fechados no período;
- backlog aberto ao final;
- distribuição por severidade.

Exemplo: início 8 abertos; entraram 7; fecharam 10 → final `8 + 7 − 10 = 5`. Uma queda é positiva apenas se fechamento significar resolução válida, não encerramento apressado como duplicado/rejeitado.

### 9.4 Tempo de correção

Para cada defeito:  
`data/hora da resolução − data/hora da abertura`

Pode-se medir também tempo até triagem, tempo até primeira resposta e tempo até fechamento confirmado. Exemplo: aberto segunda 10h, corrigido terça 16h → 30 horas corridas. Se o reteste fecha quarta 11h, tempo total até confirmação = 49 horas.

Use mediana além da média quando há valores extremos. Separe severidades: um cosmético antigo pode distorcer a média e esconder demora em defeitos críticos.

### 9.5 Mini-dashboard da aula

| Indicador | Resultado hipotético | Leitura |
|---|---:|---|
| Casos executados | 30 | Denominador declarado. |
| Passou / falhou / pulou | 21 / 7 / 2 | Pulado não é sucesso. |
| Defeitos confirmados únicos | 5 | Duas falhas eram duplicatas/mesma causa. |
| Taxa adotada | 16,7% | 5 ÷ 30 × 100. |
| Backlog aberto | 3 | Dois já corrigidos e confirmados. |
| Mediana até correção | 6 h | Comparar por severidade/ciclo. |

O ISTQB observa que ferramentas podem fornecer status, severidade, prioridade e densidade e que métricas apoiam controle, mas devem servir à decisão, não à punição: [ISTQB TBOK — defect report/management](https://tbok.istqb.org/search?q=defect+report).

## 10. Inteligência emocional ao relatar bugs

### 10.1 Por que é conteúdo técnico

O ISTQB afirma que testers frequentemente trazem más notícias; resultados podem ser percebidos como crítica ao produto e ao autor, e viés de confirmação dificulta aceitar informação contrária. Por isso recomenda comunicação construtiva, escuta ativa e trabalho em equipe: [CTFL v4.0.1, seção 1.5.1](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=22).

Inteligência emocional aqui significa reconhecer a própria reação, regular impulso defensivo, perceber o ponto de vista do outro e escolher linguagem que favoreça a solução.

### 10.2 Práticas concretas

- **Descreva observação, não caráter:** “A build retorna 500 ao salvar” em vez de “você fez errado”.
- **Critique o produto/processo, não a pessoa:** código tem histórico; culpa fecha a comunicação.
- **Separe fato, impacto e hipótese:** “Observei X; isso impede Y; suspeito de Z, ainda não confirmado”.
- **Use linguagem neutra e específica:** remova “óbvio”, “ridículo”, “sempre”, “nunca” e sarcasmo.
- **Presuma boa intenção:** todos trabalham com informação, tempo e restrições incompletos.
- **Escute antes de responder:** talvez o requisito, ambiente ou caso esteja incorreto.
- **Transforme discordância em experimento:** combinar dados e passos, executar juntos e registrar o resultado.
- **Agradeça correções ao próprio relato:** descobrir que não era bug também melhora a qualidade da decisão.

Essa abordagem é coerente com a cultura de postmortem sem culpa do Google SRE, que procura causas contribuintes e ações preventivas em vez de acusar indivíduos: [Google SRE — Postmortem Culture](https://sre.google/sre-book/postmortem-culture/).

### 10.3 Como receber um bug rejeitado

1. Pausar antes de responder; rejeição do relato não é rejeição da pessoa.
2. Pedir o motivo/resolução de forma específica: conforme requisito? duplicado? não reproduzível? ambiente?
3. Rever requisito, dados, versão, passos e evidência.
4. Se a decisão estiver correta, agradecer, registrar o aprendizado e melhorar caso/template.
5. Se houver evidência nova, reapresentar fatos com calma e pedir execução conjunta.
6. Se o requisito for ambíguo, encaminhar ao responsável de produto; não “vencer” no volume.
7. Documentar a decisão na Issue para que o debate não recomece do zero.

**Resposta profissional:**

> Obrigado pela triagem. Entendi que a Issue foi rejeitada porque a regra considerada é média maior que 7,0. O critério RN-07 que recebi registra média maior ou igual a 7,0. Pode confirmar qual versão do requisito vale para a build 1.4? Se concordarem, reproduzimos juntos com os dados anexos. Se o requisito mudou, atualizo o caso de teste e encerro a Issue.

**Resposta inadequada:**

> Vocês sempre rejeitam bug para não corrigir. Está na cara que está errado.

### 10.4 Role-play de 12 minutos

Em trios: tester, desenvolvedor e observador.

- Situação: Issue da média foi rejeitada como “conforme especificação”.
- Tester deve pedir evidência da regra e defender o achado sem acusar.
- Desenvolvedor deve explicar a decisão e aceitar reavaliar diante de nova fonte.
- Observador marca: fatos separados de hipótese? escuta? linguagem neutra? próximo passo verificável?
- Trocar papéis após 4 minutos.

## 11. Casos reais para discussão

Estes casos não são equivalentes ao sistema escolar, mas mostram por que impacto, evidência, interfaces, testes e resposta organizacional importam.

### 11.1 Mars Climate Orbiter — interface e unidades

Em 1999, a NASA perdeu a sonda Mars Climate Orbiter. A investigação apontou como causa raiz o uso de unidades inglesas em um arquivo de software de solo quando o modelo esperava unidades métricas. A lição didática é que uma interface pode “funcionar” tecnicamente e ainda transmitir um valor semanticamente errado; testes devem cobrir unidade, contrato e cadeia completa. Fonte: [NASA Lessons Learned — MCO](https://llis.nasa.gov/lesson/641) e [NASA/JPL — provável causa](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/).

**Conexão Escola Nota10:** uma nota pode aparecer como `7,0`, mas ser tratada como string, escala 0–100 ou decimal com regra de arredondamento diferente. O relato precisa registrar dados e regra, não só a tela.

### 11.2 Ariane 5 voo 501 — reutilização e cobertura insuficiente

O primeiro Ariane 5 explodiu cerca de 40 segundos após o início da sequência de voo. O relatório da ESA atribuiu a perda de orientação a erros de especificação e projeto no software do sistema inercial e afirmou que análises/testes não cobriram adequadamente o sistema inercial ou o controle completo de voo. Fonte: [ESA — relatório da comissão do Ariane 501](https://www.esa.int/Newsroom/Press_Releases/Ariane_501_-_Presentation_of_Inquiry_Board_report).

**Conexão Escola Nota10:** reutilizar caso, automação ou regra da versão anterior não garante validade. Ao mudar regra de aprovação ou campos do cadastro, revise casos, fronteiras e integração completa.

### 11.3 Knight Capital — implantação e reação a sinais

Em 2012, implantação incorreta de software ativou uma função defeituosa no roteador da Knight Capital. Segundo a SEC, em 45 minutos foram enviados milhões de pedidos e a empresa perdeu mais de US$ 460 milhões; mensagens automáticas indicaram erro, mas não foram tratadas como alertas. Fonte: [SEC — acusação e descrição do incidente](https://www.sec.gov/newsroom/press-releases/2013-222) e [ordem administrativa](https://www.sec.gov/litigation/admin/2013/34-70694.pdf).

**Conexão Escola Nota10:** relatório DEV CODE falho não deve ser ignorado nem tratado automaticamente como bug. Precisa de triagem, responsável e resposta proporcional ao impacto. A ferramenta produz sinal; o processo transforma sinal em ação.

## 12. Atividade prática integradora

### Cenário

Cada equipe recebe acesso ao Escola Nota10 e uma suíte-base no DEV CODE. Deve testar login, cadastro e cálculo/situação.

### Parte A — gestão e execução (25 min)

1. Revisar os casos e identificar pré-condição, dado e esperado.
2. Organizar por suíte.
3. Executar no ambiente informado.
4. Salvar relatório HTML e capturas.
5. Classificar cada resultado: passou, falhou, pulou/bloqueado — com motivo.

### Parte B — triagem e Issues (25 min)

1. Reproduzir falhas e eliminar problema de teste/dado/ambiente.
2. Buscar duplicatas.
3. Abrir uma Issue por defeito usando template.
4. Propor severidade com justificativa; equipe negocia prioridade.
5. Aplicar módulo, milestone, assignee e Project.

### Parte C — reteste e comunicação (15 min)

O professor marca uma Issue como corrigida e outra como rejeitada. A equipe:

1. move a primeira para Reteste, executa e registra evidência;
2. fecha ou reabre conforme resultado;
3. responde à rejeição com a estrutura fato–fonte–pergunta–próximo passo;
4. atualiza o board.

### Critérios de avaliação sugeridos

| Critério | Pontos |
|---|---:|
| Organização e interpretação da execução DEV CODE | 2,0 |
| Reprodutibilidade e qualidade do relato | 3,0 |
| Evidências e rastreabilidade caso–execução–Issue | 2,0 |
| Severidade/prioridade justificadas | 1,5 |
| Uso correto do workflow GitHub | 1,0 |
| Comunicação objetiva, respeitosa e sem culpa | 0,5 |

## 13. Perguntas para problematização

- Um caso automatizado falhou porque o botão demorou a aparecer. É bug do produto, do teste ou do ambiente? Que evidência separa as hipóteses?
- Se dez casos falham pela mesma API indisponível, quantos defeitos existem?
- Quem deveria definir severidade e prioridade? Por quê?
- Fechar como “não reproduzível” melhora artificialmente a métrica? Como evitar esse incentivo?
- Um defeito rejeitado pode ainda revelar problema de requisito, mensagem ou caso de teste?
- O que é mais valioso: quantidade de bugs abertos ou decisões de qualidade melhores?

## 14. Quiz — 15 perguntas

### 1. Qual alternativa melhor define uma suíte de teste?

A) O registro histórico de uma execução.  
B) Um agrupamento organizado de casos relacionados.  
C) A pessoa responsável por corrigir um bug.  
D) A versão do produto.

### 2. Qual é a principal diferença entre caso e execução de teste?

A) Não existe diferença.  
B) Caso contém apenas captura; execução contém código.  
C) Caso especifica o que verificar; execução registra o resultado em contexto concreto.  
D) Execução só existe quando o caso passa.

### 3. Um teste DEV CODE falhou. Qual é a primeira conclusão correta?

A) Há necessariamente defeito no produto.  
B) O desenvolvedor errou.  
C) Há uma anomalia a analisar; produto, teste, dados ou ambiente podem ser a causa.  
D) A Issue deve ser crítica.

### 4. No fluxo adotado, quem normalmente confirma a correção antes do fechamento?

A) O testador, por meio do reteste.  
B) Somente o assignee, sem executar.  
C) Qualquer visitante do repositório.  
D) O navegador.

### 5. Quando um defeito deve ser reaberto?

A) Sempre que o título tiver erro de digitação.  
B) Quando o reteste mostra que a correção falhou, foi incompleta ou o problema voltou.  
C) Quando recebe um assignee.  
D) Quando é ligado a milestone.

### 6. O que severidade mede?

A) A urgência comercial de corrigir.  
B) O número da sprint.  
C) O impacto do defeito no produto e nos stakeholders.  
D) O tempo gasto pelo desenvolvedor.

### 7. Qual cenário pode ter baixa severidade e alta prioridade?

A) Login bloqueado para todos.  
B) Perda permanente de todos os alunos.  
C) Erro de grafia no nome da escola na tela de uma apresentação pública amanhã.  
D) Função crítica nunca usada e sem lançamento previsto.

### 8. Qual título é mais útil?

A) “Não funciona”.  
B) “Bug urgente!!!”.  
C) “[Média] Situação fica Reprovado quando a média é exatamente 7,0”.  
D) “O programador errou o if”.

### 9. Qual item não deve faltar em um relato reproduzível?

A) Opinião sobre quem criou o defeito.  
B) Passos, dados, esperado, obtido e ambiente.  
C) Um emoji de alerta.  
D) A solução de código definitiva.

### 10. No GitHub, qual recurso agrupa Issues por uma meta ou versão e mostra progresso?

A) Assignee.  
B) Milestone.  
C) Captura de tela.  
D) Commit message.

### 11. Qual é o papel principal do assignee?

A) Informar a severidade automaticamente.  
B) Indicar a pessoa responsável pela próxima ação/trabalho.  
C) Substituir o relato.  
D) Fechar toda Issue nova.

### 12. Para que serve `.github/ISSUE_TEMPLATE`?

A) Guardar senhas de teste.  
B) Executar testes visuais.  
C) Padronizar e orientar a criação de Issues.  
D) Calcular média escolar.

### 13. Foram encontrados 8 defeitos válidos em 40 casos executados. Pela fórmula da aula, qual é a taxa?

A) 5%.  
B) 20%.  
C) 32%.  
D) 80%.

### 14. Qual interpretação de métricas é correta?

A) Mais bugs sempre significa pior equipe.  
B) Fechar Issues rapidamente prova qualidade.  
C) Métrica exige definição de período, escopo e denominador e precisa ser lida no contexto.  
D) Duplicatas devem ser contadas como novos defeitos confirmados.

### 15. Uma Issue foi rejeitada porque a equipe usa outra versão do requisito. Qual resposta demonstra inteligência emocional?

A) Acusar a equipe de esconder bugs.  
B) Reabrir sem comentário.  
C) Pedir a fonte da regra, apresentar a sua evidência e propor validação conjunta.  
D) Apagar o relatório de execução.

## 15. Gabarito comentado

1. **B** — suíte organiza casos; não é uma execução.  
2. **C** — especificação reutilizável versus ocorrência histórica contextualizada.  
3. **C** — falha de teste é evidência a investigar, não prova imediata da causa.  
4. **A** — separa “corrigido” de “confirmado/fechado”.  
5. **B** — reabertura preserva histórico e devolve a ação com nova evidência.  
6. **C** — prioridade trata de ordem/urgência; severidade trata de impacto.  
7. **C** — impacto funcional pequeno, urgência de negócio alta.  
8. **C** — módulo, condição e comportamento observável.  
9. **B** — conjunto mínimo para compreender e reproduzir.  
10. **B** — milestone agrupa por meta/versão e acompanha abertas/fechadas.  
11. **B** — assignee torna explícito quem deve agir.  
12. **C** — templates melhoram consistência e completude do relato.  
13. **B** — `8 ÷ 40 × 100 = 20%`.  
14. **C** — números sem definição e contexto induzem conclusões ruins.  
15. **C** — regula a reação, ancora a conversa em evidência e busca decisão verificável.

## 16. Fontes consultadas e links verificados

Links acessados e conferidos durante a pesquisa em 03/12/2026. Documentações de produtos evoluem; nomes de menus podem mudar.

### Referenciais e comunicação

- ISTQB. [Certified Tester Foundation Level Syllabus v4.0.1](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf). Especialmente seções 1.2.3, 1.5, 5.3, 5.5 e 6.1.
- ISTQB TBOK. [Busca sobre defect report/defect management](https://tbok.istqb.org/search?q=defect+report).
- Google SRE. [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/).
- American Psychological Association. [Psychological safety in the changing workplace](https://www.apa.org/pubs/reports/work-in-america/2024/psychological-safety).

### Gestão de teste

- TestLink. [User Manual](https://wiki.openoffice.org/w/images/1/1b/Testlink_user_manual.pdf).
- SmartBear. [Zephyr — Test Cycles](https://support.smartbear.com/zephyr/docs/dc/test-cycles/).
- Xray. [Planning Tests](https://docs.getxray.app/space/XRAY/301403858).
- Xray. [Test Sets vs Test Plans](https://docs.getxray.app/space/XRAY/301474179/Test%20Sets%20vs%20Test%20Plans).
- TestRail. [Test Suites](https://support.testrail.com/hc/en-us/articles/33359301314708-Test-suites).
- Qase. [Test Cases](https://docs.qase.io/en/articles/5563704-test-cases), [Test Suites](https://docs.qase.io/en/articles/5563705-test-suites), [Test Plans](https://docs.qase.io/en/articles/5563703-test-plans) e [Test Runs](https://docs.qase.io/en/articles/5563702-test-runs).

### Gestão de defeitos e GitHub

- Atlassian. [Jira — statuses, priorities and resolutions](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/).
- Bugzilla. [Understanding a Bug](https://bugzilla.readthedocs.io/en/latest/using/understanding.html).
- MantisBT. [Administration Guide](https://mantisbt.org/docs/master/en-US/Admin_Guide/Admin_Guide.pdf).
- Redmine. [Issue Tracking Setup](https://www.redmine.org/projects/redmine/wiki/redmineissuetrackingsetup), [Issues](https://www.redmine.org/projects/redmine/wiki/redmineissues) e [Getting Started](https://www.redmine.org/projects/redmine/wiki/Getting_Started).
- GitHub Docs. [Quickstart for GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart).
- GitHub Docs. [Configuring issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository).
- GitHub Docs. [Using labels and milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work).
- GitHub Docs. [About milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones).
- GitHub Docs. [Planning and tracking work](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/planning-and-tracking-work-for-your-team-or-project).
- GitHub Docs. [Best practices for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects).

### Casos reais

- NASA. [Mars Climate Orbiter Mishap Investigation — Lesson 641](https://llis.nasa.gov/lesson/641).
- NASA/JPL. [Mars Climate Orbiter Team Finds Likely Cause of Loss](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/).
- ESA. [Ariane 501 — Presentation of Inquiry Board report](https://www.esa.int/Newsroom/Press_Releases/Ariane_501_-_Presentation_of_Inquiry_Board_report).
- U.S. SEC. [SEC Charges Knight Capital With Violations of Market Access Rule](https://www.sec.gov/newsroom/press-releases/2013-222).
- U.S. SEC. [Administrative order — Knight Capital Americas LLC](https://www.sec.gov/litigation/admin/2013/34-70694.pdf).

