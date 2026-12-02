# Testes de Performance, Estresse e Recuperação: Fundamentos, Métricas, Casos Reais e Prática Guiada

> **Público-alvo:** Alunos do Curso Técnico em Desenvolvimento de Sistemas (SENAI)  
> **Escopo:** Técnicas de teste não funcional focadas em eficiência de desempenho e confiabilidade (performance, carga, estresse, pico, resistência, escalabilidade e recuperação), métricas, ferramentas de mercado, estudos de caso reais e roteiro de prática guiada de 90 minutos.

---

## Sumário

1. [Introdução e Normas de Referência](#1-introdução-e-normas-de-referência)
2. [Definições e Diferenças entre os Tipos de Teste de Desempenho](#2-definições-e-diferenças-entre-os-tipos-de-teste-de-desempenho)
3. [Métricas Essenciais de Desempenho e Observabilidade](#3-métricas-essenciais-de-desempenho-e-observabilidade)
4. [Como Definir Requisitos Mensuráveis de Desempenho (SLI, SLO, SLA e UX)](#4-como-definir-requisitos-mensuráveis-de-desempenho-sli-slo-sla-e-ux)
5. [Ponto de Ruptura e Degradação sob Carga](#5-ponto-de-ruptura-e-degradação-sob-carga)
6. [Teste de Recuperação, Continuidade e Engenharia do Caos](#6-teste-de-recuperação-continuidade-e-engenharia-do-caos)
7. [Medição de Tempo em Testes de Interface vs. Testes de Carga](#7-medição-de-tempo-em-testes-de-interface-vs-testes-de-carga)
8. [Ferramentas de Mercado e Comparativo Técnico](#8-ferramentas-de-mercado-e-comparativo-técnico)
9. [Casos Reais Documentados de Quedas por Excesso de Acesso e Falhas de Recuperação](#9-casos-reais-documentados-de-quedas-por-excesso-de-acesso-e-falhas-de-recuperação)
10. [Roteiro de Prática Guiada (90 Minutos): Medição de Tempos e Teste de Recuperação em Site Escolar](#10-roteiro-de-prática-guiada-90-minutos-medição-de-tempos-e-teste-de-recuperação-em-site-escolar)
11. [Quiz de Fixação (15 Questões com Gabarito Comentado)](#11-quiz-de-fixação-15-questões-com-gabarito-comentado)
12. [Referências e Fontes Consultadas](#12-referências-e-fontes-consultadas)

---

## 1. Introdução e Normas de Referência

Em projetos de desenvolvimento de sistemas, validar apenas se uma funcionalidade "funciona" na máquina do desenvolvedor com um único usuário (teste funcional) não garante que a aplicação sobreviverá ao ambiente de produção. Um sistema de matrícula escolar, um portal de governo ou um e-commerce podem passar em 100% dos testes unitários e de interface e, ainda assim, colapsar minutos após a abertura de um evento com milhares de acessos simultâneos.

Para padronizar a terminologia e os critérios de qualidade, a engenharia de software apoia-se em dois referenciais internacionais centrais:

### 1.1 ISTQB (CTFL 4.0 / 4.0.1, Glossário e CT-PT)
O *International Software Testing Qualifications Board* (**ISTQB**), tanto no *Syllabus* de nível fundamental (**CTFL v4.0 / v4.0.1** — cuja versão 4.0.1 traz atualizações e erratas sobre a v4.0) quanto no **Glossário Oficial do ISTQB** e no *Syllabus* especialista **Certified Tester Performance Testing (CT-PT)**, enquadra os testes de desempenho e recuperação como **testes não funcionais**. Enquanto o teste funcional avalia *o que* o sistema faz, o teste não funcional avalia *quão bem* o sistema se comporta diante de restrições de velocidade, volume, estabilidade e falhas.

Além disso, o *Syllabus* ISTQB CT-PT distingue duas abordagens complementares:
* **Teste de desempenho estático:** revisão precoce de arquitetura, código, consultas SQL e requisitos para identificar gargalos antes mesmo da execução.
* **Teste de desempenho dinâmico:** execução do software real sob cargas simuladas ou em condições adversas para medir tempos, vazão e consumo de recursos.

### 1.2 ISO/IEC 25010:2023 (Modelo de Qualidade SQuaRE)
A norma **ISO/IEC 25010:2023** (atualização do modelo de qualidade de produto de software da série SQuaRE) organiza as características que importam diretamente para esta pesquisa em dois grandes pilares:

1. **Eficiência de Desempenho (*Performance Efficiency*):** avalia o desempenho em relação à quantidade de recursos utilizados sob condições especificadas, subdividida em:
   * **Comportamento Temporal (*Time Behavior*):** tempos de resposta, tempos de processamento, latência e taxas de vazão (*throughput*).
   * **Capacidade (*Capacity*):** limites máximos de parâmetros do sistema (usuários simultâneos, tamanho de banco de dados, volume de transações).
   * **Utilização de Recursos (*Resource Utilization*):** quantidade e tipos de recursos consumidos (CPU, memória RAM, disco, largura de banda de rede e bateria).

2. **Confiabilidade (*Reliability*):** grau em que um sistema executa funções especificadas sob condições especificadas por um período especificado. Na edição **2023**, a confiabilidade passou a ser organizada em quatro subcaracterísticas (substituindo a antiga *Maturidade* da versão 2011 por *Faultlessness*):
   * **Ausência de Falhas (*Faultlessness*):** grau em que o sistema é livre de defeitos em código, projeto ou operação em uso normal.
   * **Disponibilidade (*Availability*):** grau em que o sistema está operacional e acessível quando necessário para uso.
   * **Tolerância a Falhas (*Fault Tolerance*):** capacidade de continuar operando conforme previsto mesmo na presença de falhas de hardware ou software (isolando componentes defeituosos sem derrubar o todo).
   * **Recuperabilidade (*Recoverability*):** capacidade de recuperar os dados diretamente afetados e restabelecer o estado desejado e o nível de desempenho após uma interrupção ou falha.

> **Resumo para o desenvolvedor:** Se a página demora 12 segundos para abrir ou trava a CPU do servidor, o problema está em **Eficiência de Desempenho**. Se o serviço cai durante um pico de acessos, corrompe dados ou leva horas para voltar ao ar manualmente, o problema está em **Confiabilidade** (especificamente em Disponibilidade, Tolerância a Falhas e Recuperabilidade).

---

## 2. Definições e Diferenças entre os Tipos de Teste de Desempenho

Na prática de mercado (alinhada ao **ISTQB CT-PT** e à documentação oficial do **Grafana k6**), "teste de performance" é um termo guarda-chuva que engloba diversas técnicas com objetivos e perfis de carga distintos. Confundir teste de carga com teste de estresse ou de pico é um erro comum que leva a diagnósticos equivocados.

| Tipo de Teste | Definição Formal (ISTQB / k6) | Perfil da Carga Aplicada | Objetivo Principal | O que Descobre |
| :--- | :--- | :--- | :--- | :--- |
| **Teste de Performance (Desempenho)** | Avaliação geral do comportamento do sistema sob graus variados de carga, medindo tempo de resposta, vazão e uso de recursos. | Variável conforme o cenário de negócio. | Verificar se objetivos de desempenho e requisitos não funcionais são atendidos. | Visão ampla de lentidões e consumo de infraestrutura. |
| **Smoke Test (Teste de Fumaça de Carga)** | Teste com carga mínima (ex.: 1 a 5 usuários virtuais). | Carga muito baixa, curta duração. | Validar se o script de teste funciona sem erros e se o sistema responde em condições básicas. | Erros no próprio script de teste ou falhas triviais de ambiente. |
| **Teste de Carga (*Load Testing*)** | Avaliação do comportamento com carga crescente ou esperada até o volume normal/pico previsto em operação. | Rampa gradual até a carga típica ou de pico esperado; platô estável. | Confirmar que o sistema atende SLAs/SLOs de tempo de resposta e vazão no tráfego esperado. | Gargalos em condições reais de trabalho (ex.: horário comercial ou matrícula padrão). |
| **Teste de Estresse (*Stress Testing*)** | Avaliação do sistema **no limite ou além** da sua capacidade operacional prevista, ou com recursos reduzidos (menos RAM/servidores). | Rampa contínua acima do esperado até a degradação severa ou falha. | Descobrir o comportamento sob sobrecarga extrema e se a degradação é graciosa (*graceful degradation*). | **Ponto de ruptura**, gargalos ocultos, erros 5xx sob pressão e falhas em cascata. |
| **Teste de Pico (*Spike Testing*)** | Avaliação sob aumentos súbitos, extremos e de curta duração no volume de carga. | Salto quase instantâneo (ex.: de 50 para 3.000 usuários em segundos), seguido de queda brusca. | Verificar a reação a surtos repentinos (abertura de ingressos, notificações push, *flash sales*) e a recuperação pós-pico. | Falhas de *auto-scaling* lento, esgotamento instantâneo de pool de conexões e incapacidade de normalizar após o pico. |
| **Teste de Resistência (*Soak / Endurance Testing*)** | Avaliação sob carga significativa (normal ou próxima do pico) aplicada **continuamente por longo período** (horas ou dias). | Carga constante sustentada por longa duração. | Garantir que a estabilidade se mantém ao longo do tempo. | **Vazamentos de memória (*memory leaks*)**, esgotamento gradual de disco/logs, conexões de banco não fechadas e degradação progressiva. |
| **Teste de Escalabilidade (*Scalability Testing*)** | Avaliação da capacidade do sistema de crescer (*scale up* vertical ou *scale out* horizontal) ao adicionar recursos de hardware/nuvem. | Carga crescente combinada com adição planejada de réplicas/CPU/RAM. | Medir se dobrar a infraestrutura realmente dobra (ou aproxima-se de dobrar) a capacidade suportada. | Limites arquiteturais que impedem escalar (ex.: banco único com *lock*, sessão em memória local sem Redis). |
| **Teste de Capacidade (*Capacity Testing*)** | Determinação do volume máximo de trabalho (usuários, transações ou dados) que o sistema suporta mantendo os SLAs. | Incremento controlado em degraus até violar os critérios de aceitação. | Planejamento de capacidade e dimensionamento futuro de infraestrutura. | Limite exato de usuários/transações dentro do orçamento de latência aceitável. |

### 2.1 Visualização dos Perfis de Carga no Tempo

```text
Carga (Usuários Virtuais / Req/s)

1) Teste de Carga (Load)          2) Teste de Estresse (Stress)
   |      _________                  |             /"""""\ (Ponto de ruptura)
   |     /         \                 |          __/
   |____/           \___             |_______/
   +---------------------> tempo     +---------------------> tempo

3) Teste de Pico (Spike)          4) Teste de Resistência (Soak)
   |       /\                        |    _______________________
   |      /  \                       |   /   (várias horas)      \
   |_____/    \_________             |__/                         \__
   +---------------------> tempo     +---------------------> tempo
```

*Nota sobre o Teste de Ponto de Ruptura (Breakpoint Test):* A documentação do **Grafana k6** destaca o *Breakpoint Test* como uma variante extrema do teste de estresse em que a carga aumenta continuamente sem platôs até o sistema quebrar por completo, permitindo mapear com precisão o limite absoluto da arquitetura.

---

## 3. Métricas Essenciais de Desempenho e Observabilidade

Medir desempenho exige olhar simultaneamente para **o que o usuário sente** (latência e erros) e **o que o servidor sofre** (vazão e utilização de recursos).

### 3.1 Tempo de Resposta, Latência e TTFB
* **Tempo de Resposta (*Response Time*):** intervalo total entre o envio da requisição pelo cliente e o recebimento completo da resposta. No **Grafana k6**, corresponde à métrica `http_req_duration` (`sending` + `waiting` + `receiving`).
* **Latência / Tempo de Espera (*TTFB — Time to First Byte*):** tempo desde o envio da requisição até o recebimento do primeiro byte da resposta do servidor. No **Apache JMeter**, a documentação define *Latency* como o tempo medido logo antes de enviar a requisição até logo após receber a primeira resposta, enquanto *Connect Time* isola o tempo de estabelecimento de conexão (handshakes TCP e TLS/SSL). No k6, equivale a `http_req_waiting`.

### 3.2 Por que a Média Engana: Percentis (`p50`, `p95`, `p99`) e *Tail Latency*
Conforme destacado no **Google SRE Book** (*Service Level Objectives*), avaliar latência apenas pela **média aritmética** ou pela **mediana (`p50`)** é um dos antipadrões mais perigosos em monitoramento.

Considere um exemplo simples com 100 requisições:
* 99 requisições respondem em **10 ms**.
* 1 requisição trava em um *lock* de banco de dados e leva **10.000 ms (10 segundos)**.
* A **média** será de apenas **109,9 ms** — um valor aparentemente excelente, que esconde o fato de que um usuário real enfrentou uma tela congelada por 10 segundos.

Por isso, usam-se **percentis** (ordenam-se todas as medições da menor para a maior):
* **`p50` (Mediana):** 50% das requisições foram mais rápidas que esse valor e 50% foram mais lentas. Indica o comportamento típico.
* **`p95` (95º Percentil):** 95% das requisições responderam abaixo desse limite; apenas os 5% piores casos ultrapassaram.
* **`p99` (99º Percentil):** 99% das requisições ficaram abaixo desse limite; expõe o pior 1% — a chamada **latência de cauda (*tail latency*)**.

Em arquiteturas modernas baseadas em microsserviços, onde uma única tela web dispara dezenas de chamadas paralelas ou sequenciais de API, o efeito multiplicador faz com que uma *tail latency* ruim no `p99` de um único serviço degrade a experiência de uma parcela expressiva dos usuários finais. Além disso, para métricas de experiência no navegador (**Core Web Vitals**), o Google utiliza o **75º percentil (`p75`)** das visitas reais de usuários (campo/CrUX).

### 3.3 Vazão (*Throughput*)
* **Definição:** quantidade de unidades de trabalho processadas pelo sistema por unidade de tempo.
* **Unidades comuns:** requisições por segundo (**RPS** ou `req/s`), transações por segundo (**TPS**) ou megabytes transferidos por segundo (`data_received` / `data_sent`).
* **Relação crítica:** em um sistema saudável, ao aumentar usuários simultâneos, a vazão sobe proporcionalmente até atingir a saturação; a partir daí, a vazão estagna ou cai abruptamente enquanto o tempo de resposta dispara.

### 3.4 Taxa de Erro (*Error Rate*)
* **Definição:** percentual de requisições ou transações que falharam em relação ao total executado.
* **Exemplos:** códigos HTTP `5xx` (ex.: `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`), HTTP `429 Too Many Requests`, recusas de conexão TCP ou *timeouts* no cliente.
* No k6, é monitorada pela métrica nativa `http_req_failed` (status `>= 400` ou falha de rede) e por `checks` customizados (ex.: validar se o JSON retornado contém os dados esperados, pois um servidor pode retornar HTTP `200 OK` com página de erro HTML vazia!).

### 3.5 Utilização de Recursos (*Resource Utilization*)
Métricas coletadas nos servidores de aplicação, banco de dados e balanceadores de carga durante o teste:
* **CPU (%):** uso de processamento e *load average*; saturação próxima de 90–100% gera enfileiramento de threads.
* **Memória RAM (% e Swap):** crescimento contínuo sem retorno após redução de carga indica *memory leak*; uso de *swap* em disco derruba a performance drasticamente.
* **I/O de Disco e Banco de Dados:** leitura/escrita em disco, conexões ativas no *pool* do SGBD, consultas lentas (*slow queries*) e contenção por *locks*.
* **Rede:** largura de banda saturada, descarte de pacotes e exaustão de portas efêmeras/descritores de arquivo.

---

## 4. Como Definir Requisitos Mensuráveis de Desempenho (SLI, SLO, SLA e UX)

Requisitos vagos como *"o sistema deve ser rápido"* ou *"precisa aguentar bastante gente"* não são testáveis. Um requisito não funcional de desempenho deve especificar **cenário**, **carga**, **métrica**, **percentil** e **limiar numérico**.

### 4.1 A Hierarquia SLI, SLO e SLA (Google SRE)
Segundo o *Google Site Reliability Engineering (SRE) Book*, metas confiáveis seguem três camadas:
1. **SLI (*Service Level Indicator*):** o indicador quantitativo bruto medido no sistema (ex.: proporção de requisições `POST /matricula` respondidas em menos de 500 ms com status `2xx`).
2. **SLO (*Service Level Objective*):** a meta interna de engenharia associada ao SLI em uma janela de tempo (ex.: *"99% das requisições da API de matrícula devem responder em menos de 500 ms e a taxa de erro deve ser inferior a 0,5% sob 400 usuários simultâneos"*). O SLO orienta o **Orçamento de Erros (*Error Budget*)**.
3. **SLA (*Service Level Agreement*):** o acordo contratual ou institucional com o cliente/usuário final, que prevê consequências (multas, créditos ou penalidades) se descumprido. **Regra prática de SRE:** o SLO interno deve ser sempre mais rigoroso que o SLA externo, dando margem para a equipe agir antes que o contrato seja violado.

### 4.2 Limiares Baseados em Experiência Humana (Nielsen Norman Group)
Em pesquisas clássicas de usabilidade e psicologia da percepção humana publicadas por Jakob Nielsen (**Nielsen Norman Group — NN/g**), foram estabelecidos **três limites fundamentais de tempo de resposta** para interfaces interativas:

* **0,1 segundo (100 ms):** limite para o usuário sentir que o sistema reage **instantaneamente**. Não exige indicador de carregamento e mantém a sensação de manipulação direta.
* **1,0 segundo:** limite para manter o **fluxo de pensamento contínuo** sem interrupção. O usuário percebe um leve atraso, mas não perde o foco na tarefa. Acima de 1 a 2 segundos, é recomendável exibir *feedback* visual (barra de progresso ou indicador de carregamento).
* **10 segundos:** limite máximo para **manter a atenção do usuário** no diálogo com o sistema. Acima de 10 segundos, o usuário perde o foco, troca de tarefa ou **abandona o site/operação** caso não haja retorno claro de progresso e tempo estimado.

### 4.3 Limiares para Experiência Web: Google Core Web Vitals (`web.dev`)
Para aplicações web modernas, o **Google (`web.dev`)** define três métricas centrais avaliadas no **75º percentil (`p75`)** em dispositivos móveis e desktop:

| Métrica | Significado | O que Mede | Bom (Good) | Precisa Melhorar | Ruim (Poor) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LCP** (*Largest Contentful Paint*) | Velocidade de carregamento percebida | Tempo até renderizar o maior elemento visível de conteúdo na tela (*viewport*). | **$\le$ 2,5 s** | 2,5 s – 4,0 s | **> 4,0 s** |
| **INP** (*Interaction to Next Paint*) | Responsividade / interatividade (substituiu o antigo FID) | Latência de todas as interações (cliques, toques, teclado) durante toda a visita à página. | **$\le$ 200 ms** | 200 ms – 500 ms | **> 500 ms** |
| **CLS** (*Cumulative Layout Shift*) | Estabilidade visual | Soma de deslocamentos inesperados de layout durante o carregamento/uso. | **$\le$ 0,1** | 0,1 – 0,25 | **> 0,25** |

### 4.4 Exemplos Práticos de Requisitos Mensuráveis para um Sistema Escolar
* **Requisito de Carga (Backend):** *"O endpoint `POST /api/notas` deve sustentar 250 usuários virtuais simultâneos (taxa de rampa de 25 usuários/s por 10 min), mantendo `p95 < 800 ms`, `p99 < 1.500 ms` e taxa de erros HTTP 5xx `< 0,5%`."*
* **Requisito de Frontend (UX):** *"A página inicial do Portal do Aluno deve atingir `LCP <= 2,5 s`, `INP <= 200 ms` e `CLS <= 0,1` no percentil 75 em perfil de rede Fast 4G."*
* **Requisito de Recuperabilidade:** *"Após queda abrupta do serviço web principal, o sistema deve reiniciar automaticamente e voltar a aceitar requisições em até `RTO <= 60 segundos`, sem perda de matrículas já confirmadas (`RPO = 0`)."*

---

## 5. Ponto de Ruptura e Degradação sob Carga

O **ponto de ruptura (*breaking point*)** é o nível de carga em que o sistema deixa de responder dentro dos critérios mínimos aceitáveis ou entra em colapso total (erros em massa, travamento de processos, *Out of Memory* ou indisponibilidade).

Antes da ruptura total, existe um estágio crítico conhecido na engenharia de desempenho como **ponto de joelho (*knee point*) ou início da saturação**:

```text
Tempo de Resposta (ms)                 Vazão (req/s)
       |                     /                |         _______ (Platô de Saturação)
       |                    / (Ruptura)       |        /       \ (Colapso/Thrashing)
       |                   /                  |       /         \
       |            _____ /                   |      /
       |___________/  ^                       |_____/
       +--------------|--|--------> Carga     +-----|----|--------> Carga
                   Joelho Ruptura                Joelho Ruptura
```

1. **Zona Normal (Carga Leve a Moderada):** recursos têm folga; o tempo de resposta permanece praticamente plano e a vazão cresce linearmente com a entrada de novos usuários.
2. **Ponto de Joelho / Saturação:** algum recurso atinge 100% de utilização (ex.: *pool* de 20 conexões do banco lota, ou CPU atinge 100%). As requisições começam a formar fila. A vazão para de crescer e o tempo de resposta passa a subir exponencialmente.
3. **Ponto de Ruptura:** as filas estouram *timeouts*, processos travam por falta de memória ou *thread starvation*, clientes iniciam retentativas em cascata (*retry storms*) e a vazão despenca próxima de zero enquanto a taxa de erro se aproxima de 100%.

Identificar exatamente onde ficam o *joelho* e a *ruptura* permite configurar alertas preventivos, definir limites de *rate limiting* (controle de taxa) e dimensionar o *auto-scaling* antes que a queda aconteça em produção.

---

## 6. Teste de Recuperação, Continuidade e Engenharia do Caos

### 6.1 O que é Teste de Recuperação?
Pelo **Glossário ISTQB**, **teste de recuperação** (*recovery testing*, sinônimo de *recoverability testing*) é o teste conduzido para determinar a **recuperabilidade** de um produto de software — ou seja, sua capacidade de **restabelecer um nível especificado de desempenho e recuperar os dados diretamente afetados no caso de uma falha**, sem comprometer a integridade das informações (alinhado à subcaracterística *Recoverability* da **ISO/IEC 25010:2023**).

### 6.2 Tipos de Falha Testados na Recuperação
* **Falha de processo ou servidor de aplicação:** encerramento abrupto do container/processo (`kill -9`), estouro de memória (*OOM Kill*) ou reinício de servidor.
* **Falha ou indisponibilidade de banco de dados:** perda temporária de conexão com o SGBD, bloqueio de gravação ou necessidade de restauração de backup.
* **Falha de rede, DNS ou dependência externa:** queda de internet, aumento extremo de latência em API de pagamento/autenticação, perda de roteamento.
* **Pico pós-recuperação (*Thundering Herd*):** quando um sistema volta do ar, milhares de clientes acumulados reconectam-se ao mesmo tempo; o teste verifica se o sistema aguenta essa onda de retorno sem cair novamente.

### 6.3 Métricas e Mecanismos Fundamentais: RTO, RPO, Failover, Backup e Retentativa
Para validar a recuperação de forma objetiva, utilizam-se os seguintes conceitos de **Recuperação de Desastres (*Disaster Recovery — DR*)** e resiliência em código:

1. **RTO (*Recovery Time Objective* — Objetivo de Tempo de Recuperação):** tempo máximo tolerável que o sistema pode permanecer indisponível após uma falha. Responde à pergunta: *"Em quanto tempo a aplicação precisa voltar a funcionar?"*
2. **RPO (*Recovery Point Objective* — Objetivo de Ponto de Recuperação):** quantidade máxima aceitável de perda de dados medida em tempo. Responde à pergunta: *"Até que ponto no passado posso aceitar perder dados?"* Um RPO de 15 minutos exige backups ou replicação em intervalos de no máximo 15 minutos; um RPO de 0 exige replicação síncrona/transacional.
3. **Failover:** comutação automática (ou manual) da operação para um servidor, banco de dados ou região redundante (*standby*) quando o nó principal falha. Um *failover* automatizado reduz drasticamente o **RTO**.
4. **Backup e Restauração:** cópia periódica e segura dos dados que garante o cumprimento do **RPO**. Contudo, *backup não é recuperação por si só*: um backup nunca testado em restauração real pode estar corrompido ou demorar horas além do RTO para subir.
5. **Retentativa (*Retry*) com *Exponential Backoff* e *Jitter*:** quando uma requisição falha por erro transitório (timeout momentâneo), o cliente ou microsserviço pode tentar novamente. Porém, tentar imediatamente em loop sobrecarrega um servidor já ferido. Por isso aplica-se o **Exponential Backoff** (espera crescente: ex. 2 s, 4 s, 8 s, 16 s) combinado com **Jitter** (pequena variação aleatória no tempo de espera para espalhar as requisições e evitar o efeito manada/*thundering herd*). Em falhas prolongadas, combina-se também o padrão **Circuit Breaker** (disjuntor), que interrompe chamadas a um serviço caído por alguns segundos para protegê-lo até se recuperar.

### 6.4 Engenharia do Caos e Netflix Chaos Monkey
Enquanto testes tradicionais de recuperação simulam falhas controladas em ambiente de homologação, a **Engenharia do Caos** leva essa validação a sistemas distribuídos reais.

* **Origem na Netflix:** por volta de 2010, ao migrar para a AWS em arquitetura de microsserviços, a engenharia da Netflix criou o **Chaos Monkey** (parte da suíte **Simian Army**, que incluía também ferramentas como o *Chaos Kong* para simular queda de uma região inteira da AWS). O *Chaos Monkey* encerrava aleatoriamente instâncias de máquinas virtuais **em produção durante o horário comercial**, forçando as equipes a construírem serviços tolerantes a falhas e com recuperação automática.
* **Definição Oficial (`principlesofchaos.org`):** *"Engenharia do Caos é a disciplina de experimentar em um sistema para construir confiança na capacidade do sistema de suportar condições turbulentas em produção."*
* **Os 5 Princípios da Engenharia do Caos:**
  1. **Construir uma hipótese sobre o comportamento em estado estacionário (*steady state*):** definir métricas mensuráveis de saúde normal (latência, vazão, taxa de erro).
  2. **Variar eventos do mundo real:** injetar falhas realistas (queda de servidores, latência de rede, disco cheio, erro em APIs).
  3. **Executar experimentos em produção:** ambientes de teste raramente reproduzem a complexidade e o tráfego reais da produção.
  4. **Automatizar experimentos continuamente:** rodar de forma recorrente em vez de testes manuais isolados.
  5. **Minimizar o raio de explosão (*blast radius*):** conter o experimento e ter mecanismos automáticos de parada imediata caso o impacto ao usuário ultrapasse o limite seguro.

---

## 7. Medição de Tempo em Testes de Interface vs. Testes de Carga

### 7.1 Como Medir Tempo de Resposta em Testes de Interface (UI)
Ferramentas de automação visual de navegador (como o **Selenium IDE**) permitem validar fluxos reais de usuário (abrir página, preencher formulário, clicar em "Enviar", aguardar resultado) e registrar tempos do ponto de vista do cliente.

De acordo com a documentação do **Selenium IDE**:
1. **Espera explícita por elemento (`waitForElementVisible`):** pausa a execução do teste até que o seletor alvo apareça no DOM e esteja visível (`display != 'none'`, `visibility != 'hidden'` e dimensões maiores que zero).
2. **Controle de *Timeout* (`setTimeout`):** comandos de espera e abertura no Selenium IDE possuem *timeout* padrão de **30 segundos** (`30000 ms`). Se o elemento não surgir dentro desse prazo, o teste falha por *timeout*. Pode-se alterar o limite explicitamente com o comando `setTimeout` (ex.: `60000` para 60 segundos ou `5000` para 5 segundos em verificações rigorosas de SLA).
3. **Medição do tempo de cada etapa (`executeScript` + `echo`):** nas versões modernas do Selenium IDE (baseadas no Selenium 4+; antigamente usava-se `storeEval`), pode-se capturar timestamps antes e depois da ação e da espera explícita:
   * Capturar início: `executeScript` -> `return new Date().getTime();` -> armazenar na variável `inicio`.
   * Executar ação (ex.: `click`) + `waitForElementVisible` no elemento de confirmação.
   * Capturar fim: `executeScript` -> `return new Date().getTime();` -> armazenar em `fim`.
   * Calcular duração: `executeScript` -> `return (${fim} - ${inicio});` -> armazenar em `duracaoMs`.
   * Exibir no log: `echo` -> `Etapa concluida em ${duracaoMs} ms`.

Em conjunto, o **Microsoft Edge DevTools** (baseado no Chromium) complementa essa medição na aba **Rede (*Network*)** mostrando o detalhamento de cada requisição (DNS, conexão TCP/TLS, espera/TTFB e download), permitindo simular conexões lentas via **Throttling** (*Slow 4G*, *Fast 4G*, *3G*, *Offline*) — que atua na camada de requisições do navegador — e gerar auditorias automatizadas com o **Lighthouse** (que por padrão aplica *simulated throttling* matemático para estimar comportamento móvel, podendo ser alternado nas configurações para *DevTools throttling* aplicado em tempo real).

### 7.2 Por que Testes de Interface NÃO Substituem Testes de Carga?
Um erro frequente de iniciantes é tentar "testar carga" abrindo dezenas de navegadores automatizados com Selenium. Testes de UI e testes de carga têm papéis diferentes e **não são intercambiáveis**:

1. **Consumo extremo de CPU e RAM por navegador:** cada instância real de navegador (Edge, Chrome, Firefox) consome centenas de megabytes de RAM, além de CPU e renderização gráfica/JS. Uma máquina comum trava tentando rodar 20–50 navegadores simultâneos, enquanto ferramentas de carga de protocolo (**k6**, **JMeter**, **Locust**) simulam **milhares de usuários virtuais** no mesmo computador disparando requisições HTTP leves.
2. **Custo proibitivo de infraestrutura:** simular 5.000 usuários reais via navegadores exigiria dezenas ou centenas de servidores em nuvem em paralelo, tornando o teste caro e lento de orquestrar.
3. **Foco do diagnóstico (Cliente vs. Servidor):** o teste de UI mede tempo de renderização JavaScript, CSS e fluxo funcional no navegador do cliente. O teste de carga isola capacidade do backend, contenção de threads, *pool* de conexões do banco de dados, vazamentos de memória e vazão em RPS. Quando um teste de UI dá *timeout* sob estresse, ele apenas diz que "a tela não carregou", sem isolar se a trava foi no navegador, na rede ou no banco.
4. **Fragilidade de manutenção (*Brittle Tests*):** testes de UI dependem de seletores CSS/XPath e layout visual; qualquer mudança em um botão ou classe CSS quebra o script, atrapalhando ciclos contínuos de engenharia de desempenho.

> **Regra de ouro:** Use **DevTools/Lighthouse e Selenium/Playwright** para medir a **experiência percebida de 1 usuário** (*Single-User Performance*, Core Web Vitals e tempos de etapa funcional); use **k6, JMeter ou Locust** para gerar **volume e concorrência massiva** contra servidores e APIs.

---

## 8. Ferramentas de Mercado e Comparativo Técnico

| Ferramenta | Categoria | Linguagem / Interface | Pontos Fortes | Quando Usar no Curso / Projeto |
| :--- | :--- | :--- | :--- | :--- |
| **Grafana k6** | Teste de carga e estresse (código) | JavaScript (ES6+), execução em Go via CLI | Muito leve (alta vazão em pouca RAM), possui *Thresholds* nativos para CI/CD (`p(95) < 500`, `rate < 0.01`), métricas HTTP detalhadas (`http_req_duration`, `http_req_waiting`, `http_req_failed`). | Ideal para desenvolvedores modernos, testes de APIs REST/GraphQL e automação em pipelines CI/CD. |
| **Apache JMeter** | Teste de carga multiprotocolo | Java (GUI para modelagem + CLI/Non-GUI para execução) | Padrão clássico corporativo; suporta HTTP, JDBC (banco), SOAP, FTP,JMS; organiza carga via *Thread Groups* (usuários, *ramp-up*, *loop*) e relatórios via *Listeners*. *Atenção:* rodar testes pesados sempre em modo Non-GUI (`-n -t`). | Projetos Java/corporativos e testes que precisam atingir protocolos além de HTTP (ex.: direto no banco via JDBC). |
| **Locust** | Teste de carga em código | Python (`locustfile.py`) + Web UI (`localhost:8089`) | Escrita natural em Python (`HttpUser`, `@task`, `between` para *think time*); configuração intuitiva de `--users` (`-u`) e `--spawn-rate` (`-r`); fácil de estender e distribuir em múltiplos nós. | Equipes com familiaridade em Python que desejam fluxos de usuário complexos e painel web em tempo real. |
| **Microsoft Edge DevTools & Lighthouse** | Diagnóstico de frontend e rede (1 usuário) | Interface nativa no navegador Edge (`F12`) | Aba *Network* detalha *waterfall* e TTFB; *Network Conditions* simula *Slow 4G* / *Offline*; *Lighthouse* audita LCP, INP/TBT, CLS, acessibilidade e SEO. | Etapa inicial de otimização de páginas web, depuração de lentidão de assets e simulação de falha de rede (*Offline*). |
| **Selenium IDE** | Automação visual de UI (gravação e reprodução) | Extensão visual de navegador (sem código obrigatório) | Baixíssima barreira de entrada; grava cliques e digitação; permite comandos de espera (`waitForElementVisible`), `setTimeout`, cálculos JS (`executeScript`) e logs (`echo`). | Práticas didáticas, testes funcionais regressivos rápidos e medição de tempo de etapas na interface para 1 usuário. |
| **Netflix Chaos Monkey** | Engenharia do Caos | Go / integração com Spinnaker / infraestrutura em nuvem | Encerra instâncias aleatoriamente em produção para validar *auto-healing*, *failover* e resiliência contínua. | Sistemas maduros distribuídos em nuvem que já possuem redundância e monitoramento consolidados. |

### 8.1 Exemplos Curtos de Scripts (k6 e Locust)

**Exemplo em Grafana k6 (`teste-carga.js`) — com Thresholds de SLO:**
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 50 },  // rampa até 50 usuários virtuais
    { duration: '1m', target: 50 },   // platô de carga
    { duration: '20s', target: 0 },   // desaceleração
  ],
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'], // p95 < 500ms, p99 < 1s
    http_req_failed: ['rate<0.01'],                 // taxa de erro < 1%
  },
};

export default function () {
  const res = http.get('http://localhost:3000/notas');
  check(res, { 'status é 200': (r) => r.status === 200 });
  sleep(1); // think time de 1 segundo
}
```

**Exemplo em Locust (`locustfile.py`) — simulando perfil de navegação:**
```python
from locust import HttpUser, task, between

class AlunoUser(HttpUser):
    wait_time = between(1, 3) # simula o usuário lendo a tela entre ações

    @task(3)
    def ver_inicio(self):
        self.client.get("/")

    @task(1)
    def consultar_boletim(self):
        self.client.get("/boletim?semestre=2026-1")
```
*Execução via linha de comando (sem UI):* `locust -f locustfile.py --headless -u 100 -r 10 -H http://localhost:3000` (100 usuários finais, entrando 10 por segundo).

---

## 9. Casos Reais Documentados de Quedas por Excesso de Acesso e Falhas de Recuperação

Estudar incidentes reais ajuda a entender como gargalos técnicos, falta de testes de carga e dependências ocultas derrubam até as maiores infraestruturas do mundo.

### 9.1 HealthCare.gov (EUA, Outubro de 2013) — Lançamento sem Teste Integrado de Carga
* **Contexto:** Portal federal criado para viabilizar inscrições em planos de saúde do *Affordable Care Act*.
* **Números documentados (Comitê da Câmara / QSSI e Relatório GAO-14-694):**
  * Um boletim interno de testes da contratada QSSI (*ACA Daily Testing Bulletin*), conduzido na noite de **30 de setembro de 2013** (horas antes da estreia em 1º de outubro), revelou que o ambiente suportava apenas **1.100 usuários simultâneos** antes que os tempos de resposta degradassem severamente ou o sistema travasse.
  * A arquitetura havia sido planejada originalmente para **50.000 a 60.000 usuários simultâneos**, mas no dia do lançamento o portal recebeu cerca de **250.000 visitantes simultâneos**.
  * Resultado no 1º dia: de milhões de visitantes únicos, apenas **6 pessoas** conseguiram concluir o cadastro e a inscrição. Uma avaliação independente pré-lançamento havia apontado **45 erros críticos** e mais de **300 defeitos graves** não corrigidos.
* **Lição (Relatório GAO-14-694):** Lançar um sistema complexo multi-fornecedores sem verificação formal de requisitos de desempenho e sem **teste de carga ponta a ponta integrado** leva ao colapso imediato no primeiro contato com o público real.

### 9.2 Ticketmaster — Pré-venda *The Eras Tour* de Taylor Swift (Novembro de 2022)
* **Contexto:** Pré-venda de ingressos nos Estados Unidos em **15 de novembro de 2022**, utilizando sistema de *Verified Fan* para filtrar demanda.
* **Números documentados:**
  * **3,5 milhões** de pessoas pré-registradas (1,5 milhão receberam códigos de convite; 2 milhões ficaram em lista de espera).
  * O sistema recebeu **3,5 bilhões de requisições totais** naquele dia — cerca de **4 vezes maior** que o recorde histórico anterior da Ticketmaster — impulsionadas por fãs com e sem código e por enxurradas de *bots* atuando de forma semelhante a um ataque DDoS.
  * A própria empresa estimou uma **taxa de erro de aproximadamente 15%** nas interações (falhas na validação de códigos, sessões derrubadas e filas congeladas). Ainda assim, **2,4 milhões de ingressos** foram vendidos no primeiro dia (recorde mundial), mas a venda para o público geral precisou ser cancelada.
* **Lição:** Testes de **pico (*spike*)** precisam considerar tráfego malicioso/automatizado (*bots*) além dos usuários legítimos, e os gargalos de validação de token/sessão frequentemente quebram antes dos servidores estáticos.

### 9.3 Black Friday e Cyber Monday — Varejo Digital sob Surtos Sazonais
* **Costco (Thanksgiving / Black Friday, 28 de novembro de 2019):**
  * Com as lojas físicas fechadas no feriado de Ação de Graças nos EUA, o site tornou-se o único canal para promoções antecipadas.
  * A plataforma sofreu uma queda grave que durou entre **16 e 16,5 horas**, afetando cerca de **2,65 milhões de compradores** e gerando um prejuízo estimado em **US$ 11 milhões** (aproximadamente US$ 10,9 milhões em vendas online perdidas, segundo estimativas baseadas na receita média por minuto).
* **Target (Cyber Monday, 30 de novembro de 2015):**
  * Às 10h (ET), uma promoção de 15% de desconto gerou tráfego **duas vezes maior** que o dia mais movimentado anterior da história da empresa, causando instabilidades e indisponibilidades intermitentes por **40 a 60 minutos**. A Target recorreu a um mecanismo de **fila virtual (*metering*)** exibindo mensagens de espera para impedir que o banco de dados colapsasse por completo.
* **Cenário no Brasil:** Na Black Friday brasileira — evento fortemente digital que projeta movimentações anuais entre **R$ 11 bilhões e R$ 17 bilhões** — o maior ponto de pressão costuma ocorrer à meia-noite de sexta-feira sobre APIs de login, cálculo de estoque, frete e meios de pagamento instantâneos (como Pix e cartões), exigindo escalonamento elástico em nuvem e *cache* agressivo.

### 9.4 Portais Públicos Brasileiros: ENEM, Sisu, Meu INSS, Caixa Tem e o Gargalo do `gov.br`
No Brasil, grandes eventos calendáricos concentram milhões de cidadãos no mesmo minuto em serviços públicos digitais:
* **O gargalo centralizado do `gov.br`:** A plataforma unificada de identidade digital do governo federal já ultrapassou **179 milhões de cadastros**. Serviços como **Página do Participante do ENEM**, **Sisu**, **Meu INSS** e integrações operadas por **Serpro** e **Dataprev** compartilham essa porta de entrada. Quando há picos simultâneos, falhas na autenticação causam indisponibilidade em cascata em diversos serviços.
* **Sisu 2024 e Sisu 2025 (MEC):**
  * Em **30 de janeiro de 2024**, data da divulgação dos resultados da edição que somou **mais de 1,2 milhão de inscrições**, o portal enfrentou forte instabilidade e ficou inacessível pela manhã; somado ao estresse operacional, uma falha de publicação expôs uma lista provisória não homologada por cerca de **25 minutos**, exigindo retirada do ar e republicação posterior.
  * Em **26 de janeiro de 2025**, novamente no dia de divulgação de resultados, o portal do Sisu apresentou instabilidade generalizada com telas de manutenção e atraso na liberação das listas.
* **Caixa Tem e Auxílio Emergencial (2020–2021):**
  * Operando pagamentos sociais para dezenas de milhões de brasileiros e cruzamento de dados pela **Dataprev**, o aplicativo registrou médias de **centenas de milhares de acessos por hora** e milhões de operações diárias.
  * Para evitar a queda total da infraestrutura bancária, a Caixa adotou uma **sala de espera virtual** (fila digital com tempo de espera), ilustrando na prática o conceito de *degradação graciosa* e controle de admissão (*throttling*).

### 9.5 Queda da AWS Região `us-east-1` (07 de dezembro de 2021) — *Retry Storm* e Cegueira de Monitoramento
* **Fonte oficial:** Post-mortem público `aws.amazon.com/message/12721/`.
* **O que aconteceu:** Às **7h30 PST**, uma atividade rotineira e automatizada de escalonamento (*scaling*) na rede principal da AWS na Virgínia do Norte (`us-east-1`) disparou um comportamento inesperado em um grande volume de clientes da **rede interna** da AWS.
* **Falha em cascata e recuperação difícil:**
  * Clientes internos inundaram os dispositivos de tradução/roteamento (NAT) que ligam a rede interna à rede principal com uma avalanche de conexões.
  * Quando os dispositivos saturaram e ocorreram *timeouts*, a lógica automática de retentativa dos clientes gerou uma **tempestade de retentativas (*retry storm*)** que manteve os links congestionados.
  * Como as ferramentas internas de telemetria e o failover do próprio **AWS Service Health Dashboard** dependiam da rede congestionada, os engenheiros ficaram inicialmente "voando às cegas" e sem conseguir atualizar o status público com agilidade.
  * Serviços essenciais como EC2, S3, DynamoDB, Lambda, ECS, EKS e grandes plataformas (Netflix, Disney+, Slack, ferramentas de logística da própria Amazon) sofreram degradação severa por cerca de **5 a 7 horas** (chegando a ~9 horas em serviços periféricos).
* **Lições:** Limitar taxas de conexão entre planos de controle internos e **desacoplar ferramentas de monitoramento e status** da infraestrutura que está sendo monitorada.

### 9.6 Queda Global do Facebook / Meta (04 de outubro de 2021) — BGP e o *Catch-22* da Recuperação
* **Fontes oficiais:** Relatórios de Santosh Janardhan (VP de Infraestrutura da Meta) em `engineering.fb.com/2021/10/04/networking-traffic/outage/` e `engineering.fb.com/2021/10/05/security/october-4-outage/`.
* **O que aconteceu:** Durante uma rotina de manutenção, um comando destinado a avaliar a capacidade disponível do **backbone global de fibra** da Meta acabou **desconectando todas as conexões do backbone** entre os data centers da empresa. Uma ferramenta de auditoria que deveria barrar comandos perigosos falhou por causa de um *bug*.
* **Por que o mundo inteiro perdeu acesso:** Sem comunicação entre data centers, os servidores DNS autoritativos da Meta perderam os *health checks* internos e, por protocolo de segurança, **retiraram seus anúncios de rotas BGP (Border Gateway Protocol)**. Na prática, Facebook, Instagram, WhatsApp e Messenger "desapareceram" das tabelas de roteamento da internet por **quase 6 horas**.
* **A falha na recuperação (*Catch-22*):**
  * Como os sistemas internos, painéis de administração, ferramentas de acesso remoto e até sistemas de crachás/portas dependiam da mesma rede interna que havia caído, os engenheiros ficaram **bloqueados do lado de fora** remotamente.
  * Foi necessário enviar equipes **presencialmente aos data centers** para conectar laptops diretamente aos consoles físicos dos roteadores de backbone e restaurar a configuração.
  * Ao religar o sistema e reanunciar o BGP, ocorreu um pico de **aproximadamente 30x no tráfego** de DNS/reconexões, exigindo controle cuidadoso de entrada para evitar uma segunda queda imediata.
* **Lições:** Ferramentas de acesso de emergência (*out-of-band management*) e recuperação **nunca** podem depender da mesma infraestrutura que podem precisar consertar; além disso, a recuperação exige proteção contra o pico de reconexão pós-queda.

---

## 10. Roteiro de Prática Guiada (90 Minutos): Medição de Tempos e Teste de Recuperação em Site Escolar

### Contexto da Prática
* **Aplicação Alvo:** Site escolar de prática (ex.: *Portal Acadêmico / Sistema de Matrícula ou Biblioteca* rodando localmente em `http://localhost:3000` ou servidor de laboratório da turma, com backend local que possa ser parado e reiniciado pelo instrutor ou aluno).
* **Ferramentas necessárias no computador do aluno:**
  * Navegador **Microsoft Edge** (com **DevTools** — `F12`).
  * Extensão **Selenium IDE** (ou ferramenta visual equivalente de gravação e reprodução no navegador).
  * Acesso ao terminal/serviço do site escolar local (para simular a falha controlada na etapa de recuperação).

### Cronograma Resumido (90 min)
| Tempo | Etapa | Objetivo Principal |
| :--- | :--- | :--- |
| **00 – 10 min** | **1. Preparação e Definição de SLOs** | Definir o fluxo crítico e metas mensuráveis antes de testar. |
| **10 – 30 min** | **2. Diagnóstico com Edge DevTools e Lighthouse** | Medir carregamento, TTFB, *throttling* de rede e Core Web Vitals. |
| **30 – 60 min** | **3. Automação Visual e Medição por Etapa (Selenium IDE)** | Gravar fluxo, usar `waitForElementVisible`, `executeScript` e `echo` para cronometrar etapas. |
| **60 – 80 min** | **4. Teste de Recuperação Controlado (RTO / Retentativa / Dados)** | Simular queda do servidor e perda de rede, medir RTO e verificar integridade. |
| **80 – 90 min** | **5. Registro de Evidências e Fechamento** | Consolidar tabela de resultados, classificar aprovação/reprovação e discutir melhorias. |

---

### Passo a Passo Detalhado

#### Etapa 1 (00–10 min): Alinhamento e Requisitos Mensuráveis
1. O instrutor verifica se o site escolar de prática está ativo (ex.: `http://localhost:3000`) e apresenta o fluxo crítico da aula: **Login -> Consulta de Notas/Disciplinas -> Envio de Solicitação/Matrícula**.
2. Em duplas, os alunos anotam os **critérios de aceitação (SLOs do laboratório)** que usarão para julgar o sistema:
   * **Meta de Carregamento Web:** `LCP <= 2,5 s` e `CLS <= 0,1` (padrão web.dev).
   * **Meta de Fluxo na Interface:** login e exibição do painel em até **3.000 ms (3 s)**; consulta de tabela em até **1.500 ms (1,5 s)**.
   * **Meta de Recuperação:** após parada e reinício do servidor web/API, o sistema deve voltar a responder em **RTO <= 30 segundos**, sem corromper o último registro salvo (**RPO = 0** para transações já confirmadas).

#### Etapa 2 (10–30 min): Medição no Microsoft Edge DevTools (Rede, Throttling e Lighthouse)
1. Abra o site escolar no **Microsoft Edge** e pressione `F12` para abrir o **DevTools**.
2. Vá à aba **Rede (*Network*)**, marque a opção **Desabilitar cache (*Disable cache*)** e recarregue a página (`Ctrl+R`).
   * Observe o rodapé da aba Rede: tempo total de carregamento (*Load*), número de requisições e tamanho transferido.
   * Clique na requisição principal do documento HTML ou da API JSON e abra a sub-aba **Temporização (*Timing*)** para anotar o **Tempo de espera (TTFB)**.
3. **Simulação de rede lenta (*Throttling*):** no menu suspenso de rede (onde está *Sem limitação / No throttling*), altere para **4G Rápido (*Fast 4G*)** e depois **3G Lento (*Slow 3G*)**. Recarregue a página e compare:
   * A página continua usável abaixo dos **10 segundos** (limite de abandono do NN/g)?
   * Há indicador visual (*spinner* / *skeleton*) enquanto os dados não chegam?
4. **Auditoria Lighthouse:** na barra de ferramentas do DevTools, abra a aba **Lighthouse**, selecione a categoria **Desempenho (*Performance*)** em modo **Dispositivo Móvel** (ou Desktop) e clique em **Analisar carregamento da página**.
   * Anote os valores obtidos de **LCP**, **CLS** e **TBT/INP** e compare com a tabela da `web.dev`.

#### Etapa 3 (30–60 min): Medição de Tempo por Etapa no Selenium IDE
1. Abra a extensão **Selenium IDE**, crie um novo projeto (`Pratica-Performance-SENAI`) e um novo teste (`Fluxo_Matricula_Tempo`).
2. Configure a URL base (`http://localhost:3000`) e clique em **Gravar (*Record*)**.
3. Execute manualmente no navegador o fluxo completo:
   * Abrir página inicial -> preencher usuário e senha -> clicar em *Entrar* -> aguardar painel carregar -> clicar em *Solicitar Matrícula / Consultar Notas* -> confirmar mensagem de sucesso.
4. Pare a gravação. Agora, edite os passos inserindo **esperas explícitas (`waitForElementVisible`)**, **controle de timeout (`setTimeout`)** e **cronômetro JavaScript (`executeScript` + `echo`)** entre as etapas críticas, seguindo a estrutura abaixo:

| Ordem | Command | Target | Value | Finalidade Pedagógica |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `setTimeout` | *(vazio)* | `10000` | Define timeout máximo de 10 s (limite de atenção NN/g; padrão do IDE é 30 s). |
| 2 | `open` | `/` | *(vazio)* | Abre a página inicial do site escolar. |
| 3 | `type` | `id=usuario` | `aluno01` | Preenche o campo de login. |
| 4 | `type` | `id=senha` | `123456` | Preenche a senha. |
| 5 | `executeScript` | `return new Date().getTime();` | `tInicioLogin` | Marca o timestamp inicial antes de enviar o login. |
| 6 | `click` | `id=btn-entrar` | *(vazio)* | Dispara a ação de login. |
| 7 | `waitForElementVisible` | `css=#painel-aluno` | *(vazio)* | Aguarda o painel aparecer de fato no DOM. |
| 8 | `executeScript` | `return new Date().getTime();` | `tFimLogin` | Marca o timestamp assim que o painel ficou visível. |
| 9 | `executeScript` | `return (${tFimLogin} - ${tInicioLogin});` | `tempoLoginMs` | Calcula o tempo real da etapa em milissegundos. |
| 10 | `echo` | `Etapa Login concluida em: ${tempoLoginMs} ms` | *(vazio)* | Imprime a medição no Log do Selenium IDE. |
| 11 | `executeScript` | `return new Date().getTime();` | `tInicioConsulta` | Inicia medição da etapa de consulta/matrícula. |
| 12 | `click` | `id=menu-notas` | *(vazio)* | Navega para a consulta de notas/matrícula. |
| 13 | `waitForElementVisible` | `css=#tabela-notas` | *(vazio)* | Espera explícita pela renderização da tabela. |
| 14 | `executeScript` | `return new Date().getTime();` | `tFimConsulta` | Marca o timestamp final após a tabela aparecer. |
| 15 | `executeScript` | `return (${tFimConsulta} - ${tInicioConsulta});` | `tempoConsultaMs` | Calcula a duração da consulta em milissegundos. |
| 16 | `echo` | `Etapa Consulta concluida em: ${tempoConsultaMs} ms` | *(vazio)* | Registra o tempo da segunda etapa no log. |

*(Dica didática para os alunos: no Selenium IDE, `${variavel}` serve apenas para interpolar variáveis armazenadas anteriormente; expressões JavaScript como `new Date().getTime()` devem ser avaliadas diretamente em `executeScript` sem `${}`.)*

5. **Execução repetida:** execute o teste **5 vezes seguidas** (sem throttling e depois com throttling no Edge se suportado na mesma aba/contexto) e anote os 5 tempos no caderno/planilha para calcular **média** e **pior caso (máximo)**. Discutir: *por que a 1ª execução costuma ser mais lenta que as seguintes (cold start / cache)?*

#### Etapa 4 (60–80 min): Teste de Recuperação Controlado
Nesta etapa, o aluno testa a **confiabilidade e recuperabilidade** do site escolar em dois cenários de falha:

* **Cenário A — Queda de Rede / Modo Offline (Comportamento do Frontend):**
  1. No Edge DevTools (aba *Network*), mude o perfil para **Offline**.
  2. Tente clicar em *Consultar Notas* ou enviar o formulário no site escolar (ou rode o script do Selenium IDE).
  3. **Verifique:** O site exibe uma mensagem amigável de erro de conexão ou trava silenciosamente em carregamento infinito? Ao voltar o perfil de rede para *Sem limitação*, o usuário consegue tentar novamente sem precisar fechar o navegador e sem duplicar formulários enviados?
* **Cenário B — Queda Abrupta do Servidor e Medição de RTO/RPO:**
  1. Primeiro, realize uma ação de escrita válida (ex.: cadastrar ou confirmar uma solicitação de matrícula) e confirme que apareceu na lista.
  2. O instrutor (ou o aluno no servidor local) **derruba abruptamente** o processo do servidor backend (ex.: `Ctrl+C` no terminal Node/Python/Java ou parada do serviço).
  3. Execute o teste do Selenium IDE durante a queda: observe o comportamento do navegador e o erro exibido após o `setTimeout` (ex.: erro `ERR_CONNECTION_REFUSED`, página de erro amigável ou timeout no `waitForElementVisible`).
  4. **Dispare um cronômetro** e reinicie o servidor backend. Assim que o comando terminar de subir, execute novamente o teste de verificação no Selenium IDE até que o painel carregue com sucesso.
  5. **Meça e valide:**
     * **RTO medido:** quanto tempo levou entre a queda, o reinício e a primeira resposta válida do sistema? Cumpriu a meta de `<= 30 s`?
     * **RPO e integridade:** a matrícula salva *antes* da queda permaneceu gravada no banco de dados após o reinício (`RPO = 0`)? Houve registros duplicados ou corrompidos?

#### Etapa 5 (80–90 min): Registro de Evidências e Debriefing
Cada dupla preenche o quadro final de evidências para entrega ao instrutor:

```markdown
### Relatório Rápido de Evidências – Prática 90 min
- **Sistema testado:** Site Escolar Local
- **Métricas DevTools / Lighthouse (Sem throttling vs. Fast 4G):**
  - TTFB: ___ ms | LCP: ___ s | CLS: ___
- **Tempos no Selenium IDE (5 execuções):**
  - Login (`Etapa Login`): Média = ___ ms | Pior caso = ___ ms | Meta <= 3000 ms: [ ] Passou [ ] Falhou
  - Consulta (`Etapa Consulta`): Média = ___ ms | Pior caso = ___ ms | Meta <= 1500 ms: [ ] Passou [ ] Falhou
- **Teste de Recuperação:**
  - Comportamento em modo Offline: [ ] Mensagem clara [ ] Travou/Erro genérico
  - RTO medido após reinício do servidor: ___ segundos (Meta <= 30 s: [ ] Passou [ ] Falhou)
  - Dados anteriores preservados (RPO = 0)? [ ] Sim [ ] Não
- **Conclusão Técnica:** Por que este teste de interface NÃO prova que o site suporta 500 alunos simultâneos no dia da matrícula? O que deveria ser usado na próxima etapa (k6, JMeter ou Locust)?
```

---

## 11. Quiz de Fixação (15 Questões com Gabarito Comentado)

### Perguntas

**1. Segundo a norma ISO/IEC 25010:2023, qual subcaracterística da Confiabilidade mede a capacidade de um sistema recuperar dados diretamente afetados e restabelecer seu estado desejado após uma interrupção?**
- a) Tolerância a falhas (*Fault Tolerance*)
- b) Comportamento temporal (*Time Behavior*)
- c) Recuperabilidade (*Recoverability*)
- d) Utilização de recursos (*Resource Utilization*)
- e) Ausência de falhas (*Faultlessness*)

**2. Uma equipe executa um teste aplicando uma carga constante equivalente ao horário comercial normal durante 8 horas contínuas e descobre que a memória RAM do servidor cresce sem parar até travar na 6ª hora. Qual tipo de teste foi executado e qual problema típico ele revelou?**
- a) Teste de pico (*Spike*); revelou erro de *auto-scaling*.
- b) Teste de resistência (*Soak/Endurance*); revelou vazamento de memória (*memory leak*).
- c) Teste de fumaça (*Smoke*); revelou erro de sintaxe no script.
- d) Teste de escalabilidade; revelou falta de balanceador de carga.
- e) Teste de interface; revelou problema de CLS.

**3. Qual é a principal diferença entre Teste de Carga (*Load Testing*) e Teste de Estresse (*Stress Testing*) conforme o ISTQB CT-PT?**
- a) O teste de carga só usa Python e o de estresse só usa Java.
- b) O teste de carga avalia o sistema em volumes esperados/normais ou de pico previsto; o teste de estresse empurra o sistema no limite ou além da sua capacidade projetada (ou com recursos reduzidos) para encontrar o ponto de ruptura.
- c) O teste de carga mede erros HTTP e o de estresse mede apenas layout visual no navegador.
- d) O teste de estresse é sempre executado manualmente no Edge DevTools.
- e) Não há diferença; são sinônimos exatos no glossário ISTQB.

**4. Em um teste de API, 98 requisições responderam em 40 ms e 2 requisições travaram por 8.000 ms (8 s) devido a um bloqueio no banco. Por que olhar apenas a média (cerca de 199 ms) é perigoso, e qual métrica expõe esse problema?**
- a) Porque a média esconde outliers lentos; os percentis altos (`p95`, `p99`) expõem a latência de cauda (*tail latency*).
- b) Porque a média só mede memória RAM; a vazão (RPS) expõe o problema.
- c) Porque a média sempre arredonda para zero; o TTFB expõe o erro 500.
- d) Porque médias não podem ser calculadas em milissegundos; apenas o CLS resolve.
- e) Porque a média mede apenas o frontend e ignora o backend.

**5. De acordo com o Google (`web.dev`), quais são os limiares recomendados ("Good") para os três Core Web Vitals avaliados no 75º percentil (`p75`)?**
- a) LCP $\le$ 5,0 s; INP $\le$ 500 ms; CLS $\le$ 0,5
- b) LCP $\le$ 1,0 s; INP $\le$ 100 ms; CLS $\le$ 0,01
- c) LCP $\le$ 2,5 s; INP $\le$ 200 ms; CLS $\le$ 0,1
- d) LCP $\le$ 10 s; INP $\le$ 1,0 s; CLS $\le$ 0,25
- e) LCP $\le$ 4,0 s; INP $\le$ 200 ms; CLS $\le$ 1,0

**6. Nas pesquisas da Nielsen Norman Group (NN/g) sobre percepção humana de tempo de resposta em interfaces, o que representam respectivamente os limites de 0,1 s, 1,0 s e 10 s?**
- a) Erro de DNS, erro de TCP e erro de SSL.
- b) Resposta percebida como instantânea (0,1 s); fluxo contínuo de pensamento sem interrupção (1,0 s); limite máximo de atenção antes de grande risco de abandono sem feedback (10 s).
- c) Tempo de backup, tempo de failover e tempo de RPO.
- d) Limite de CPU, limite de RAM e limite de disco.
- e) Tempo mínimo de teste *soak*, tempo de *ramp-up* e tempo de *timeout* do Selenium.

**7. Um hospital define que seu sistema de prontuário eletrônico pode ficar fora do ar por no máximo 10 minutos após uma falha, e que os backups devem garantir perda máxima de dados equivalente aos últimos 5 minutos de operação. Esses valores referem-se respectivamente a:**
- a) RPO = 10 min e RTO = 5 min.
- b) SLI = 10 min e SLA = 5 min.
- c) RTO = 10 min e RPO = 5 min.
- d) `p95` = 10 min e `p99` = 5 min.
- e) Timeout = 10 min e Backoff = 5 min.

**8. Por que algoritmos de retentativa automática (*retry*) devem utilizar *Exponential Backoff* com *Jitter* em sistemas distribuídos?**
- a) Para aumentar o consumo de CPU intencionalmente durante testes *smoke*.
- b) Para evitar que milhares de clientes falhando tentem reconectar simultaneamente no mesmo instante (*thundering herd* / *retry storm*), dando tempo ao servidor sobrecarregado para se recuperar.
- c) Para desativar todos os backups e acelerar o RPO.
- d) Para substituir o balanceador de carga em ambientes locais.
- e) Para reduzir o tamanho dos arquivos CSS no navegador.

**9. Qual característica define o uso de *Thresholds* (limiares) no Grafana k6?**
- a) São seletores CSS usados para clicar em botões de formulário.
- b) São critérios automatizados de aprovação/reprovação baseados em métricas (ex.: `p(95) < 500` ou `rate < 0.01`) que fazem o k6 retornar código de saída diferente de zero em pipelines CI/CD quando violados.
- c) São ferramentas de hardware para desconectar cabos de fibra óptica.
- d) São gráficos exclusivos da interface Java do JMeter.
- e) São parâmetros obrigatórios para medir CLS no Lighthouse.

**10. Ao executar um teste de carga pesado no Apache JMeter, por que a documentação oficial recomenda usar o modo linha de comando (Non-GUI) em vez de deixar *Listeners* gráficos pesados (como *View Results Tree*) abertos durante a execução?**
- a) Porque o modo Non-GUI converte o projeto automaticamente para Python.
- b) Porque *Listeners* gráficos pesados consomem muita memória e CPU no gerador de carga, podendo distorcer as métricas e travar o próprio JMeter.
- c) Porque o JMeter não suporta HTTP na interface gráfica.
- d) Porque o modo GUI bloqueia requisições POST.
- e) Porque o modo Non-GUI dispensa a criação de *Thread Groups*.

**11. Qual é a relação entre os conceitos de SLI, SLO e SLA segundo o Google SRE Book?**
- a) O SLA é a métrica bruta, o SLI é o contrato jurídico e o SLO é o erro HTTP 500.
- b) O SLI é o indicador quantitativo medido; o SLO é a meta interna de engenharia sobre esse indicador; e o SLA é o contrato externo com consequências legais/financeiras — devendo o SLO interno ser mais rigoroso que o SLA externo.
- c) Todos os três representam a mesma coisa e possuem sempre o mesmo valor numérico.
- d) O SLO só se aplica a testes manuais no Selenium IDE.
- e) O SLI substitui a necessidade de monitorar `p95` e `p99`.

**12. No incidente global do Facebook/Meta de 4 de outubro de 2021 (~6 horas fora do ar), qual foi um dos fatores decisivos que dificultou a recuperação rápida pelos engenheiros?**
- a) Um terremoto destruiu todos os data centers simultaneamente.
- b) O comando que derrubou o *backbone* causou a retirada de rotas BGP e deixou as próprias ferramentas internas e de acesso remoto inacessíveis, exigindo intervenção física presencial nos roteadores dentro dos data centers.
- c) O Selenium IDE entrou em loop infinito nos servidores da Meta.
- d) Os servidores ficaram sem memória por causa de imagens PNG não comprimidas.
- e) A Meta não utilizava DNS na internet.

**13. No incidente da AWS em `us-east-1` (7 de dezembro de 2021) e no lançamento do HealthCare.gov (2013), o que ambos evidenciaram sobre engenharia de desempenho e resiliência?**
- a) Que testes de unidade garantem 100% de capacidade em produção.
- b) No HealthCare.gov, a falta de teste de carga integrado fez o site colapsar com 250 mil visitantes contra uma capacidade testada de apenas 1.100 usuários simultâneos; na AWS, uma tempestade de retentativas (*retry storm*) saturou dispositivos internos de rede e cegou o monitoramento/failover do painel de status.
- c) Que apenas sites pequenos precisam de testes de carga.
- d) Que desativar completamente os logs resolve qualquer gargalo de banco de dados.
- e) Que servidores na nuvem escalam infinitamente sem necessidade de limites de taxa ou testes.

**14. Durante um teste de interface no Selenium IDE, qual é o *timeout* padrão de comandos de espera como `waitForElementVisible`, e por que esse tipo de teste NÃO substitui um teste de carga com k6/JMeter/Locust?**
- a) O timeout padrão é de 1 segundo; não substitui porque o Selenium IDE não suporta seletores CSS.
- b) O timeout padrão é de 30 segundos (ajustável via `setTimeout`); não substitui porque abrir instâncias completas de navegador consome muita RAM/CPU por usuário, tornando inviável e caro simular milhares de acessos simultâneos e isolar gargalos de backend/banco.
- c) O timeout padrão é de 5 minutos; não substitui porque o Selenium IDE só funciona offline.
- d) O timeout padrão é zero; não substitui porque o Selenium IDE não consegue usar JavaScript.
- e) O timeout padrão é de 10 segundos; não substitui porque navegadores não executam requisições HTTP.

**15. Qual prática resume a filosofia introduzida pelo *Netflix Chaos Monkey* e formalizada nos Princípios da Engenharia do Caos?**
- a) Proibir qualquer desligamento de servidores durante o dia e testar recuperação apenas uma vez por ano em planilhas.
- b) Desligar servidores aleatoriamente sem monitoramento e sem controle de impacto.
- c) Realizar experimentos controlados e contínuos (preferencialmente em produção, com hipótese de estado estacionário e raio de explosão limitado) injetando falhas reais para provar que o sistema se recupera automaticamente.
- d) Substituir todos os backups por filas virtuais no navegador.
- e) Rodar scripts do Lighthouse para testar queda de fibra óptica.

---

### Gabarito Comentado

1. **Resposta: c) Recuperabilidade (*Recoverability*).**  
   *Comentário:* Na ISO/IEC 25010:2023, *Recoverability* é a subcaracterística da Confiabilidade que avalia a restauração de dados afetados e do estado desejado após uma falha. *Fault Tolerance* mantém a operação *durante* uma falha sem cair, enquanto *Time Behavior* e *Resource Utilization* pertencem a *Performance Efficiency*.

2. **Resposta: b) Teste de resistência (*Soak/Endurance*); revelou vazamento de memória (*memory leak*).**  
   *Comentário:* Problemas que só surgem após horas de operação contínua (como *memory leaks*, conexões de banco não liberadas ou esgotamento de disco) são o alvo específico do teste de resistência (*Soak/Endurance*).

3. **Resposta: b)**  
   *Comentário:* Conforme o ISTQB CT-PT, o teste de carga verifica o comportamento dentro de volumes normais/esperados, enquanto o teste de estresse ultrapassa os limites especificados (ou reduz recursos disponíveis) para observar degradação e encontrar o ponto de ruptura.

4. **Resposta: a)**  
   *Comentário:* Conforme explicado no Google SRE Book, a média aritmética dilui picos extremos em grandes volumes de respostas rápidas. Percentis como `p95` e `p99` revelam a experiência real dos usuários mais afetados (*tail latency*).

5. **Resposta: c) LCP $\le$ 2,5 s; INP $\le$ 200 ms; CLS $\le$ 0,1.**  
   *Comentário:* Esses são os limiares oficiais da documentação `web.dev` para a faixa "Good" (Bom), avaliados no 75º percentil (`p75`) das visitas reais.

6. **Resposta: b)**  
   *Comentário:* Segundo Jakob Nielsen (NN/g), 0,1 s gera sensação instantânea, 1,0 s preserva a continuidade do raciocínio do usuário e 10 s é o limite máximo para manter a atenção antes de ocorrer frustração e abandono elevado.

7. **Resposta: c) RTO = 10 min e RPO = 5 min.**  
   *Comentário:* **RTO** (*Recovery Time Objective*) define o tempo máximo de indisponibilidade aceitável (10 min); **RPO** (*Recovery Point Objective*) define o intervalo máximo de dados que se aceita perder em uma falha (5 min).

8. **Resposta: b)**  
   *Comentário:* Retentativas imediatas e sincronizadas geram o efeito *thundering herd* / *retry storm*, agravando o colapso do servidor. Aumentar o intervalo exponencialmente (*exponential backoff*) com variação aleatória (*jitter*) espalha a carga na recuperação.

9. **Resposta: b)**  
   *Comentário:* Os *thresholds* do k6 transformam SLOs em regras executáveis (ex.: `http_req_duration: ['p(99) < 1000']`), falhando o processo na linha de comando caso não sejam cumpridos.

10. **Resposta: b)**  
    *Comentário:* A documentação oficial do Apache JMeter alerta que *listeners* visuais consomem memória e processamento pesados durante testes em larga escala, devendo a carga real ser executada sempre em modo CLI/Non-GUI.

11. **Resposta: b)**  
    *Comentário:* SLI é a métrica medida; SLO é o objetivo interno que orienta a engenharia; SLA é o compromisso formal externo. Manter o SLO mais rígido que o SLA cria uma margem de segurança operacional.

12. **Resposta: b)**  
    *Comentário:* Segundo o post-mortem de Santosh Janardhan (`engineering.fb.com`), o desligamento do backbone causou retirada BGP e bloqueou as próprias ferramentas internas de diagnóstico e acesso remoto, exigindo envio presencial de engenheiros aos data centers.

13. **Resposta: b)**  
    *Comentário:* O HealthCare.gov falhou no lançamento por ausência de testes de carga integrados adequados (1.100 usuários testados contra 250 mil reais), enquanto a AWS em dez/2021 sofreu *retry storm* interno e acoplamento entre a rede congestionada e seu painel de status.

14. **Resposta: b)**  
    *Comentário:* O Selenium IDE possui timeout padrão de 30 s (configurável por `setTimeout`). Por instanciar navegadores reais completos, é excelente para fluxos e tempos de UI de 1 usuário, mas inviável para gerar alta concorrência de carga de servidor.

15. **Resposta: c)**  
    *Comentário:* A Engenharia do Caos baseia-se em experimentação científica controlada e contínua — definindo estado estacionário, injetando falhas realistas e limitando o raio de explosão — para garantir resiliência real em produção.

---

## 12. Referências e Fontes Consultadas

### Normas, Padrões e Qualidade de Software
* **ISTQB — Certified Tester Foundation Level (CTFL) v4.0 / v4.0.1:** https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/
* **ISTQB — Glossário Oficial de Termos de Teste de Software:** https://glossary.istqb.org/
* **ISTQB — Certified Tester Performance Testing (CT-PT) Syllabus:** https://istqb.org/certifications/performance-testing-ct-pt
* **ISO/IEC 25010:2023 — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model:** https://www.iso.org/standard/80656.html

### Experiência do Usuário, Web Performance e SRE
* **Google web.dev — Web Vitals (Visão Geral e Limiares):** https://web.dev/vitals/
* **Google web.dev — Largest Contentful Paint (LCP):** https://web.dev/articles/lcp
* **Google web.dev — Interaction to Next Paint (INP):** https://web.dev/articles/inp
* **Google web.dev — Cumulative Layout Shift (CLS):** https://web.dev/articles/cls
* **Nielsen Norman Group (NN/g) — Response Times: The 3 Important Limits (Jakob Nielsen):** https://www.nngroup.com/articles/response-times-3-important-limits/
* **Google SRE Book — Service Level Objectives (SLIs, SLOs, SLAs e Percentis):** https://sre.google/sre-book/service-level-objectives/

### Documentação Oficial de Ferramentas
* **Grafana k6 — Documentação Oficial:** https://grafana.com/docs/k6/latest/
* **Grafana k6 — Types of Load Testing:** https://grafana.com/docs/k6/latest/test-types/
* **Grafana k6 — Built-in Metrics:** https://grafana.com/docs/k6/latest/using-k6/metrics/
* **Grafana k6 — Thresholds:** https://grafana.com/docs/k6/latest/using-k6/thresholds/
* **Apache JMeter — Site Oficial:** https://jmeter.apache.org/
* **Apache JMeter — User's Manual & Component Reference:** https://jmeter.apache.org/usermanual/component_reference.html
* **Locust — Site Oficial:** https://locust.io/
* **Locust — Documentação e Configuração (`--users`, `--spawn-rate`):** https://docs.locust.io/en/stable/configuration.html
* **Microsoft Learn — Edge DevTools Network Tool:** https://learn.microsoft.com/microsoft-edge/devtools/network/
* **Microsoft Learn — Edge DevTools Network Conditions & Throttling:** https://learn.microsoft.com/microsoft-edge/devtools/network-conditions
* **Microsoft Learn — Edge DevTools CPU and Network Throttling:** https://learn.microsoft.com/microsoft-edge/devtools/settings/throttling
* **Microsoft Learn — Edge DevTools Lighthouse (Optimize website speed):** https://learn.microsoft.com/microsoft-edge/devtools/speed/get-started
* **Selenium IDE — Documentação Oficial:** https://www.selenium.dev/selenium-ide/

### Engenharia do Caos e Relatórios de Incidentes Reais
* **Principles of Chaos Engineering:** https://principlesofchaos.org/
* **Netflix TechBlog — The Netflix Simian Army:** https://netflixtechblog.com/the-netflix-simian-army-16e4be1b6804
* **Netflix TechBlog — Netflix Chaos Monkey Upgraded:** https://netflixtechblog.com/netflix-chaos-monkey-upgraded-b837cbe091b6
* **GitHub — Netflix/chaosmonkey:** https://github.com/Netflix/chaosmonkey
* **U.S. GAO — Report GAO-14-694 (Healthcare.gov: Ineffective Planning and Oversight Practices):** https://www.gao.gov/products/gao-14-694
* **Ticketmaster Business — Taylor Swift | The Eras Tour Onsale Explained:** https://business.ticketmaster.com/root/taylor-swift-the-eras-tour-onsale-explained/
* **Business Insider — Costco's Website Outage Could Cost $11 Million in Sales (2019):** https://www.businessinsider.com/costcosis-website-outage-could-cost-11-million-in-sales-2019-11
* **TechCrunch — Target.com Sees Cyber Monday Outages (2015):** https://techcrunch.com/2015/11/30/target-com-sees-cyber-monday-outages/
* **Ministério da Educação (gov.br/mec) — Portal Oficial (Sisu/ENEM):** https://www.gov.br/mec/
* **Agência Brasil (EBC) — Cobertura de serviços públicos digitais (Sisu/ENEM/gov.br):** https://agenciabrasil.ebc.com.br/
* **Portal G1 — Cobertura sobre Caixa Tem, Meu INSS e instabilidades em sistemas públicos:** https://g1.globo.com/
* **AWS — Summary of the AWS Service Event in the Northern Virginia (US-EAST-1) Region (December 7, 2021):** https://aws.amazon.com/message/12721/
* **Engineering at Meta — Update about the October 4th outage (Santosh Janardhan):** https://engineering.fb.com/2021/10/04/networking-traffic/outage/
* **Engineering at Meta — More details about the October 4 outage (Santosh Janardhan):** https://engineering.fb.com/2021/10/05/security/october-4-outage/
