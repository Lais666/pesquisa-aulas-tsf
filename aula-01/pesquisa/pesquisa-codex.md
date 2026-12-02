# Fundamentos, qualidade e impacto econômico dos testes de software

> Relatório de pesquisa — fontes consultadas na internet em 2 de dezembro de 2026. Sempre que possível, foram priorizados normas, organismos públicos, relatórios de investigação e documentos dos próprios responsáveis. As normas ISO são protegidas por direitos autorais; por isso, este texto sintetiza seus conceitos e aponta para as páginas oficiais, sem reproduzir o conteúdo integral.

## Resumo executivo

Teste de software é um conjunto de atividades estáticas e dinâmicas para descobrir defeitos, avaliar artefatos e reduzir o risco de que um produto falhe em operação. Não é apenas “executar o programa”: inclui planejamento, análise da base de teste, projeto de casos, revisão, execução, avaliação dos resultados e comunicação do risco. Na formulação clássica de Glenford Myers, testar é executar um programa com a intenção de encontrar erros; o ISTQB CTFL 4.0 amplia essa visão para avaliação da qualidade e redução de risco durante todo o ciclo de vida.

Uma pessoa comete um **erro**, que pode introduzir um **defeito** em um artefato; quando o defeito é ativado sob certas condições, pode produzir uma **falha** observável. Teste pode revelar defeitos, mas não provar sua inexistência. Por isso, qualidade exige prevenção (QA), detecção e controle do produto (QC), verificação contra especificações e validação das necessidades reais dos usuários.

Os testes funcionais perguntam **“o que o sistema faz?”**; os não funcionais perguntam **“quão bem ele faz?”**. A ISO/IEC 25010:2023 organiza a qualidade do produto em nove características: adequação funcional, eficiência de desempenho, compatibilidade, capacidade de interação, confiabilidade, segurança da informação, manutenibilidade, flexibilidade e segurança contra danos (*safety*).

Casos como Ariane 5, Therac-25, Knight Capital, Mars Climate Orbiter, Boeing 737 MAX e CrowdStrike mostram que uma falha raramente é explicada por uma única linha de código. Requisitos, interfaces, automação, redundância, testes, implantação, comunicação e governança formam um sistema sociotécnico. Os números variam de 37 segundos até a perda do Ariane 501, a US$ 460 milhões em 45 minutos na Knight Capital, 8,5 milhões de dispositivos Windows afetados pela atualização da CrowdStrike e 346 mortes nos dois acidentes do 737 MAX. O CISQ estimou em **pelo menos US$ 2,41 trilhões** o custo da má qualidade de software nos Estados Unidos em 2022.

---

## 1. Conceitos fundamentais

### 1.1 O que é teste de software?

Há duas formulações complementares:

- **Myers:** teste é a execução de um programa com a intenção de encontrar erros. A força dessa definição está na atitude investigativa: um teste bem-sucedido é aquele que revela um problema ainda desconhecido, não aquele que apenas confirma um exemplo feliz.
- **ISTQB CTFL 4.0:** teste avalia a qualidade do software e ajuda a reduzir o risco de falhas em operação. Abrange atividades estáticas e dinâmicas ao longo do ciclo de vida, produzindo informação para decisões. Teste dinâmico executa o objeto; teste estático examina produtos de trabalho sem executá-los, como em revisões e análise estática.

A série **ISO/IEC/IEEE 29119** fornece uma linguagem e uma estrutura internacionais para teste. A Parte 1 trata dos conceitos gerais; a Parte 2 descreve processos de teste nos níveis organizacional, gerencial e de teste dinâmico; a Parte 3 trata de documentação; a Parte 4, de técnicas de teste; e a Parte 5, de teste orientado por palavras-chave. A utilidade da série está em tornar o trabalho repetível, rastreável e auditável, sem obrigar todas as organizações a usar exatamente o mesmo processo.

Objetivos típicos do teste incluem:

1. avaliar produtos de trabalho, como requisitos, histórias, projeto e código;
2. provocar falhas e encontrar defeitos;
3. verificar a cobertura dos requisitos e critérios de qualidade;
4. reduzir o nível de risco considerado inaceitável;
5. fornecer informação objetiva para decisões de liberação;
6. construir confiança justificada — nunca certeza absoluta — sobre a qualidade;
7. verificar conformidade contratual, legal, regulatória ou normativa.

**Teste não é depuração.** Testar revela uma falha ou um defeito; depurar reproduz, diagnostica a causa e corrige o artefato. Depois da correção, executam-se testes de confirmação e regressão.

### 1.2 Erro × defeito × falha

| Conceito | Definição prática | Exemplo em uma loja virtual |
|---|---|---|
| **Erro** (*error/mistake*) | Ação humana incorreta ou entendimento equivocado. | A pessoa desenvolvedora interpreta que o desconto deve ser aplicado depois do frete, quando a regra dizia antes do frete. |
| **Defeito** (*defect/fault/bug*) | Imperfeição introduzida em requisito, projeto, código, dados ou configuração. | A fórmula no código usa a ordem errada das operações. |
| **Falha** (*failure*) | Comportamento externo observado que diverge do esperado. | Para certa compra, o total exibido e cobrado fica R$ 12 acima do correto. |

O encadeamento usual é:

**causa-raiz → erro humano → defeito no artefato → ativação em certas condições → falha observável → impacto**.

Essa cadeia não é automática. Um defeito pode nunca ser executado; uma falha também pode decorrer do ambiente, de dados, hardware ou interação entre componentes sem que haja um único “bug” isolado. A análise de causa-raiz procura a condição sistêmica controlável que permitiu a ocorrência ou a não detecção do problema.

### 1.3 Os sete princípios do teste (ISTQB CTFL 4.0)

1. **Testes mostram a presença, não a ausência de defeitos.** Encontrar defeitos prova que eles existem; não encontrar não prova que o produto é correto.
2. **Teste exaustivo é impossível.** Salvo em problemas triviais, não se pode testar todas as entradas, combinações, estados e caminhos. É preciso selecionar por risco, técnicas e prioridade.
3. **Teste antecipado economiza tempo e dinheiro.** Revisar requisitos e projetar testes cedo evita que defeitos se propaguem para artefatos posteriores; em abordagens ágeis, isso se combina com feedback contínuo.
4. **Defeitos se agrupam.** Uma pequena parte dos módulos costuma concentrar grande parte dos defeitos ou falhas operacionais. Histórico e análise de risco ajudam a focar o esforço, sem abandonar o restante.
5. **Os testes se desgastam.** Repetir sempre os mesmos casos tende a deixar de revelar problemas novos. Casos, dados e técnicas devem ser revisados e ampliados — o chamado paradoxo do pesticida.
6. **O teste depende do contexto.** Um marca-passo, um aplicativo de entretenimento e um sistema bancário exigem estratégias, evidências e rigor diferentes.
7. **Ausência de defeitos é uma ilusão.** Mesmo um sistema que satisfaça perfeitamente requisitos especificados fracassa se não resolver a necessidade dos usuários ou o problema de negócio.

### 1.4 Verificação × validação

| Pergunta | Verificação | Validação |
|---|---|---|
| Ideia central | “Construímos o produto corretamente?” | “Construímos o produto certo?” |
| Referência | Requisitos e especificações definidos | Necessidades reais de usuários e demais partes interessadas no ambiente operacional |
| Evidências comuns | revisão de requisitos/código, análise estática, testes contra critérios especificados | protótipos, teste de aceitação, avaliação em cenário real, pesquisa com usuários |
| Exemplo | O cálculo de juros corresponde à fórmula documentada? | A fórmula e o fluxo atendem ao objetivo do cliente e às regras legais aplicáveis? |

A oposição não deve ser tomada como absoluta: segundo o CTFL 4.0, o teste participa de **ambas**. Um caso pode verificar uma regra e, simultaneamente, contribuir para validar a utilidade do produto.

### 1.5 QA × QC

| Aspecto | Garantia da Qualidade — **QA** | Controle da Qualidade — **QC** |
|---|---|---|
| Foco | Processo e prevenção | Produto/artefato e detecção |
| Pergunta | O processo favorece a produção consistente de qualidade? | O resultado atende aos critérios de qualidade? |
| Exemplos | definição de processo, treinamento, auditoria, retrospectivas, análise de causa-raiz, melhoria contínua | revisões, inspeções, análise estática, execução de testes, registro de defeitos |
| Natureza | ampla, organizacional e preventiva | operacional, avaliativa e corretiva |

Teste é uma forma de **controle da qualidade**, embora seus resultados alimentem a **garantia da qualidade**. QA não é sinônimo de “equipe de testes”, nem qualidade é responsabilidade exclusiva de uma função: em uma abordagem de equipe inteira, produto, desenvolvimento, operações, segurança e negócio compartilham a responsabilidade.

---

## 2. Testes funcionais e não funcionais

### 2.1 Testes funcionais

Derivam do que o componente ou sistema deve fazer. Avaliam funções, regras, entradas, saídas e comportamento observável, independentemente de conhecer ou não a implementação.

Exemplos:

- autenticar um usuário com credenciais válidas e rejeitar credenciais inválidas;
- calcular corretamente imposto, frete e desconto;
- impedir transferência acima do saldo ou do limite;
- criar, consultar, alterar e cancelar um pedido;
- integrar pagamento e atualizar o estado do pedido após o retorno do provedor;
- verificar autorização: um atendente não pode executar função exclusiva de administrador.

Técnicas úteis incluem particionamento de equivalência, análise de valores-limite, tabelas de decisão, transição de estados e teste baseado em casos de uso.

### 2.2 Testes não funcionais

Avaliamos atributos de qualidade e restrições: não apenas se a função acontece, mas **como** ela se comporta sob condições relevantes.

Exemplos:

- **desempenho:** 95% das buscas respondem em até 300 ms com 2.000 usuários concorrentes;
- **carga/estresse:** o sistema sustenta o pico previsto e degrada de modo controlado além dele;
- **confiabilidade/recuperação:** após queda do banco, pedidos confirmados não são duplicados ou perdidos;
- **segurança:** tentativas de acesso indevido são bloqueadas, registradas e não expõem dados;
- **capacidade de interação e acessibilidade:** fluxo utilizável por teclado, leitor de tela e pessoas com diferentes necessidades;
- **compatibilidade:** interoperabilidade correta com a API de pagamento e coexistência com outros serviços;
- **manutenibilidade:** modularidade, analisabilidade e testabilidade do código;
- **flexibilidade:** instalação, adaptação, escalabilidade e substituição em ambientes suportados;
- **safety:** uma entrada inválida leva o equipamento a um estado seguro e alerta o operador.

“Funcional” e “não funcional” não significam “importante” e “opcional”. Uma compra que calcula corretamente mas leva 40 segundos, expõe dados ou não se recupera de uma falha continua sendo um produto inadequado. Além disso, várias características são verificadas por comportamento funcional: autenticação é função e também parte de segurança.

### 2.3 As nove características da ISO/IEC 25010:2023

A edição de 2023 possui **nove características de qualidade do produto** e 40 subcaracterísticas. Ela não deve ser confundida com a edição de 2011, que tinha oito: em 2023, “usabilidade” foi ampliada/renomeada como capacidade de interação, “portabilidade” tornou-se flexibilidade, e *safety* foi adicionada; o modelo de qualidade em uso passou à ISO/IEC 25019:2023.

| # | Característica | O que avalia | Subcaracterísticas (síntese em PT-BR) | Exemplo de teste |
|---:|---|---|---|---|
| 1 | **Adequação funcional** (*functional suitability*) | Se as funções cobrem as necessidades, produzem resultados corretos e ajudam a cumprir as tarefas. | completude, correção e pertinência funcional | conferir todas as regras de cálculo e os resultados esperados |
| 2 | **Eficiência de desempenho** (*performance efficiency*) | Desempenho em relação ao tempo, recursos e limites de capacidade. | comportamento temporal, utilização de recursos e capacidade | medir latência p95 e consumo de CPU com carga-alvo |
| 3 | **Compatibilidade** | Troca e uso de informação com outros produtos e coexistência no mesmo ambiente. | coexistência e interoperabilidade | validar contrato da API e interferência entre aplicações |
| 4 | **Capacidade de interação** (*interaction capability*) | Se usuários específicos conseguem reconhecer, aprender, operar e obter assistência, com proteção contra erro e inclusão. | reconhecibilidade da adequação, aprendibilidade, operabilidade, proteção contra erro do usuário, engajamento, inclusividade, assistência e autodescrição | teste de tarefa com usuários, teclado e leitor de tela |
| 5 | **Confiabilidade** | Manutenção do funcionamento correto sob condições e período especificados e recuperação diante de interrupções. | ausência de falhas, disponibilidade, tolerância a falhas e recuperabilidade | injetar falha de nó e conferir continuidade/recuperação |
| 6 | **Segurança da informação** (*security*) | Proteção de dados e operações contra acesso ou alteração não autorizados e capacidade de atribuir ações. | confidencialidade, integridade, não repúdio, responsabilização, autenticidade e resistência | autorização, criptografia, trilha de auditoria e teste de invasão autorizado |
| 7 | **Manutenibilidade** | Facilidade e eficácia para analisar, modificar, reutilizar e testar o produto. | modularidade, reusabilidade, analisabilidade, modificabilidade e testabilidade | avaliar acoplamento e impacto de uma mudança localizada |
| 8 | **Flexibilidade** | Capacidade de se adaptar a mudanças de contexto, escala e instalação ou substituição. | adaptabilidade, escalabilidade, instalabilidade e substituibilidade | escalar horizontalmente e migrar entre ambientes suportados |
| 9 | **Segurança contra danos — safety** | Capacidade de evitar estados que ameacem pessoas, propriedade ou ambiente. | restrição operacional, identificação de risco, estado seguro, alerta de perigo e segurança na integração | simular sensor inconsistente e confirmar parada segura/alarme |

**Security não é safety.** A primeira protege principalmente contra acesso, ação e alteração não autorizados; a segunda procura impedir danos físicos, patrimoniais ou ambientais, inclusive diante de falhas acidentais. Em sistemas críticos, elas interagem: um ataque pode criar uma condição insegura.

---

## 3. Casos reais: falha técnica, processo e impacto

### 3.1 Ariane 5 — voo 501 (1996)

No voo inaugural, em 4 de junho de 1996, o lançador começou a se desviar, fragmentou-se e foi destruído por comando de segurança. A comissão da Agência Espacial Europeia registrou a perda completa das informações de orientação e atitude **37 segundos após o início da sequência de ignição** (cerca de 30 segundos após a decolagem).

O evento começou com uma conversão de um valor de ponto flutuante de 64 bits para inteiro de 16 bits no sistema de referência inercial; o valor horizontal excedeu a faixa prevista. O software, reutilizado do Ariane 4, manteve em operação uma função que não era necessária após a decolagem do Ariane 5. O sistema de reserva executava o mesmo software e falhou pela mesma causa; dados de diagnóstico foram interpretados como dados de voo.

**Lições:** reutilização exige revalidar hipóteses no novo contexto; redundância idêntica não protege contra falha de causa comum; exceções e faixas precisam ser tratadas; requisitos e testes devem cobrir o perfil real de missão. Valores monetários populares para a perda variam conforme se inclui veículo, carga e desenvolvimento; como o relatório oficial citado não fixa um custo total, este relatório não apresenta um número financeiro como fato.

### 3.2 Therac-25 (1985–1987)

O acelerador de radioterapia Therac-25 esteve associado a **seis acidentes conhecidos** de sobredosagem entre 1985 e 1987, com mortes e ferimentos graves. A investigação clássica de Nancy Leveson e Clark Turner descreve doses muitas vezes superiores às terapêuticas, condições de corrida no software, mensagens de erro pouco informativas, investigação insuficiente dos primeiros eventos e confiança excessiva no software em lugar de intertravamentos independentes de hardware.

O número exato de mortes diretamente atribuíveis é apresentado de maneiras diferentes nas fontes porque alguns pacientes já tinham doença grave e a causalidade clínica é complexa. Portanto, é mais rigoroso registrar **seis acidentes, com lesões graves e mortes**, sem transformar uma contagem controversa em certeza.

**Lições:** software de segurança crítica precisa de análise de perigos em nível de sistema, defesa em profundidade, intertravamentos independentes, interface compreensível, registro adequado e notificação rápida. Testar componentes isolados não basta para provar a segurança do sistema sociotécnico.

### 3.3 Knight Capital (2012)

Em 1º de agosto de 2012, uma implantação incompleta ativou código antigo (“Power Peg”) em um dos oito servidores do roteador SMARS. Segundo a ordem da SEC, apenas **212 ordens** de clientes levaram o sistema a enviar milhões de ordens; ocorreram **mais de 4 milhões de execuções**, em **154 ações**, envolvendo **mais de 397 milhões de ações**, durante aproximadamente **45 minutos**. A Knight acumulou posições indesejadas de bilhões de dólares e perdeu **mais de US$ 460 milhões**. A SEC ainda impôs acordo de US$ 12 milhões por violações da regra de acesso ao mercado.

**Lições:** implantação deve ser automatizada, verificável e reversível; código morto e sinalizadores reaproveitados são riscos; alertas precisam produzir resposta operacional; limites automáticos de posição e um *kill switch* independente reduzem o raio de impacto. O defeito técnico tornou-se catástrofe por falhas de configuração, controle de mudança e gestão de risco.

### 3.4 Mars Climate Orbiter (1999)

O relatório da NASA concluiu que a causa-raiz foi o uso de unidades inglesas em vez de métricas em um arquivo de software de solo. A especificação exigia newton-segundo, mas o programa forneceu libra-força-segundo; o efeito na trajetória foi subestimado por um fator de **4,45**. Após nove meses de viagem, a trajetória na inserção estava cerca de **170 km mais baixa que o planejado**, e a espaçonave foi perdida em 23 de setembro de 1999.

O ponto decisivo não foi apenas “confundir unidades”: a especificação de interface não foi cumprida e revisões, testes, comunicação de anomalias e engenharia de sistemas não detectaram o desvio.

**Lições:** contratos de interface devem declarar e validar unidades; tipos dimensionais e conversões explícitas evitam classes de erro; testes ponta a ponta precisam usar dados reais; anomalias de navegação devem ser investigadas, e não normalizadas.

### 3.5 Boeing 737 MAX — Lion Air 610 e Ethiopian 302 (2018–2019)

Os dois acidentes mataram todas as pessoas a bordo: **189** no Lion Air 610 e **157** no Ethiopian Airlines 302, totalizando **346 vidas**. Investigações oficiais relacionaram o comportamento do MCAS a leituras errôneas de ângulo de ataque e ao comando repetido de nariz para baixo. A revisão do NTSB registra que, durante o desenvolvimento, a função do MCAS foi ampliada e aponta problemas nas premissas sobre resposta humana e nos métodos de avaliação de risco. A FAA submeteu software e treinamento modificados a uma revisão que durou **20 meses** antes de autorizar o retorno ao serviço nos EUA em novembro de 2020.

Este caso não deve ser reduzido a “um bug de software”: projeto de controle, dependência de sensor, alertas, documentação, treinamento, certificação, fatores humanos e governança interagiram.

**Lições:** funções críticas não devem depender sem salvaguardas de uma única entrada; análise de perigo deve considerar repetição e interação entre falhas; testes com humanos precisam representar carga de trabalho e surpresa; mudanças de autoridade do software exigem nova avaliação de segurança e comunicação clara.

### 3.6 CrowdStrike — atualização de 19 de julho de 2024

Às **04:09 UTC**, a CrowdStrike publicou uma atualização de configuração de conteúdo de resposta rápida para sensores Falcon em Windows. Um problema no conteúdo e uma lacuna no validador permitiram que a atualização chegasse à produção e causasse falhas do Windows (tela azul). A empresa declarou em documento à SEC que foi uma atualização de configuração, não um ataque; a Microsoft estimou **8,5 milhões de dispositivos Windows afetados**, menos de 1% da base mundial.

O número de dispositivos é uma estimativa oficial da Microsoft, não uma contagem exata de clientes ou pessoas. Estimativas econômicas externas variam e não devem ser confundidas com perdas auditadas da CrowdStrike.

**Lições:** conteúdo e configuração capazes de alterar comportamento de kernel precisam do mesmo rigor que código; validação deve cobrir incompatibilidades e valores inesperados; implantação em anéis, *canary*, limites de velocidade e capacidade de reversão reduzem o raio de explosão; recuperação precisa ser projetada mesmo quando as máquinas não inicializam normalmente.

### 3.7 Comparação dos casos

| Caso | Número verificado | Mecanismo imediato | Falha sistêmica dominante |
|---|---:|---|---|
| Ariane 5 | perda da orientação aos 37 s | conversão fora da faixa e exceção | reuso sem revalidar contexto; redundância idêntica |
| Therac-25 | 6 acidentes conhecidos | condições de corrida e controle inseguro | pouca defesa independente e resposta inadequada a incidentes |
| Knight Capital | > US$ 460 mi em ~45 min | código antigo ativado em servidor não atualizado | implantação e controles de risco insuficientes |
| Mars Climate Orbiter | fator 4,45; ~170 km abaixo | unidades incompatíveis | contrato de interface e verificações não cumpridos |
| 737 MAX | 346 mortes | MCAS reagindo a dados errôneos | projeto, fatores humanos, certificação e comunicação |
| CrowdStrike | 8,5 mi de dispositivos estimados | atualização inválida causando crash | validação e implantação sem contenção suficiente |

---

## 4. O custo dos bugs e da má qualidade

### 4.1 A regra 1–10–100

A regra **1–10–100** é uma heurística popular de gestão da qualidade: um problema custaria aproximadamente 1 unidade para ser prevenido ou corrigido na origem, 10 para ser detectado/corrigido antes da entrega e 100 depois de chegar ao cliente. Ela comunica uma ideia válida — retrabalho, integração, suporte, interrupção, compensação e dano reputacional podem ampliar o custo —, mas **não é uma lei universal nem uma razão fixa comprovada para todo projeto**.

Pressman discute que o custo de mudança tende a crescer quando um defeito progride pelo ciclo de desenvolvimento; Sommerville enfatiza verificação, validação e gestão de dependabilidade ao longo do processo. Métodos iterativos, automação, observabilidade e entrega contínua podem achatar a curva, enquanto sistemas regulados ou críticos podem torná-la muito mais íngreme. Assim, a regra deve ser usada como metáfora para prevenção e feedback rápido, não como fórmula de orçamento.

Uma aplicação responsável é comparar o **custo da qualidade**:

- **prevenção:** capacitação, revisão de arquitetura, definição de critérios, automação e engenharia de segurança;
- **avaliação:** revisão, análise, ambientes, execução e auditoria;
- **falha interna:** retrabalho e atraso antes da liberação;
- **falha externa:** suporte, indisponibilidade, indenização, recall, sanções, perda de receita, reputação e vidas.

### 4.2 CISQ 2022

O relatório *The Cost of Poor Software Quality in the US: A 2022 Report*, de Herb Krasner para o Consortium for Information & Software Quality, estimou:

- **pelo menos US$ 2,41 trilhões** de custo da má qualidade de software nos EUA em 2022;
- cerca de **US$ 1,81 trilhão** em falhas operacionais;
- aproximadamente **US$ 1,52 trilhão** de principal de dívida técnica acumulada;
- **US$ 607 bilhões** associados a encontrar e corrigir defeitos;
- **US$ 520 bilhões** ligados a sistemas legados;
- **US$ 260 bilhões** em projetos de desenvolvimento malsucedidos.

As categorias se sobrepõem; portanto, não se deve simplesmente somá-las. O próprio relatório apresenta o total como estimativa de ordem de grandeza e “pelo menos”, não como contabilidade exata de todas as empresas. O valor expressa custos econômicos amplos — incluindo vulnerabilidades, cadeia de suprimentos, falhas operacionais e dívida técnica — e não apenas o orçamento de equipes de teste.

### 4.3 Síntese econômica

Os casos mostram diferentes formas de custo:

- **direto e imediato:** a Knight perdeu mais de US$ 460 milhões;
- **recuperação distribuída:** milhões de dispositivos CrowdStrike exigiram intervenção, com impactos em aviação, saúde, bancos e varejo;
- **ativo e missão perdidos:** Ariane 501 e Mars Climate Orbiter;
- **humano e irreversível:** Therac-25 e os 346 mortos no 737 MAX;
- **estrutural:** dívida técnica, falhas operacionais e projetos malsucedidos capturados pelo CISQ.

O argumento econômico correto não é “testes eliminam todos os bugs”. É: **investimento proporcional ao risco em prevenção, verificação, validação, observabilidade, contenção e recuperação reduz a probabilidade e o impacto esperado das falhas**.

---

## 5. Recomendações práticas

1. Transformar requisitos de qualidade em critérios mensuráveis, cobrindo as nove características relevantes da ISO/IEC 25010:2023.
2. Começar o teste no requisito e no projeto; revisar interfaces, unidades, limites, estados e hipóteses antes do código.
3. Priorizar por risco: probabilidade, impacto, exposição e capacidade de recuperação.
4. Combinar teste estático, unitário, integração, sistema, aceitação e exploração; nenhuma camada substitui as demais.
5. Automatizar implantação, verificar consistência de versões e usar *canary*, anéis, limites e reversão.
6. Evitar redundância de causa comum em funções críticas; criar barreiras independentes.
7. Projetar observabilidade, alertas acionáveis, *kill switches* e recuperação desde o início.
8. Tratar software, configuração, conteúdo, modelos e dados com governança proporcional ao poder que exercem sobre o sistema.
9. Investigar sinais fracos e quase acidentes; compartilhar incidentes sem culpar indivíduos e corrigir causas sistêmicas.
10. Comunicar risco residual com clareza: cobertura e testes aprovados são evidências, não prova de ausência de defeitos.

---

## 6. Quiz — 15 questões de múltipla escolha

### 1. Qual frase melhor descreve teste de software?

A. Uma fase executada apenas depois da programação  
B. Um conjunto de atividades para avaliar qualidade, revelar defeitos e reduzir risco  
C. Um método para provar que não existem defeitos  
D. Um sinônimo de depuração

### 2. Qual sequência representa melhor a relação causal usual?

A. Falha → erro → defeito  
B. Defeito → erro → requisito  
C. Erro humano → defeito → ativação → falha  
D. Teste → falha → erro humano

### 3. “Testes mostram a presença, não a ausência de defeitos” significa que:

A. testar não tem valor  
B. um teste aprovado prova correção completa  
C. testes podem revelar problemas, mas não provar que nenhum existe  
D. apenas testes exaustivos são úteis

### 4. Por que o teste exaustivo costuma ser impossível?

A. Porque não existem ferramentas  
B. Porque combinações de entradas, estados e caminhos crescem enormemente  
C. Porque todo software é igual  
D. Porque requisitos não podem ser testados

### 5. Qual alternativa exemplifica validação?

A. Conferir se o código implementa literalmente a fórmula especificada  
B. Verificar a sintaxe do código  
C. Avaliar com usuários se o produto resolve a necessidade no ambiente real  
D. Comparar duas versões do arquivo-fonte

### 6. Qual é a distinção mais adequada entre QA e QC?

A. QA é só automação; QC é só teste manual  
B. QA foca prevenção e processo; QC avalia produto e detecta problemas  
C. QA e QC são exatamente sinônimos  
D. QC ocorre apenas após a produção

### 7. Qual é um teste não funcional?

A. Conferir o cálculo do desconto  
B. Confirmar a criação de um pedido  
C. Medir latência p95 sob 2.000 usuários simultâneos  
D. Verificar se “cancelar” muda o status do pedido

### 8. Qual característica foi adicionada como característica de topo na ISO/IEC 25010:2023?

A. Funcionalidade  
B. Safety (segurança contra danos)  
C. Compatibilidade  
D. Manutenibilidade

### 9. Qual alternativa diferencia *security* de *safety*?

A. Security trata apenas de desempenho  
B. Safety trata apenas de senhas  
C. Security protege informação/ações contra acesso indevido; safety busca evitar danos a pessoas, bens ou ambiente  
D. Não há diferença

### 10. O que o caso Ariane 5 ensina principalmente sobre reuso?

A. Software reutilizado dispensa testes  
B. Hipóteses válidas no sistema antigo precisam ser revalidadas no novo contexto  
C. Redundância idêntica elimina qualquer risco  
D. Conversões numéricas nunca falham

### 11. Quais números correspondem ao incidente da Knight Capital segundo a SEC?

A. US$ 46 milhões em 4,5 horas  
B. Mais de US$ 460 milhões em aproximadamente 45 minutos  
C. US$ 2,41 trilhões em um ano  
D. 8,5 milhões de ordens em 37 segundos

### 12. Qual foi a causa-raiz registrada para o Mars Climate Orbiter?

A. Um ataque cibernético  
B. Falha de bateria  
C. Uso de dados em libra-força-segundo onde se exigia newton-segundo  
D. Ausência de combustível

### 13. Quantas vidas foram perdidas nos dois acidentes do Boeing 737 MAX citados?

A. 157  
B. 189  
C. 291  
D. 346

### 14. Qual foi a estimativa da Microsoft para o incidente CrowdStrike de 2024?

A. 8,5 milhões de dispositivos Windows afetados  
B. 85 milhões de servidores Linux  
C. 2,41 trilhões de dispositivos  
D. 397 milhões de computadores

### 15. Como a regra 1–10–100 deve ser interpretada?

A. Como lei matemática universal  
B. Como garantia de que todo defeito custa exatamente 100 vezes mais em produção  
C. Como heurística que ilustra a escalada possível do custo de problemas detectados tarde  
D. Como substituta da análise de risco

### Gabarito

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resposta | B | C | C | B | C | B | C | B | C | B | B | C | D | A | C |

---

## 7. Fontes e URLs consultadas

### Normas, fundamentos e livros

1. ISTQB. **Certified Tester Foundation Level Syllabus v4.0.1** (2024). <https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf>
2. ISTQB. **Página oficial CTFL v4.0**. <https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/>
3. ISO. **ISO/IEC 25010:2023 — Product quality model**. <https://www.iso.org/standard/78176.html>
4. ISO/IEC JTC 1/SC 7. **ISO/IEC/IEEE 29119 series**. <https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html>
5. ISO. **ISO/IEC/IEEE 29119-1:2022 — General concepts**. <https://www.iso.org/standard/81291.html>
6. ISO Online Browsing Platform. **ISO/IEC/IEEE 29119-1:2022**. <https://www.iso.org/obp/ui/#iso:std:iso-iec-ieee:29119:-1:ed-2:v1:en>
7. MYERS, Glenford J.; SANDLER, Corey; BADGETT, Tom. **The Art of Software Testing**, 2ª ed., prévia do capítulo “The Psychology of Testing”. Wiley/O’Reilly. <https://www.oreilly.com/library/view/the-art-of/9780471469124/9780471469124_the_psychology_of_testing.html>
8. PRESSMAN, Roger S.; MAXIM, Bruce R. **Software Engineering: A Practitioner's Approach**. Página da McGraw Hill. <https://www.mheducation.com/highered/product/software-engineering-a-practitioners-approach-pressman.html>
9. SOMMERVILLE, Ian. **Software Engineering**. Página do autor. <https://iansommerville.com/software-engineering-book/>

### Custo da qualidade

10. CISQ/KRASNER, Herb. **The Cost of Poor Software Quality in the US: A 2022 Report** (PDF). <https://media.it-cisq.org/wp-content/uploads/2022/11/04192444/CPSQ-Report-Nov-22-2.pdf>
11. CISQ. **Página do relatório de 2022**. <https://www.it-cisq.org/the-cost-of-poor-quality-software-in-the-us-a-2022-report/>
12. CISQ. **Comunicado: custo de US$ 2,41 trilhões e dívida técnica de US$ 1,52 trilhão**. <https://www.it-cisq.org/press-releases/12-06-22/>

### Relatórios oficiais e incidentes

13. ESA. **Ariane 501 — Presentation of Inquiry Board Report**. <https://www.esa.int/Newsroom/Press_Releases/Ariane_501_-_Presentation_of_Inquiry_Board_report>
14. LIONS, Jacques-Louis et al. **Ariane 5 Flight 501 Failure — Report by the Inquiry Board** (1996). <https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf>
15. LEVESON, Nancy G.; TURNER, Clark S. **An Investigation of the Therac-25 Accidents**. *IEEE Computer*, 1993; cópia da autora. <https://sunnyday.mit.edu/papers/therac.pdf>
16. University of Virginia, Online Ethics. **Therac-25 case: investigation abstract and teaching materials**. <https://onlineethics.virginia.edu/cases/therac-25/investigation-therac-25-accidents-abstract>
17. U.S. SEC. **In the Matter of Knight Capital Americas LLC**, Release No. 70694 (2013). <https://www.sec.gov/litigation/admin/2013/34-70694.pdf>
18. U.S. SEC. **SEC Charges Knight Capital With Violations of Market Access Rule**. <https://www.sec.gov/newsroom/press-releases/2013-222>
19. NASA. **Mars Climate Orbiter Mishap Investigation Board — Phase I Report** (1999). <https://discovery.larc.nasa.gov/PDF_FILES/MCO_report_2.pdf>
20. NASA Lessons Learned. **Mars Climate Orbiter Mishap Investigation Board**. <https://llis.nasa.gov/lesson/641>
21. NASA/JPL. **Mars Climate Orbiter Team Finds Likely Cause of Loss**. <https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/>
22. NTSB. **Investigation of Lion Air Flight 610 and Ethiopian Airlines Flight 302**. <https://www.ntsb.gov/investigations/Pages/DCA19RA017-DCA19RA101.aspx>
23. NTSB. **Response to Final Aircraft Accident Investigation Report — Ethiopian Airlines Flight 302** (2023). <https://www.ntsb.gov/investigations/Documents/Response%20to%20EAIB%20final%20report.pdf>
24. FAA. **Updates on Boeing 737 MAX** (inclui retorno ao serviço e 346 vidas perdidas). <https://www.faa.gov/newsroom/faa-updates-boeing-737-max-0>
25. FAA. **Preliminary Summary of the FAA’s Review of the Boeing 737 MAX**. <https://www.faa.gov/newsroom/preliminary-summary-faas-review-boeing-737-max>
26. CrowdStrike. **Preliminary Post Incident Review — Content Configuration Update Impacting the Falcon Sensor and Windows** (2024). <https://www.crowdstrike.com/wp-content/uploads/2024/07/CrowdStrike-PIR-Executive-Summary.pdf>
27. CrowdStrike. **Root Cause Analysis — Channel File 291** (2024). <https://www.crowdstrike.com/wp-content/uploads/2024/08/Executive-Summary_Root-Cause-Analysis_Channel-File-291.pdf>
28. CrowdStrike. **Form 8-K de 22 de julho de 2024**. <https://ir.crowdstrike.com/static-files/c307150c-027d-48af-ad1a-30a9cb8c59cb>
29. Microsoft. **Helping our customers through the CrowdStrike outage** (estimativa de 8,5 milhões). <https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/>
30. U.S. Congressional Research Service. **The July 19, 2024, Global IT Outages**. <https://www.congress.gov/crs-product/IN12392>

### Nota metodológica sobre as referências

- Os dados numéricos da seção de incidentes foram mantidos apenas quando sustentados por relatório de investigação, regulador, agência pública, documento corporativo oficial ou estimativa explicitamente atribuída.
- Livros de Pressman e Sommerville foram usados como referências conceituais gerais; afirmações normativas e números foram apoiados por documentos abertos e rastreáveis.
- Traduções dos termos ISO são explicativas. Em trabalhos de conformidade, deve-se consultar a edição licenciada oficial e adotar a terminologia estabelecida pela organização responsável.
- Acesso e disponibilidade de URLs podem mudar; os títulos e as organizações foram incluídos para facilitar a recuperação futura.
