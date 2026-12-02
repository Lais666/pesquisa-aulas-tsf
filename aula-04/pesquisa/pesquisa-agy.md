# Pesquisa Técnica: Teste de Regressão e Teste Paralelo

**Público-alvo:** Alunos do Curso Técnico em Desenvolvimento de Sistemas (SENAI)  
**Tema:** Garantia da Qualidade em Mudanças, Integração Contínua, Execução Paralela de Testes e Migração Segura de Sistemas Legados  
**Fontes base:** ISTQB CTFL v4.0.1 e Glossário ISTQB, ISO/IEC/IEEE 29119, Pressman, Sommerville, Martin Fowler, Documentação Oficial `pytest` e `pytest-xdist`, GitHub Docs, Google Testing Blog, GitHub Engineering Blog, SEC, FCA, Auditor General of Canada, Cloudflare, Microsoft e CrowdStrike.

---

## Sumário

1. [Teste de Regressão: O que é e por que acontece](#1-teste-de-regressão-o-que-é-e-por-que-acontece)
2. [Reteste (Teste de Confirmação) vs. Teste de Regressão](#2-reteste-teste-de-confirmação-vs-teste-de-regressão)
3. [Quando Executar e Estratégias de Seleção de Testes](#3-quando-executar-e-estratégias-de-seleção-de-testes)
4. [Automação, Integração Contínua e Manutenção da Suíte](#4-automação-integração-contínua-e-manutenção-da-suíte)
5. [Testes Instáveis (*Flaky Tests*): Diagnóstico e Tratamento](#5-testes-instáveis-flaky-tests-diagnóstico-e-tratamento)
6. [Teste Paralelo nos Dois Sentidos da Engenharia de Software](#6-teste-paralelo-nos-dois-sentidos-da-engenharia-de-software)
7. [Casos Reais Famosos de Regressão e Falhas de Migração](#7-casos-reais-famosos-de-regressão-e-falhas-de-migração)
8. [Exemplos de Código Completos (`pytest`, `pytest-xdist`, GitHub Actions e Comparador Paralelo)](#8-exemplos-de-código-completos-pytest-pytest-xdist-github-actions-e-comparador-paralelo)
9. [Roteiro de Prática Guiada de 90 Minutos (SENAI)](#9-roteiro-de-prática-guiada-de-90-minutos-senai)
10. [Quiz de Avaliação (15 Perguntas) e Gabarito Comentado](#10-quiz-de-avaliação-15-perguntas-e-gabarito-comentado)
11. [Referências e URLs das Fontes Consultadas](#11-referências-e-urls-das-fontes-consultadas)

---

## 1. Teste de Regressão: O que é e por que acontece

### 1.1 Definições nas Normas e na Literatura Clássica

* **ISTQB CTFL v4.0.1 e Glossário ISTQB:** define o **teste de regressão** (*regression testing*) como o teste de um programa já testado anteriormente, após uma modificação, para garantir que defeitos não tenham sido introduzidos ou descobertos em áreas **não alteradas** do software em decorrência das mudanças realizadas. No currículo CTFL 4.0/4.0.1, ele compõe os chamados **testes relacionados a mudanças** (*change-related testing*), frequentemente associados à manutenção de sistemas.
* **ISO/IEC/IEEE 29119-1:2022 (*Part 1: General concepts*):** define o teste de regressão como o teste executado após modificações em um item de teste ou em seu ambiente operacional, com o objetivo de identificar se ocorrem falhas em partes **não modificadas** do item de teste. A **ISO/IEC/IEEE 29119-2 (*Test Processes*)** trata a execução de retestes e testes de regressão como práticas integráveis a qualquer nível dinâmico de teste (unidade, integração, sistema e aceite).
* **Roger S. Pressman (*Software Engineering: A Practitioner's Approach*, 8ª/9ª ed., Cap. 17):** situa o teste de regressão dentro das estratégias de integração e manutenção: toda vez que um novo módulo é adicionado ou uma correção é aplicada, o sistema muda e novos caminhos de fluxo de dados e controle são criados, podendo provocar efeitos colaterais indesejados em funcionalidades já validadas.
* **Ian Sommerville (*Software Engineering*, 10ª ed., Cap. 8):** destaca o teste de regressão no contexto de evolução de software e desenvolvimento incremental/ágil, enfatizando que mudanças contínuas tornam a **automação** da suíte de regressão indispensável para detectar rapidamente quando uma alteração quebra comportamentos existentes sem inviabilizar o custo do projeto.

### 1.2 Por que bugs de regressão acontecem na prática?

Em sistemas reais, quase nenhum módulo vive isolado. Uma regressão ocorre quando algo que **já funcionava** passa a falhar após uma mudança. Entre as causas técnicas mais comuns estão:

1. **Acoplamento entre módulos e funções compartilhadas:** ajustar uma função utilitária (por exemplo, cálculo de arredondamento, formatação de data ou regra de imposto) para atender a uma nova tela pode quebrar relatórios ou APIs antigas que dependiam do comportamento anterior.
2. **Efeitos colaterais em estado compartilhado:** alterações em tabelas de banco de dados, variáveis globais, caches ou arquivos de configuração afetam fluxos paralelos que leem os mesmos dados.
3. **Código morto legado e reutilização de *feature flags*:** código antigo deixado dormente no repositório pode ser reativado acidentalmente quando flags, bits de protocolo ou variáveis de ambiente são reaproveitados (como no caso histórico da Knight Capital).
4. **Mudanças de ambiente, dependências e configurações:** atualizar uma biblioteca, versão do Python, driver de banco de dados ou até uma regra de firewall/regex pode quebrar funcionalidades intactas no código da aplicação (como no caso da Cloudflare em 2019).
5. **Correções apressadas sem análise de impacto:** resolver um bug localmente sem mapear quem consome aquele componente gera o clássico efeito "cobre um pé e descobre a cabeça".

---

## 2. Reteste (Teste de Confirmação) vs. Teste de Regressão

É muito comum estudantes e profissionais confundirem **reteste** (chamado oficialmente pelo ISTQB de **teste de confirmação**) com **teste de regressão**. Embora ambos aconteçam após mudanças, eles respondem a perguntas completamente diferentes.

* **Teste de Confirmação / Reteste (*Confirmation Testing* / *Retesting*):**
  * **ISTQB CTFL 4.0.1 / Glossário:** teste relacionado a mudança executado após a correção de um defeito para confirmar que a falha causada por aquele defeito **não ocorre mais**.
  * **ISO/IEC/IEEE 29119-1:** teste realizado para verificar se as modificações feitas para corrigir uma falha realmente removeram essa falha.
* **Teste de Regressão (*Regression Testing*):**
  * Verifica se a correção (ou qualquer outra mudança) **não quebrou o restante do sistema** que não deveria ter sido afetado.

### Fluxo Padrão Pós-Correção segundo o ISTQB CTFL 4.0.1

1. **Análise de Impacto (*Impact Analysis*):** identificar todas as áreas, módulos e produtos de trabalho afetados pela alteração (incluindo efeitos colaterais previstos e recursos necessários) para definir o escopo dos testes.
2. **Teste de Confirmação (Reteste):** reexecutar o caso de teste que originalmente falhou (e variações próximas) para provar que o bug foi corrigido.
3. **Teste de Regressão:** executar um conjunto selecionado (ou completo) de testes existentes nas áreas potencialmente afetadas e nos fluxos críticos do sistema para garantir que nada quebrou.

### Tabela Comparativa: Reteste (Confirmação) vs. Teste de Regressão

| Critério | Reteste / Teste de Confirmação | Teste de Regressão |
| :--- | :--- | :--- |
| **Pergunta central** | *"O bug reportado foi realmente corrigido?"* | *"A mudança quebrou alguma coisa que já funcionava?"* |
| **Gatilho principal** | Correção de um defeito específico. | Correção de defeito, nova funcionalidade, refatoração, atualização de dependência ou mudança de ambiente. |
| **Escopo** | Focado no caso de teste que falhou e no requisito corrigido. | Amplo (subconjunto selecionado por impacto/risco ou suíte completa de funcionalidades existentes). |
| **Reutilização de testes** | Reexecuta exatamente o teste que detectou o defeito (podendo incluir novos casos de borda do bug). | Reexecuta testes já aprovados em ciclos anteriores para verificar estabilidade. |
| **Automação** | Pode ser manual inicialmente e depois convertido em teste automatizado permanente para prevenir retorno do bug. | Altamente recomendado automatizar, pois é repetitivo e cresce a cada sprint/release. |
| **Relação na ISO 29119** | A norma destaca que o reteste **frequentemente é complementado** pelo teste de regressão. | Complementa o reteste e protege a estabilidade global do item de teste. |
| **Exemplo prático (SENAI)** | O cálculo de hora extra falhava para 0 horas; após o ajuste, roda-se o teste com `horas_extras=0` e confirma-se que passou. | Após esse ajuste, rodam-se os testes de salário normal, férias, 13º e desconto de previdência para garantir que nada foi quebrado. |

---

## 3. Quando Executar e Estratégias de Seleção de Testes

### 3.1 Quando executar testes de regressão?

Segundo o ISTQB, a ISO/IEC/IEEE 29119-1 e a prática de engenharia moderna, a regressão deve ser disparada sempre que houver alteração no software ou em seu contexto:

* Após **correção de defeitos** (*bug fixes* e *hotfixes* em produção);
* Após inclusão de **novas funcionalidades** (*features*) em código já existente;
* Durante **refatorações** de código ou otimizações de desempenho;
* Após **atualização de bibliotecas, frameworks, runtime, sistema operacional ou banco de dados**;
* Após alterações de **configuração, regras de segurança (WAF/firewall) ou infraestrutura**;
* Durante **migrações** de servidor, nuvem ou substituição de sistemas legados.

### 3.2 Estratégias de Seleção de Testes de Regressão

À medida que um projeto cresce, executar 100% dos testes em todo commit torna-se lento e caro. Por isso, aplicam-se estratégias de seleção:

1. **Executar Tudo (*Retest-All*):**
   * Reexecuta toda a suíte existente do início ao fim.
   * Oferece máxima confiança, mas possui alto custo de tempo e computação em pipelines frequentes. Costuma ser reservada para *builds* noturnas (*nightly*), *release candidates* ou grandes migrações.
2. **Seleção por Risco (*Risk-Based Testing*):**
   * Prioriza e seleciona testes associados a funcionalidades com maior **impacto de negócio** e maior **probabilidade de falha** (ex.: fluxo de pagamento, autenticação e cálculo de folha têm prioridade sobre ajustes visuais de rodapé).
3. **Seleção por Análise de Impacto (*Impact Analysis* / *Test Impact Analysis - TIA*):**
   * Mapeia exatamente quais arquivos, módulos, classes ou tabelas foram modificados no commit e executa apenas os testes ligados a esses componentes e seus dependentes diretos. Reduz drasticamente o tempo de feedback no CI mantendo relevância técnica.
4. **Seleção por Prioridade (*Test Case Prioritization*):**
   * Ordena a execução para que os casos mais críticos, históricos ou propensos a falhar rodem **primeiro**. Mesmo que haja restrição de tempo ou interrupção rápida (*fail-fast*), os riscos mais graves são detectados nos primeiros segundos/minutos.
5. **Smoke Testing e Sanity Testing:**
   * **Smoke Testing (Teste de Fumaça):** termo originado da engenharia de hardware ("ligar o equipamento e ver se sai fumaça"). Conforme Pressman e o Glossário ISTQB (que historicamente o aproxima de *confidence test* / *intake test*), é um teste **amplo e raso** sobre um *build* recém-compilado/integrado para checar se os fluxos principais (ex.: subir aplicação, conectar no banco, autenticar usuário) funcionam antes de investir tempo em testes mais pesados.
   * **Sanity Testing (Teste de Sanidade):** na prática moderna da indústria, é um teste **estreito e profundo** executado após uma alteração pequena ou correção localizada para verificar se a lógica modificada está "sã" o suficiente antes de acionar uma regressão ampla.

> **Analogia didática:**  
> * **Smoke Test:** girar a chave de um carro recém-montado para ver se o motor liga e o painel acende sem soltar fumaça.  
> * **Sanity Test:** trocar uma lâmpada do farol e testar especificamente o interruptor e o facho daquele farol.  
> * **Regression Test:** levar o carro para a pista de testes completa para garantir que freios, câmbio, ar-condicionado e elétrica continuam funcionando perfeitamente após a manutenção.

### 3.3 Tabela Comparativa das Estratégias de Seleção

| Estratégia | Critério de Escolha | Escopo / Profundidade | Custo de Execução | Risco Residual | Quando Usar |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Executar Tudo (*Retest-All*)** | Nenhum filtro; roda a suíte inteira. | Total (amplo e profundo). | Muito alto (tempo e CPU). | Mínimo dentro da cobertura existente. | *Nightly builds*, fechamento de release, troca de versão de runtime/SO. |
| **Por Risco (*Risk-Based*)** | Probabilidade de falha × impacto no negócio. | Focado em módulos críticos e histórico de defeitos. | Médio. | Baixo nas áreas críticas; maior em áreas secundárias. | Prazos curtos de entrega e validação pré-release. |
| **Por Análise de Impacto (TIA)** | Mapa de dependências do código alterado. | Direcionado aos módulos modificados e dependentes. | Baixo a médio. | Baixo se o mapeamento de dependências for preciso. | *Pull Requests* e commits diários em CI. |
| **Por Prioridade** | Criticidade/severidade dos casos de teste. | Ordenado do mais crítico ao menos crítico. | Configurável (corte por tempo ou execução integral ordenada). | Controlado nos itens prioritários. | Quando se deseja feedback rápido (*fail-fast*) em pipelines longos. |
| **Smoke Testing** | Caminhos principais (*happy paths*) do build. | Amplo e raso. | Muito baixo (segundos a poucos minutos). | Alto se usado sozinho (não substitui regressão). | Portão de entrada (*gate*) logo após cada build ou deploy. |
| **Sanity Testing** | Área recém-corrigida ou alterada pontualmente. | Estreito e profundo. | Muito baixo. | Alto fora do módulo verificado. | Após *hotfix* ou pequeno patch antes de liberar regressão maior. |

---

## 4. Automação, Integração Contínua e Manutenção da Suíte

### 4.1 Self-Testing Code e Integração Contínua (Martin Fowler)

Em seus artigos seminais *Continuous Integration* e *Self-Testing Code*, **Martin Fowler** argumenta que Integração Contínua (CI) é muito mais do que apenas usar controle de versão: ela exige um **build automatizado** capaz de compilar o projeto e executar a suíte de testes automatizados (*Self-Testing Code*) com **um único comando**, a cada integração no repositório principal (*mainline*).

Principais contribuições dessa abordagem para evitar regressões:

* **Feedback imediato:** quando desenvolvedores integram código com frequência (pelo menos diariamente) e o CI executa os testes automaticamente, qualquer regressão é descoberta minutos após o commit — quando o autor ainda lembra exatamente do que alterou.
* **Depuração enxuta:** como o intervalo entre builds verdes é pequeno, a busca pela causa raiz restringe-se a poucas alterações (*Diff Debugging*), evitando o chamado *integration hell*.
* **Proteção em *hotfixes* e *branches*:** em *Patterns for Managing Source Code Branches*, Fowler ressalta que toda correção emergencial aplicada em produção precisa voltar ao *mainline* acompanhada de testes automatizados para evitar que a regressão reapareça na versão seguinte.
* **Builds reprodutíveis:** ambientes controlados e determinísticos permitem reproduzir falhas sutis de regressão com precisão.

### 4.2 Manutenção da Suíte de Regressão

Uma suíte de regressão não é um arquivo morto onde apenas se adicionam testes para sempre. Sem manutenção contínua, ocorre o **inchaço da suíte (*test suite bloat*)**: os testes ficam lentos, duplicados, frágeis e passam a ser ignorados pela equipe. Boas práticas de manutenção incluem:

1. **Aposentar testes obsoletos:** funcionalidades removidas ou alteradas intencionalmente devem ter seus testes antigos excluídos ou atualizados; testar comportamento extinto gera ruído falso.
2. **Desduplicar cobertura:** evitar 20 testes E2E lentos testando a mesma regra de validação que já está coberta por testes unitários rápidos.
3. **Refatorar testes frágeis (*brittle tests*):** desacoplar asserções de detalhes cosméticos (ex.: posição exata de texto na tela ou ordem acidental de lista) e preferir contratos claros (IDs de teste, respostas JSON estruturadas).
4. **Organizar em camadas (marcadores/etapas):** separar testes *smoke*/unitários (segundos, rodam em todo commit) de testes de regressão pesados/integração (rodados em paralelo ou em etapas específicas do pipeline).
5. **Revisar cobertura após incidentes:** todo bug que escapou para produção deve gerar um novo caso na suíte de regressão após a correção.

---

## 5. Testes Instáveis (*Flaky Tests*): Diagnóstico e Tratamento

Um **teste instável (*flaky test*)** é um teste que apresenta resultados ora de sucesso, ora de falha, **sem que nenhuma alteração tenha sido feita no código da aplicação ou no próprio teste**.

### 5.1 Evidências do Google Testing Blog

Em estudos publicados no **Google Testing Blog**, engenheiros do Google mostraram a dimensão real desse problema em escala industrial:

* **John Micco (2016 — *Flaky Tests at Google and How We Mitigate Them*):** relatou que aproximadamente **1,5% de todas as execuções de testes** no Google produzem resultado *flaky*, e que **quase 16% dos testes** na base de código exibem algum nível de instabilidade ao longo do tempo. Quando se executam milhões de testes por dia em pré-submit e pós-submit, essa taxa consome enorme capacidade computacional e mina a confiança dos desenvolvedores na suíte de regressão.
* **Jeff Listfield (2017 — *Where do our flaky tests come from?*):** ao analisar milhões de execuções no CI do Google, identificou forte correlação entre a probabilidade de *flakiness* e fatores como **tamanho do teste** (testes grandes/E2E são muito mais instáveis que testes unitários pequenos), **consumo de memória RAM**, **tamanho do binário** e quantidade de bibliotecas acopladas.

### 5.2 Principais Causas de Não Determinismo (Martin Fowler)

Em *Eradicating Non-Determinism in Tests*, **Martin Fowler** alerta que testes não determinísticos não são inofensivos: com o tempo, a equipe perde a confiança nos alertas vermelhos do CI ("deve ser só aquele teste instável de novo") e passa a ignorar regressões reais. As causas mais frequentes são:

1. **Falta de isolamento entre testes:** um teste altera um registro no banco, arquivo em disco ou variável global e o teste seguinte falha dependendo da ordem de execução (problema clássico ao ativar execução paralela).
2. **Comportamento assíncrono e *race conditions*:** usar `sleep(2)` fixos esperando uma requisição, fila ou animação terminar em vez de aguardar condições explícitas (*polling/wait*). Em máquinas mais carregadas no CI, 2 segundos podem não bastar.
3. **Dependência de serviços externos ou rede:** chamadas reais a APIs de terceiros, servidores SMTP ou bancos compartilhados na rede sujeitos a latência e instabilidade.
4. **Dependência de tempo/relógio e aleatoriedade:** testes que dependem de `datetime.now()`, virada de meia-noite, fuso horário ou `random` sem semente fixa (*seed*).
5. **Vazamento de recursos (*resource leaks*):** portas de rede não liberadas, conexões abertas ou arquivos temporários não removidos.

### 5.3 Estratégias Práticas de Mitigação

* **Quarentena imediata (Fowler e Google):** ao detectar um teste comprovadamente *flaky*, mova-o temporariamente para uma área de **quarentena** (fora do bloqueio principal de merge) com um ticket aberto e prazo para correção. Isso evita que o pipeline pare ou que o time se acostume a ignorar falhas vermelhas.
* **Reexecução automática controlada (*reruns*):** usada no Google para distinguir falhas transitórias de regressões reais (se falhou e passou na reexecução limpa, marca-se como candidato a *flaky*). **Atenção:** usar *retry* sem registrar e corrigir a causa raiz apenas esconde bugs de concorrência em produção!
* **Correção estrutural:** substituir `time.sleep` por esperas determinísticas, usar bancos em memória ou diretórios isolados (`tmp_path` no `pytest`), mockar/simular serviços externos e congelar relógios em testes sensíveis a data/hora.

---

## 6. Teste Paralelo nos Dois Sentidos da Engenharia de Software

Na prática profissional, a expressão **"teste paralelo"** possui **dois sentidos totalmente distintos** — e ambos aparecem com frequência em entrevistas, projetos de sistemas e provas técnicas.

---

### 6.1 Sentido (a): Execução Paralela de Testes para Ganhar Tempo

Consiste em distribuir uma suíte de testes automatizados entre múltiplos **processos, núcleos de CPU ou máquinas no CI** simultaneamente para reduzir o tempo total de execução.

#### `pytest-xdist`: Paralelismo Local e em Runners de CI

O plugin oficial **`pytest-xdist`** distribui os testes do `pytest` entre múltiplos *workers* (processos independentes):

* **Instalação:** `pip install pytest-xdist` (ou `pip install pytest-xdist[psutil]` para detecção refinada de núcleos).
* **Execução automática por núcleos físicos:** `pytest -n auto` (ou `pytest -n logical` para núcleos lógicos; `-n 4` fixa 4 processos; `-n 0` desativa o paralelismo para depuração sequencial).
* **Limite de processos:** `pytest -n auto --maxprocesses=4` impede sobrecarga em máquinas compartilhadas.
* **Estratégias de distribuição (`--dist`):**
  * `--dist=load` (padrão): envia testes dinamicamente aos *workers* conforme ficam livres.
  * `--dist=loadscope`: agrupa testes do mesmo módulo ou classe no mesmo *worker*, evitando recriar *fixtures* pesadas de módulo/classe várias vezes.
  * `--dist=loadfile`: mantém todos os testes do mesmo arquivo no mesmo *worker*.
  * `--dist=worksteal`: faz divisão inicial equilibrada e permite que *workers* ociosos "roubem" testes restantes de *workers* ocupados (excelente quando alguns testes demoram mais que outros).

#### GitHub Actions com `strategy.matrix`

No GitHub Actions, a diretiva `strategy.matrix` cria automaticamente múltiplos *jobs* paralelos a partir de combinações de variáveis (sistemas operacionais, versões do Python ou partições — *shards* — da suíte de testes):

* **`fail-fast`:** por padrão (`true`), cancela os demais *jobs* da matriz assim que um falha. Usar `fail-fast: false` é útil quando se deseja ver o relatório completo de todos os ambientes ou partições.
* **`max-parallel`:** limita quantos *jobs* da matriz executam ao mesmo tempo para economizar minutos de runner ou evitar disputa por recursos externos.
* **`include` e `exclude`:** adicionam combinações extras (ex.: versão experimental do Python) ou removem combinações não suportadas.

#### Requisitos Obrigatórios de Independência para Paralelismo

Para que testes rodem em paralelo sem gerar *flakiness*, **todo teste deve ser 100% independente**:

1. **Zero dependência de ordem:** o teste B nunca pode depender de dados criados pelo teste A.
2. **Isolamento de arquivos e banco de dados:** cada *worker* deve usar diretórios temporários exclusivos (`tmp_path` no `pytest`) e esquemas/bancos isolados (ex.: usando o identificador `worker_id` fornecido pelo `pytest-xdist`).
3. **Atenção ao escopo `session`:** no `pytest-xdist`, uma *fixture* com `scope="session"` é executada **uma vez por processo worker**, não uma única vez global! Se essa *fixture* iniciar um servidor em porta fixa (`8000`), os *workers* colidirão; use portas efêmeras (`0`) ou bloqueios adequados.
4. **Sem escrita simultânea no mesmo recurso:** logs, arquivos JSON de saída ou variáveis de ambiente devem ser isolados por processo.

---

### 6.2 Sentido (b): Teste Paralelo de Sistemas (*Parallel Run* / *Shadow Testing*)

No contexto de **migração de sistemas, modernização de legado e implantação**, **teste paralelo** (*parallel testing* ou *parallel run*) significa executar o **sistema antigo (legado)** e o **sistema novo** simultaneamente, fornecendo **exatamente as mesmas entradas** a ambos e comparando sistematicamente suas saídas. Aqui, o sistema antigo atua como **oráculo de teste** (*test oracle*).

#### Padrões e Ferramentas Associados

* **GitHub Scientist (*Measure Twice, Cut Once*, 2016):** biblioteca criada pelo GitHub (originalmente em Ruby e portada para várias linguagens) para refatorar ou substituir caminhos críticos em produção. O código antigo é tratado como **control** e o novo como **candidate**:
  * Ambos executam para a mesma entrada (em ordem aleatória para evitar dependências ocultas);
  * O sistema **sempre retorna ao usuário a resposta do `control` (antigo)**;
  * Qualquer exceção ou lentidão do `candidate` é capturada sem afetar o usuário;
  * Diferenças (*mismatches*) entre as saídas são registradas em métricas/logs para investigação até convergirem para zero antes da virada definitiva (*cutover*).
* **Shadow Testing / Dark Launching:** espelhamento assíncrono do tráfego real de produção (via *API gateway* ou *load balancer*) para o novo serviço, comparando respostas sem expor o resultado novo ao usuário final.
* **Parallel Change (Expand-Migrate-Contract) e Strangler Fig (Martin Fowler):** padrões arquiteturais que permitem manter antigo e novo convivendo de forma controlada: expande-se a nova estrutura ao lado da antiga, migra-se gradualmente validando em paralelo e só depois contrai-se/desliga-se o legado.

#### Como Funciona em Bancos, Governos e Folha de Pagamento

Em folha de pagamento e core bancário, erros custam multas regulatórias, processos trabalhistas ou bloqueio de contas. Por isso, migrações bem governadas costumam estruturar **2 a 3 ciclos de execução paralela**:

1. **Ciclo 1 (Validação de dados e configuração base):** valida scripts de migração cadastral e regras principais (meta típica inicial em torno de ~85% de compatibilidade exata, revelando falhas de mapeamento).
2. **Ciclo 2 (Exceções e casos de borda):** inclui demissões no meio do mês, pagamentos retroativos, pensões judiciais, múltiplos vínculos, juros acumulados e viradas de faixa tributária.
3. **Ciclo 3 (Prontidão para produção):** simulação completa visando **99%+ de match** (e **zero divergências inexplicadas**) antes da autorização de *Go-Live*.

#### Armadilhas Clássicas na Comparação de Saídas

* **O perigo do "Falso Verde" em totais agregados:** comparar apenas o total líquido da folha ou o saldo final do dia pode mascarar erros graves. Por exemplo, se uma verba de hora extra ou adicional noturno for mapeada incorretamente dentro do salário base, o valor líquido pode até bater no mês, mas férias, FGTS, 13º e contabilização fiscal ficarão errados. A comparação precisa ser **granular, campo a campo / rubrica a rubrica**.
* **Campos não determinísticos:** `timestamps` de geração, UUIDs e IDs sequenciais sempre serão diferentes entre sistema antigo e novo — precisam ser removidos ou ignorados na normalização pré-comparação.
* **Arredondamento e ordenação:** definir tolerâncias numéricas justificadas (ex.: `0,01` por critério contábil de arredondamento) e ordenar listas antes de comparar quando o legado não possuía `ORDER BY` explícito.
* **Efeitos colaterais de escrita:** em caminhos de escrita (transferência bancária, envio de e-mail, baixa em estoque), não se pode executar duas cobranças reais! O sistema novo deve gravar apenas em banco/tabela isolada (*shadow DB*) ou ter suas chamadas externas interceptadas.

#### Custos, Riscos e Quando Usar

* **Custos:** infraestrutura duplicada temporariamente, equipe operando/reconciliando dois sistemas (dupla entrada ou ETL contínuo) e esforço de triagem para classificar cada divergência (erro do sistema novo, erro de migração de dados, diferença aceitável de layout ou até **bug antigo descoberto no próprio legado**).
* **Riscos:** pressão de prazo levando a cortar ciclos paralelos ou ignorar divergências (como nos casos Phoenix e TSB), falsos positivos por normalização fraca, ou sobrecarga operacional no time de negócio.
* **Quando usar:** sistemas críticos com regras complexas acumuladas ao longo de anos e baixo apetite a erro — **folha de pagamento, core bancário, sistemas previdenciários/tributários governamentais, faturamento e controle de permissões críticas**.

---

### 6.3 Tabela Comparativa: Sentido (a) vs. Sentido (b)

| Dimensão | (a) Execução Paralela de Testes | (b) Teste Paralelo de Sistemas (*Parallel Run*) |
| :--- | :--- | :--- |
| **Objetivo principal** | Reduzir o tempo total de execução da suíte automatizada (acelerar CI/CD). | Validar que o sistema novo produz os mesmos resultados que o sistema antigo antes da virada. |
| **O que roda em paralelo** | Casos de teste diferentes da mesma versão do sistema em múltiplos *workers*/máquinas. | Duas versões/sistemas completos (antigo vs. novo) processando as **mesmas entradas**. |
| **Oráculo de verificação** | Asserções escritas nos casos de teste (`assert ...`). | O próprio sistema legado (saída do antigo comparada com saída do novo). |
| **Ferramentas típicas** | `pytest -n auto` (`pytest-xdist`), GitHub Actions `strategy.matrix`, Selenium Grid. | GitHub Scientist, espelhamento de tráfego (*shadow testing*), scripts comparadores/reconciliadores. |
| **Principal desafio técnico** | Isolamento de estado entre testes para evitar *flakiness* e colisão de recursos. | Normalização de saídas, controle de efeitos colaterais de escrita e investigação de divergências. |
| **Quando aplicar** | Em qualquer projeto automatizado no dia a dia de desenvolvimento e CI. | Em migrações de sistemas legados, reescritas críticas (folha, bancos, governo) e trocas de arquitetura. |

---

## 7. Casos Reais Famosos de Regressão e Falhas de Migração

Estes casos reais, documentados por órgãos reguladores e relatórios técnicos oficiais, ilustram o impacto financeiro e operacional de falhas em regressão, deploy e testes paralelos.

### 7.1 Knight Capital Group (1º de agosto de 2012) — Código Legado e Flag Reutilizada

* **O incidente:** ao implantar suporte ao novo programa *Retail Liquidity Program (RLP)* da Bolsa de Nova York (NYSE) no seu roteador automático de ordens **SMARS**, a Knight Capital reaproveitou uma flag que anteriormente acionava uma função obsoleta chamada **"Power Peg"** (desativada anos antes, mas cujo código defeituoso permanecera dormente no sistema desde 2005).
* **A falha operacional:** durante o deploy em 8 servidores de produção, o novo código não foi copiado para um dos servidores. Quando o mercado abriu e chegaram **212 ordens de varejo**, o servidor desatualizado interpretou a nova flag acionando o código morto de *Power Peg*, enviando ordens desenfreadas de compra alta e venda baixa. Uma tentativa precipitada de *rollback* removeu o código novo dos outros 7 servidores, agravando o problema.
* **Números verificados (SEC):** em apenas **45 minutos**, o sistema executou **mais de 4 milhões de operações** em **154 ações** (totalizando mais de **397 milhões de ações** negociadas), gerando um prejuízo **superior a US$ 460 milhões** (frequentemente citado como ~US$ 440 milhões na imprensa inicial) e levando a empresa à aquisição emergencial. Em outubro de 2013, a **SEC** aplicou multa de **US$ 12 milhões** por falta de controles e salvaguardas adequadas.

### 7.2 Cloudflare (2 de julho de 2019) — Regressão por Atualização de Regra WAF

* **O incidente:** uma atualização rotineira nas regras gerenciadas do *Web Application Firewall* (WAF) da Cloudflare, criada para detectar ataques XSS, introduziu uma expressão regular com quantificadores aninhados propensa a *catastrophic backtracking*.
* **Números verificados (Cloudflare Post-Mortem):** a regra foi implantada globalmente às **13:42 UTC** e levou o uso de CPU nos servidores de borda para **100%**, derrubando o tráfego global da Cloudflare em **82%** no pior momento e provocando **27 minutos** de indisponibilidade global (até a ativação do *kill switch* às 14:09 UTC), afetando milhões de sites.
* **Lição de teste:** regressões não acontecem só em código de aplicação — **atualizações de configuração e regras de segurança** exigem testes de regressão de desempenho (*benchmarking* / *fuzzing* de regex) e liberação gradual (*canary*), não deploy global instantâneo.

### 7.3 CrowdStrike Falcon Content Update (19 de julho de 2024) — Falha no Validador de Atualizações

* **O incidente:** a CrowdStrike liberou uma atualização de conteúdo rápido (*Rapid Response Content* — *Channel File 291*) interpretada pelo driver em modo kernel (`CSAgent.sys`) no Windows. Uma discrepância de esquema nos campos de entrada causou leitura fora dos limites de memória (*out-of-bounds read*) e tela azul (*BSOD*) em loop de reinicialização.
* **Por que escapou:** segundo o *Preliminary Post Incident Review* da própria CrowdStrike, um defeito no **Content Validator** automatizado permitiu que o arquivo malformado passasse pelas verificações antes da publicação, somado à ausência de implantação escalonada em anéis (*canary rings*) para esse tipo de conteúdo.
* **Números verificados (Microsoft):** a Microsoft estimou que a atualização afetou cerca de **8,5 milhões de dispositivos Windows** em todo o mundo (menos de 1% das máquinas Windows, mas com impacto severo em companhias aéreas, hospitais e bancos).

### 7.4 Windows 10 October 2018 Update — Versão 1809 (outubro de 2018)

* **O incidente:** ao lançar a atualização 1809 do Windows 10 em 2 de outubro de 2018, uma alteração destinada a limpar pastas vazias duplicadas interagiu com a funcionalidade **Known Folder Redirection (KFR)** (redirecionamento de pastas como Documentos, Imagens e Área de Trabalho), apagando arquivos originais de usuários em determinados cenários.
* **Números verificados:** a Microsoft retirou a atualização de circulação rapidamente após os relatos e informou que o bug afetou aproximadamente **0,01%** (um centésimo de um por cento) das instalações da versão 1809 — uma fração pequena percentualmente, mas gravíssima por envolver perda irreversível de dados.

### 7.5 Falhas de Teste Paralelo e Migração em Governo e Banco

1. **Phoenix Pay System (Governo do Canadá, 2016):**
   * Substituiu o sistema legado de folha de pagamento dos servidores públicos federais por uma solução baseada em PeopleSoft. Segundo os relatórios do *Auditor General of Canada* (2017 e 2018), antes da entrada em produção foram cortados cerca de **1.200 cargos** de especialistas em folha, e os testes finais envolveram apenas **6 departamentos** com critérios subjetivos de aprovação, ignorando divergências apontadas pelos órgãos.
   * **Números verificados:** o custo inicial de desenvolvimento de **CAD $309 milhões** explodiu para mais de **CAD $4,8 bilhões** acumulados para operar e corrigir o sistema; cerca de **483.130 servidores** receberam pagamentos a maior somando **CAD $3,57 bilhões** (com centenas de milhões — até ~**CAD $295 milhões** — potencialmente irrecuperáveis) e fila persistente de cerca de **233.000 casos** em atraso.
2. **TSB Bank IT Migration (Reino Unido, abril de 2018):**
   * Migrou cerca de **5 milhões de clientes** de uma plataforma alugada do Lloyds para a plataforma *Proteo4UK* em um único fim de semana. Segundo o relatório final da autoridade reguladora britânica **FCA** (2022), fases de teste planejadas para rodar em sequência foram comprimidas para rodar **em paralelo** sob pressão de cronograma, e os testes finais foram concluídos apenas **na véspera** da decisão de migração.
   * **Números verificados (FCA):** quase **2 milhões de clientes** ficaram sem acesso digital ou sofreram falhas graves (incluindo exposição de dados de outros correntistas), houve cerca de **1.300 casos de fraude**, **225.492 reclamações formais**, mais de **£32,7 milhões** em ressarcimento direto aos clientes (custo total de remediação próximo de **£247 milhões**) e multa conjunta de **£48,65 milhões** aplicada pela FCA e pela PRA em 2022.

### 7.6 Síntese dos Casos Reais

| Caso | Ano | Tipo de Falha | Impacto Verificado | Lição Principal para Testes |
| :--- | :---: | :--- | :--- | :--- |
| **Knight Capital** | 2012 | Código morto reativado + deploy parcial + rollback errado | **> US$ 460 milhões** em **45 min**; **4M+** execuções; multa **US$ 12M** SEC | Remover código morto, automatizar deploy e testar *feature flags*. |
| **Cloudflare** | 2019 | Regressão em regex de WAF (*catastrophic backtracking*) | **27 min** fora; **-82%** tráfego global; **100% CPU** | Testar regressão e carga em configurações/regex + *canary rollout*. |
| **CrowdStrike** | 2024 | Falha no validador + incompatibilidade de esquema no kernel | **~8,5 milhões** de dispositivos Windows (Microsoft) | *Fuzzing*, testes de contrato/esquema e anéis graduais de entrega. |
| **Windows 10 (1809)** | 2018 | Regressão em rotina de limpeza + redirecionamento KFR | **0,01%** das instalações 1809 com perda de dados; update retirado | Testar casos de borda de ambiente/usuário na regressão. |
| **Phoenix Pay (Canadá)** | 2016 | Testes parciais/subjetivos e corte de equipe antes do *Go-Live* | Custo de **CAD $309M → $4,8B+**; **483.130** pagos a maior (**$3,57B**) | Nunca substituir critério objetivo de paralelo por pressão política/prazo. |
| **TSB Bank (Reino Unido)** | 2018 | Testes espremidos sob pressão de agenda; migração *big bang* | **~2M** clientes afetados; **225.492** reclamações; **£48,65M** em multas | Não comprimir ciclos de teste e ensaio de migração; respeitar *gates*. |

---

## 8. Exemplos de Código Completos (`pytest`, `pytest-xdist`, GitHub Actions e Comparador Paralelo)

### 8.1 Projeto Python + Suíte `pytest` com Marcadores de Regressão e `pytest-xdist`

#### Arquivo 1: `pyproject.toml` (registro oficial dos marcadores)

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers"
markers = [
    "smoke: testes rápidos de verificação básica do build",
    "regression: suíte de regressão para proteger regras existentes",
    "critical: regras financeiras ou de negócio de alto risco",
    "slow: testes mais pesados (relatórios em lote, I/O)",
]
```

> **Por que `--strict-markers`?** Garante que qualquer erro de digitação em um marcador (ex.: `@pytest.mark.regresion` com um "s") faça o `pytest` falhar imediatamente em vez de ignorar o teste silenciosamente.

#### Arquivo 2: `folha_pagamento.py` (regra de negócio didática)

```python
from __future__ import annotations

from decimal import Decimal, ROUND_HALF_UP
from pathlib import Path
import json


def arredondar_moeda(valor: float) -> float:
    return float(Decimal(str(valor)).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))


def calcular_salario_liquido(
    salario_base: float,
    horas_extras: float = 0.0,
    dependentes: int = 0,
) -> dict[str, float]:
    """Calcula rubricas básicas de folha de pagamento."""
    if salario_base <= 0:
        raise ValueError("Salário base deve ser maior que zero.")
    if horas_extras < 0 or dependentes < 0:
        raise ValueError("Horas extras e dependentes não podem ser negativos.")

    valor_hora_extra = (salario_base / 220.0) * 1.5 * horas_extras
    bruto = salario_base + valor_hora_extra

    # Regra didática simplificada de previdência
    aliquota_prev = 0.08 if bruto <= 2000.0 else 0.11
    desconto_prev = arredondar_moeda(bruto * aliquota_prev)

    # Dedução por dependente antes de verificar faixa didática de IR
    base_ir = max(0.0, bruto - desconto_prev - (dependentes * 189.59))
    desconto_ir = arredondar_moeda(base_ir * 0.075) if base_ir > 2500.0 else 0.0

    liquido = arredondar_moeda(bruto - desconto_prev - desconto_ir)

    return {
        "salario_base": arredondar_moeda(salario_base),
        "horas_extras": arredondar_moeda(valor_hora_extra),
        "bruto": arredondar_moeda(bruto),
        "desconto_prev": desconto_prev,
        "desconto_ir": desconto_ir,
        "salario_liquido": liquido,
    }


def exportar_holerite_json(destino: Path, matricula: str, calculo: dict[str, float]) -> Path:
    """Grava o holerite em arquivo JSON (testa I/O de forma segura com tmp_path)."""
    arquivo = destino / f"holerite_{matricula}.json"
    arquivo.write_text(json.dumps({"matricula": matricula, **calculo}, indent=2), encoding="utf-8")
    return arquivo
```

#### Arquivo 3: `tests/test_folha_regressao.py`

```python
import json
import pytest
from folha_pagamento import calcular_salario_liquido, exportar_holerite_json


@pytest.mark.smoke
@pytest.mark.critical
def test_smoke_calculo_basico_sem_extras():
    resultado = calcular_salario_liquido(salario_base=1800.0)
    assert resultado["bruto"] == 1800.0
    assert resultado["desconto_prev"] == 144.0
    assert resultado["desconto_ir"] == 0.0
    assert resultado["salario_liquido"] == 1656.0


@pytest.mark.regression
@pytest.mark.critical
def test_regressao_bug_142_horas_extras_zero_nao_deve_gerar_ir_indevido():
    """Teste de confirmação/regressão do Bug #142: isenção de IR para faixa baixa."""
    resultado = calcular_salario_liquido(salario_base=2200.0, horas_extras=0.0, dependentes=1)
    assert resultado["horas_extras"] == 0.0
    assert resultado["desconto_ir"] == 0.0


@pytest.mark.regression
@pytest.mark.parametrize(
    "salario_base,horas_extras,dependentes,liquido_esperado",
    [
        (2200.0, 10.0, 0, 2091.50),
        (4000.0, 0.0, 0, 3293.00),
        (4000.0, 0.0, 2, 3321.44),
    ],
)
def test_regressao_faixas_salariais(salario_base, horas_extras, dependentes, liquido_esperado):
    resultado = calcular_salario_liquido(salario_base, horas_extras, dependentes)
    assert resultado["salario_liquido"] == liquido_esperado


@pytest.mark.regression
def test_regressao_entradas_invalidas_disparam_erro():
    with pytest.raises(ValueError):
        calcular_salario_liquido(salario_base=0.0)
    with pytest.raises(ValueError):
        calcular_salario_liquido(salario_base=2000.0, horas_extras=-1.0)


@pytest.mark.slow
@pytest.mark.regression
def test_exportacao_holerite_isolado_para_xdist(tmp_path):
    """Usa tmp_path para garantir isolamento total quando executado com pytest -n auto."""
    calculo = calcular_salario_liquido(salario_base=3000.0, horas_extras=5.0)
    caminho = exportar_holerite_json(tmp_path, "SENAI-001", calculo)

    dados = json.loads(caminho.read_text(encoding="utf-8"))
    assert dados["matricula"] == "SENAI-001"
    assert dados["salario_liquido"] == calculo["salario_liquido"]
```

#### Guia Rápido de Comandos de Seleção e Paralelismo (`pytest` + `pytest-xdist`)

```bash
# 1. Smoke test rápido (gate inicial após commit)
pytest -m smoke

# 2. Suíte de regressão excluindo testes lentos (seleção por expressão booleana)
pytest -m "regression and not slow"

# 3. Seleção por palavra-chave no nome da função/arquivo/parâmetro (-k)
pytest -k "horas_extras or faixas"

# 4. Reexecutar apenas os testes que falharam na última execução (--lf / --last-failed)
pytest --lf

# 5. Rodar os que falharam primeiro e depois o restante (--ff / --failed-first)
pytest --ff

# 6. Executar em paralelo usando todos os núcleos físicos disponíveis (pytest-xdist)
pytest -n auto

# 7. Executar em paralelo agrupando por módulo/classe e limitando processos
pytest -n auto --maxprocesses=4 --dist=loadscope

# 8. Desativar temporariamente o xdist para depurar sequencialmente
pytest -n 0 -vv
```

---

### 8.2 Workflow YAML do GitHub Actions com `matrix` e `pytest-xdist`

Salve em `.github/workflows/ci-regressao.yml`:

```yaml
name: CI - Regressão e Execução Paralela

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  smoke-gate:
    name: Portão Smoke Test
    runs-on: ubuntu-latest
    steps:
      - name: Baixar código do repositório
        uses: actions/checkout@v4

      - name: Configurar Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Instalar dependências
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-xdist

      - name: Executar Smoke Tests
        run: pytest -v -m smoke

  regression-matrix:
    name: Regressão (${{ matrix.os }} / Py ${{ matrix.python-version }} / Grupo ${{ matrix.grupo }})
    needs: smoke-gate
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false
      max-parallel: 4
      matrix:
        os: [ubuntu-latest, windows-latest]
        python-version: ["3.11", "3.12"]
        grupo: ["critical", "not critical"]
        exclude:
          # Exemplo: evita rodar testes lentos não críticos no Windows em PRs comuns
          - os: windows-latest
            python-version: "3.11"
            grupo: "not critical"

    steps:
      - name: Baixar código do repositório
        uses: actions/checkout@v4

      - name: Configurar Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Instalar dependências de teste e paralelismo
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-xdist[psutil]

      - name: Executar suíte de regressão em paralelo (xdist)
        run: pytest -v -n auto --dist=loadscope -m "regression and (${{ matrix.grupo }})"
```

**Destaques didáticos deste workflow:**
1. O *job* `smoke-gate` roda primeiro como filtro barato: se a aplicação básica estiver quebrada, os *jobs* da matriz nem são iniciados.
2. `regression-matrix` cria múltiplas combinações em paralelo cruzando SO, versão de Python e partição lógica de marcadores (`critical` vs. `not critical`).
3. Dentro de cada máquina virtual da matriz, `pytest -n auto --dist=loadscope` ainda paraleliza os testes pelos núcleos daquela VM (*paralelismo em dois níveis*: entre máquinas + entre processos).
4. `fail-fast: false` garante visibilidade completa caso apenas um SO ou versão de Python falhe.

---

### 8.3 Script Python Comparador de Sistema Antigo x Sistema Novo (`comparador_paralelo.py`)

Este script executável em Python puro (testado em Python 3.12) demonstra na prática o **teste paralelo de sistemas (sentido b)**, incluindo:
* Execução dos dois sistemas com a mesma entrada;
* Normalização de metadados não determinísticos (`execucao_id`, `gerado_em`);
* Comparação recursiva campo a campo com tolerância numérica configurável;
* Detecção do **"falso verde"** no caso `FUNC-004`, em que `salario_liquido` e `bruto` coincidem, mas a rubrica `horas_extras` foi somada indevidamente ao `salario_base`.

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone
from decimal import Decimal, ROUND_HALF_UP
from typing import Any
import uuid


def _arredondar(valor: float) -> float:
    return float(Decimal(str(valor)).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))


def sistema_antigo(funcionario: dict[str, Any]) -> dict[str, Any]:
    """Simula o sistema legado de folha de pagamento (oráculo)."""
    salario_base = float(funcionario["salario_base"])
    horas_extras = float(funcionario.get("horas_extras", 0))
    valor_hora_extra = (salario_base / 220.0) * 1.5 * horas_extras
    bruto = salario_base + valor_hora_extra

    aliquota = 0.08 if bruto <= 2000.0 else 0.11
    desconto_prev = _arredondar(bruto * aliquota)
    liquido = _arredondar(bruto - desconto_prev)

    return {
        "execucao_id": f"LEG-{uuid.uuid4().hex[:8]}",
        "gerado_em": datetime.now(timezone.utc).isoformat(),
        "matricula": funcionario["matricula"],
        "rubricas": {
            "salario_base": _arredondar(salario_base),
            "horas_extras": _arredondar(valor_hora_extra),
            "bruto": _arredondar(bruto),
            "previdencia": desconto_prev,
        },
        "salario_liquido": liquido,
    }


def sistema_novo(funcionario: dict[str, Any]) -> dict[str, Any]:
    """Simula o sistema novo em validação paralela com duas falhas propositais."""
    salario_base = float(funcionario["salario_base"])
    horas_extras = float(funcionario.get("horas_extras", 0))

    # Defeito 1: usa divisor 200 em vez de 220 ao calcular hora extra
    valor_hora_extra = (salario_base / 200.0) * 1.5 * horas_extras

    # Defeito 2 ("falso verde"): embute a hora extra no salário base mantendo o líquido igual
    if funcionario.get("ajuste_falso_verde"):
        valor_hora_extra_orig = (salario_base / 220.0) * 1.5 * horas_extras
        salario_base_exibido = salario_base + valor_hora_extra_orig
        valor_hora_extra = 0.0
        bruto = salario_base_exibido
    else:
        salario_base_exibido = salario_base
        bruto = salario_base + valor_hora_extra

    aliquota = 0.08 if bruto <= 2000.0 else 0.11
    desconto_prev = _arredondar(bruto * aliquota)
    liquido = _arredondar(bruto - desconto_prev)

    return {
        "execucao_id": f"NEW-{uuid.uuid4().hex[:8]}",
        "gerado_em": datetime.now(timezone.utc).isoformat(),
        "matricula": funcionario["matricula"],
        "rubricas": {
            "salario_base": _arredondar(salario_base_exibido),
            "horas_extras": _arredondar(valor_hora_extra),
            "bruto": _arredondar(bruto),
            "previdencia": desconto_prev,
        },
        "salario_liquido": liquido,
    }


@dataclass
class Divergencia:
    matricula: str
    campo: str
    valor_antigo: Any
    valor_novo: Any


CAMPOS_IGNORADOS = {"execucao_id", "gerado_em"}


def normalizar_saida(saida: dict[str, Any]) -> dict[str, Any]:
    """Remove metadados não determinísticos antes da comparação."""
    return {k: v for k, v in saida.items() if k not in CAMPOS_IGNORADOS}


def comparar_dicionarios(
    matricula: str,
    antigo: dict[str, Any],
    novo: dict[str, Any],
    tolerancia: float = 0.01,
    prefixo: str = "",
) -> list[Divergencia]:
    divergencias: list[Divergencia] = []
    chaves = sorted(set(antigo.keys()) | set(novo.keys()))

    for chave in chaves:
        caminho = f"{prefixo}.{chave}" if prefixo else chave
        v_antigo = antigo.get(chave, "<AUSENTE>")
        v_novo = novo.get(chave, "<AUSENTE>")

        if isinstance(v_antigo, dict) and isinstance(v_novo, dict):
            divergencias.extend(
                comparar_dicionarios(matricula, v_antigo, v_novo, tolerancia, caminho)
            )
        elif isinstance(v_antigo, (int, float)) and isinstance(v_novo, (int, float)):
            if abs(v_antigo - v_novo) > tolerancia:
                divergencias.append(Divergencia(matricula, caminho, v_antigo, v_novo))
        elif v_antigo != v_novo:
            divergencias.append(Divergencia(matricula, caminho, v_antigo, v_novo))

    return divergencias


def executar_teste_paralelo(lote: list[dict[str, Any]], tolerancia: float = 0.01) -> int:
    total = len(lote)
    iguais = 0
    todas_divergencias: list[Divergencia] = []

    for entrada in lote:
        saida_antiga = normalizar_saida(sistema_antigo(entrada))
        saida_nova = normalizar_saida(sistema_novo(entrada))
        divs = comparar_dicionarios(
            entrada["matricula"], saida_antiga, saida_nova, tolerancia=tolerancia
        )
        if not divs:
            iguais += 1
        else:
            todas_divergencias.extend(divs)

    taxa_match = (iguais / total * 100.0) if total else 100.0
    print(f"Registros comparados: {total} | Iguais: {iguais} | Taxa de match: {taxa_match:.1f}%")

    if todas_divergencias:
        print("\nDivergências encontradas:")
        for d in todas_divergencias:
            print(f" - [{d.matricula}] {d.campo}: antigo={d.valor_antigo} | novo={d.valor_novo}")
        return 1

    print("Nenhuma divergência relevante encontrada. Sistema novo aprovado no ciclo paralelo.")
    return 0


if __name__ == "__main__":
    lote_teste = [
        {"matricula": "FUNC-001", "salario_base": 1800.00, "horas_extras": 0},
        {"matricula": "FUNC-002", "salario_base": 3200.00, "horas_extras": 0},
        {"matricula": "FUNC-003", "salario_base": 2200.00, "horas_extras": 10},
        {"matricula": "FUNC-004", "salario_base": 2200.00, "horas_extras": 10, "ajuste_falso_verde": True},
    ]
    raise SystemExit(executar_teste_paralelo(lote_teste))
```

**Saída real observada ao executar `python comparador_paralelo.py`:**

```text
Registros comparados: 4 | Iguais: 2 | Taxa de match: 50.0%

Divergências encontradas:
 - [FUNC-003] rubricas.bruto: antigo=2350.0 | novo=2365.0
 - [FUNC-003] rubricas.horas_extras: antigo=150.0 | novo=165.0
 - [FUNC-003] rubricas.previdencia: antigo=258.5 | novo=260.15
 - [FUNC-003] salario_liquido: antigo=2091.5 | novo=2104.85
 - [FUNC-004] rubricas.horas_extras: antigo=150.0 | novo=0.0
 - [FUNC-004] rubricas.salario_base: antigo=2200.0 | novo=2350.0
```

Observe como no caso `FUNC-004` o `salario_liquido` e o `bruto` foram idênticos (`2091.5` e `2350.0`), mas o script revelou a troca indevida entre `salario_base` e `horas_extras` — exatamente o erro de "falso verde" documentado em migrações reais de folha de pagamento.

---

## 9. Roteiro de Prática Guiada de 90 Minutos (SENAI)

**Unidade Curricular:** Testes de Software / Qualidade de Software — Curso Técnico em Desenvolvimento de Sistemas  
**Formato:** Laboratório prático em duplas (1 computador por aluno ou 1 por dupla)  
**Pré-requisitos:** Python 3.11+, VS Code, Git e pacotes `pytest` e `pytest-xdist` instalados em ambiente virtual (`venv`).

### Cronograma Minuto a Minuto

| Bloco | Duração | Etapa | Atividade |
| :--- | :---: | :--- | :--- |
| **1** | **00 – 15 min** | **Contextualização e Setup** | O docente apresenta rapidamente um caso real (Knight Capital ou Phoenix Pay) para diferenciar regressão, reteste e teste paralelo. Os alunos criam a `venv`, instalam `pytest` e `pytest-xdist`, e copiam os arquivos `pyproject.toml`, `folha_pagamento.py` e `tests/test_folha_regressao.py`. Executam `pytest -v` e verificam 100% de aprovação inicial. |
| **2** | **15 – 35 min** | **Seleção de Regressão e Diagnóstico (`-m`, `-k`, `--lf`, `--ff`)** | Em `folha_pagamento.py`, os alunos alteram propositalmente a alíquota de `0.11` para `0.12` simulando uma mudança tributária sem revisar impactos. Rodam `pytest -m smoke` (passa! Mostra limitação do *smoke test* isolado) e depois `pytest -m "regression and critical"` (falha nos salários acima de R$ 2.000). Corrigem ou analisam o defeito usando `pytest --lf` (apenas os que falharam) e `pytest --ff` (falhados primeiro). |
| **3** | **35 – 55 min** | **Paralelismo com `pytest-xdist` e Isolamento** | Os alunos acrescentam 6 novos testes parametrizados e um teste com escrita em arquivo. Primeiro rodam propositalmente um teste gravando em um caminho fixo `Path("saida_compartilhada.json")` com `pytest -n 4` para observar risco de colisão/instabilidade; em seguida refatoram usando `tmp_path`, rodam `pytest -n auto --dist=loadscope` e comparam o tempo de execução sequencial (`-n 0`) versus paralelo (`-n auto`). |
| **4** | **55 – 80 min** | **Teste Paralelo de Sistemas (Antigo x Novo)** | Os alunos executam `python comparador_paralelo.py` no terminal e analisam o relatório de divergências (`FUNC-003` e `FUNC-004`). Em seguida, têm o desafio de: **(1)** corrigir os dois defeitos em `sistema_novo` até alcançar **100% de match** e **código de saída 0**; **(2)** acrescentar um 5º funcionário (`FUNC-005`) com 15 horas extras e validar novamente sem quebrar os anteriores. |
| **5** | **80 – 90 min** | **Fechamento e Checklist de Aprendizagem** | Revisão em plenária dos resultados, discussão sobre como o fluxo visto no laboratório se encaixa no YAML do GitHub Actions (`strategy.matrix`) e aplicação rápida de 3 perguntas do quiz como verificação formativa. |

### Checklist de Entrega da Dupla

- [ ] `pytest -m smoke` e `pytest -m "regression and not slow"` executados com prints/saída de terminal.
- [ ] Demonstração do uso de `--lf` após uma falha simulada.
- [ ] Comparação de execução `pytest -n 0` vs. `pytest -n auto` com testes isolados por `tmp_path`.
- [ ] Correção do `sistema_novo` em `comparador_paralelo.py` atingindo `Taxa de match: 100.0%` e `exit code 0`.

---

## 10. Quiz de Avaliação (15 Perguntas) e Gabarito Comentado

### Perguntas

**1.** Segundo o **ISTQB CTFL v4.0.1** e a norma **ISO/IEC/IEEE 29119-1**, qual é a diferença fundamental entre **Teste de Confirmação (Reteste)** e **Teste de Regressão**?  
A) O reteste verifica apenas testes automatizados, enquanto a regressão é sempre manual.  
B) O teste de confirmação verifica se o defeito específico foi corrigido; o teste de regressão verifica se a mudança não introduziu falhas em áreas não alteradas do sistema.  
C) O teste de regressão ocorre antes da correção do bug, e o reteste ocorre somente após o lançamento em produção.  
D) Ambos possuem exatamente o mesmo objetivo, mudando apenas o nome entre empresas ágeis e tradicionais.

**2.** De acordo com o **ISTQB CTFL v4.0.1**, qual atividade deve preceder e orientar o escopo do teste de regressão após uma solicitação de mudança?  
A) Minificação de código.  
B) Teste exploratório aleatório.  
C) Análise de impacto (*Impact Analysis*).  
D) Ofuscação de banco de dados.

**3.** Uma equipe recebeu um *build* novo pela manhã e executou uma suíte rápida de 2 minutos cobrindo login, abertura da tela inicial e conexão com o banco antes de liberar para os testes pesados da sprint. Essa prática caracteriza um:  
A) *Smoke test*.  
B) *Stress test*.  
C) Teste paralelo de sistemas.  
D) Teste de mutação.

**4.** Qual é a principal desvantagem da estratégia **Executar Tudo (*Retest-All*)** em pipelines de Integração Contínua com milhares de testes?  
A) Não detecta bugs em módulos antigos.  
B) Exige que todos os testes sejam escritos em Java.  
C) Consome muito tempo e recursos computacionais a cada commit, tornando o feedback lento.  
D) Impede o uso de controle de versão Git.

**5.** Segundo **Martin Fowler** em *Continuous Integration* e *Self-Testing Code*, por que executar testes automatizados a cada integração frequente no *mainline* facilita a correção de regressões?  
A) Porque elimina a necessidade de escrever código limpo.  
B) Porque as alterações entre um build verde e outro são pequenas, tornando rápido localizar o commit que causou o defeito.  
C) Porque dispensa o uso de ambientes de homologação e produção.  
D) Porque substitui totalmente a revisão de código por pares.

**6.** De acordo com os dados publicados no **Google Testing Blog** (John Micco, 2016), qual foi aproximadamente a taxa de execuções *flaky* e a proporção de testes que apresentam algum nível de instabilidade ao longo do tempo no Google?  
A) ~1,5% das execuções e quase 16% dos testes.  
B) ~0,01% das execuções e 1% dos testes.  
C) ~25% das execuções e 50% dos testes.  
D) ~10% das execuções e 82% dos testes.

**7.** Em *Eradicating Non-Determinism in Tests*, **Martin Fowler** recomenda uma prática imediata quando um teste comprovadamente instável (*flaky*) começa a poluir o CI. Que prática é essa?  
A) Configurar o CI para ignorar todas as falhas vermelhas da suíte inteira.  
B) Apagar o teste imediatamente sem investigar a causa.  
C) Colocar o teste em **quarentena** enquanto se investiga e corrige a causa raiz do não determinismo.  
D) Multiplicar os `time.sleep()` por 10 até parar de falhar na máquina do desenvolvedor.

**8.** No `pytest`, qual comando executa **todos os testes marcados com `regression`, exceto os marcados com `slow`**?  
A) `pytest -k "regression - slow"`  
B) `pytest -m "regression and not slow"`  
C) `pytest --lf regression --skip slow`  
D) `pytest -n auto --exclude slow`

**9.** Durante a depuração local no `pytest`, você rodou a suíte inteira e 3 testes falharam. Qual opção reexecuta **somente** esses 3 testes que falharam na execução anterior?  
A) `pytest --ff`  
B) `pytest --lf`  
C) `pytest --dist=loadscope`  
D) `pytest --markers`

**10.** Ao usar `pytest -n auto` com o plugin `pytest-xdist`, qual afirmação sobre **independência e fixtures** está **CORRETA**?  
A) Uma fixture com `scope="session"` roda apenas uma única vez globalmente, compartilhada por todos os processos *worker*.  
B) O `pytest-xdist` garante automaticamente que testes dependentes de ordem rodem na sequência do arquivo.  
C) Uma fixture com `scope="session"` é executada uma vez **por processo worker**, exigindo cuidado com portas fixas, bancos e arquivos compartilhados.  
D) O `pytest-xdist` só funciona no Linux e falha no Windows.

**11.** Em um workflow YAML do **GitHub Actions** usando `strategy.matrix`, o que faz a configuração `fail-fast: false`?  
A) Faz o workflow passar mesmo quando todos os testes falham.  
B) Permite que todos os demais *jobs* da matriz continuem executando até o fim mesmo que um *job* falhe.  
C) Desativa os logs de erro no GitHub Actions.  
D) Impede que os *jobs* rodem em paralelo.

**12.** Qual a principal diferença entre os dois sentidos de **teste paralelo** na Engenharia de Software?  
A) O sentido (a) divide a mesma suíte de testes entre múltiplos núcleos/máquinas para ganhar tempo; o sentido (b) executa sistema antigo e novo com as mesmas entradas e compara as saídas.  
B) O sentido (a) é exclusivo de bancos, e o sentido (b) é exclusivo de aplicativos móveis.  
C) O sentido (a) compara dois bancos de dados, e o sentido (b) usa `pytest-xdist`.  
D) Não há diferença técnica: ambos significam rodar o sistema legado duas vezes no mesmo servidor.

**13.** No padrão **GitHub Scientist** (*Measure Twice, Cut Once*), o que o sistema retorna ao usuário final durante a fase de observação em produção?  
A) Sempre retorna a resposta do código novo (`candidate`), descartando o antigo.  
B) Alterna aleatoriamente 50% das respostas entre antigo e novo para o usuário.  
C) Sempre retorna a resposta do código antigo (`control`), enquanto registra divergências e erros do `candidate` em segundo plano sem impactar o usuário.  
D) Bloqueia a requisição do usuário caso haja qualquer diferença entre `control` e `candidate`.

**14.** Em um teste paralelo de migração de folha de pagamento, por que comparar **apenas o `salario_liquido` final** representa o risco de **"falso verde"**?  
A) Porque o `salario_liquido` nunca pode ser calculado em Python.  
B) Porque erros internos em rubricas intermediárias (como hora extra lançada como salário base ou imposto mal classificado) podem se compensar ou resultar no mesmo líquido mensal, corrompendo férias, 13º e contabilidade.  
C) Porque o sistema antigo não possui campo de salário líquido.  
D) Porque campos numéricos devem sempre ser ignorados na comparação paralela.

**15.** Qual incidente real de 2012 causou prejuízo superior a **US$ 460 milhões** em **45 minutos** após reutilizar uma flag ligada a uma função legada dormente (*Power Peg*) e falhar na implantação em um dos 8 servidores de produção?  
A) Cloudflare WAF Outage.  
B) Knight Capital Group (SMARS).  
C) TSB Bank Migration.  
D) Windows 10 v1809 KFR.

---

### Gabarito Comentado

1. **Resposta: B.** O ISTQB CTFL 4.0.1 e a ISO/IEC/IEEE 29119-1 definem claramente que o **teste de confirmação (reteste)** valida se o defeito específico foi corrigido, enquanto o **teste de regressão** verifica se modificações não afetaram partes não modificadas do sistema. (A, C e D invertem ou confundem os conceitos).
2. **Resposta: C.** A **Análise de Impacto** identifica áreas e produtos de trabalho afetados pela mudança, definindo o escopo adequado para a regressão e a manutenção.
3. **Resposta: A.** Um teste rápido, amplo e raso sobre fluxos principais logo após receber um *build* para decidir se vale continuar testando é um **Smoke test**.
4. **Resposta: C.** *Retest-All* oferece alta cobertura da suíte existente, mas cresce indefinidamente e torna o pipeline lento e custoso quando executado em todo commit.
5. **Resposta: B.** Para Martin Fowler, integrar com frequência com *Self-Testing Code* garante feedback imediato sobre pequenas mudanças, facilitando isolar a causa da regressão.
6. **Resposta: A.** John Micco (Google Testing Blog, 2016) reportou aproximadamente **1,5%** de execuções *flaky* e quase **16%** dos testes apresentando algum nível de instabilidade ao longo do tempo.
7. **Resposta: C.** Tanto Fowler quanto o Google recomendam colocar testes *flaky* em **quarentena** para proteger a confiabilidade do pipeline principal enquanto a causa raiz é corrigida.
8. **Resposta: B.** No `pytest`, `-m` filtra por marcadores aceitando expressões booleanas (`and`, `or`, `not`). `-k` filtra por nome de teste, não por marcador.
9. **Resposta: B.** A opção `--lf` (*--last-failed*) reexecuta somente as falhas da execução anterior usando `.pytest_cache`. (`--ff` roda as falhas primeiro e depois o restante).
10. **Resposta: C.** No `pytest-xdist`, cada *worker* é um processo separado; portanto, *fixtures* `scope="session"` rodam uma vez em cada *worker*, exigindo isolamento de arquivos, portas e banco.
11. **Resposta: B.** Por padrão (`fail-fast: true`), o GitHub Actions cancela os demais *jobs* da matriz quando um falha; `fail-fast: false` garante a execução completa de todas as combinações.
12. **Resposta: A.** O sentido (a) acelera a execução da suíte via concorrência (`pytest-xdist`, `matrix`); o sentido (b) compara saídas entre sistema legado e novo com as mesmas entradas em migrações.
13. **Resposta: C.** O Scientist executa `control` e `candidate`, mas sempre entrega ao usuário o resultado seguro do `control`, capturando exceções e registrando divergências do `candidate` em logs/métricas.
14. **Resposta: B.** Totais finais iguais podem esconder mapeamentos incorretos entre rubricas que afetam encargos, contabilidade e cálculos futuros — exigindo comparação granular campo a campo.
15. **Resposta: B.** O incidente de 1º de agosto de 2012 da **Knight Capital Group** (roteador SMARS / flag de *Power Peg*) gerou prejuízo acima de **US$ 460 milhões** em **45 minutos** e multa de **US$ 12 milhões** da SEC.

---

## 11. Referências e URLs das Fontes Consultadas

### Normas e Fundamentos de Engenharia de Software
* **ISTQB — Certified Tester Foundation Level (CTFL) Syllabus v4.0.1 (PDF oficial):**  
  https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf
* **ISTQB — International Software Testing Glossary:**  
  https://glossary.istqb.org/
* **ISO/IEC/IEEE 29119-1:2022 — Software and systems engineering — Software testing — Part 1: General concepts:**  
  https://www.iso.org/standard/81399.html
* **PRESSMAN, Roger S.; MAXIM, Bruce R.** *Software Engineering: A Practitioner's Approach* (8ª/9ª ed., Cap. 17 — *Software Testing Strategies*).
* **SOMMERVILLE, Ian.** *Software Engineering* (10ª ed., Cap. 8 — *Software Testing*).

### Integração Contínua, Flaky Tests e Padrões de Arquitetura
* **Martin Fowler — Continuous Integration:**  
  https://martinfowler.com/articles/continuousIntegration.html
* **Martin Fowler — Self-Testing Code:**  
  https://martinfowler.com/bliki/SelfTestingCode.html
* **Martin Fowler — Eradicating Non-Determinism in Tests:**  
  https://martinfowler.com/articles/nonDeterminism.html
* **Martin Fowler — Strangler Fig Application:**  
  https://martinfowler.com/bliki/StranglerFigApplication.html
* **Google Testing Blog — Flaky Tests at Google and How We Mitigate Them (John Micco, 2016):**  
  https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
* **Google Testing Blog — Where do our flaky tests come from? (Jeff Listfield, 2017):**  
  https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html

### Ferramentas (`pytest`, `pytest-xdist`, GitHub Actions, GitHub Scientist)
* **Pytest — How to mark test functions with attributes (`-m`):**  
  https://docs.pytest.org/en/stable/how-to/mark.html
* **Pytest — Specifying tests / selecting tests (`-k`):**  
  https://docs.pytest.org/en/stable/how-to/usage.html#specifying-tests-selecting-tests
* **Pytest — Cache (`--lf`, `--ff`):**  
  https://docs.pytest.org/en/stable/how-to/cache.html
* **Pytest-xdist — Documentação Oficial:**  
  https://pytest-xdist.readthedocs.io/
* **Pytest-xdist — How-to (`-n auto`, `--maxprocesses`):**  
  https://pytest-xdist.readthedocs.io/en/latest/how-to.html
* **Pytest-xdist — Test distribution (`--dist`):**  
  https://pytest-xdist.readthedocs.io/en/latest/distribution.html
* **GitHub Docs — Running variations of jobs in a workflow (`strategy.matrix`):**  
  https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/running-variations-of-jobs-in-a-workflow
* **GitHub Blog — Scientist: Measure Twice, Cut Once (2016):**  
  https://github.blog/2016-02-03-scientist-measure-twice-cut-once/

### Casos Reais Documentados (Regressões e Migrações)
* **U.S. Securities and Exchange Commission (SEC) — Knight Capital Press Release (2013-222):**  
  https://www.sec.gov/news/press-release/2013-222
* **Cloudflare Blog — Details of the Cloudflare outage on July 2, 2019:**  
  https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/
* **Microsoft Official Blog — Helping our customers through the CrowdStrike outage (20/07/2024):**  
  https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/
* **CrowdStrike — Falcon Content Update Preliminary Post Incident Report (2024):**  
  https://www.crowdstrike.com/falcon-content-update-preliminary-post-incident-report/
* **UK Financial Conduct Authority (FCA) — TSB fined £48.65m for operational resilience failings (2022):**  
  https://www.fca.org.uk/news/press-releases/tsb-fined-48-65m-operational-resilience-failings
* **UK FCA — Final Notice: TSB Bank plc (2022):**  
  https://www.fca.org.uk/publication/final-notices/tsb-bank-plc-2022.pdf
* **Office of the Auditor General of Canada — Phoenix Pay Problems (Fall 2017 Report):**  
  https://www.oag-bvg.gc.ca/internet/English/parl_oag_201711_01_e_42669.html
* **Office of the Auditor General of Canada — Building and Implementing the Phoenix Pay System (Spring 2018 Report):**  
  https://www.oag-bvg.gc.ca/internet/English/parl_oag_201805_01_e_43033.html
