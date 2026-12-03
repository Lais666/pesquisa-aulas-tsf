# Execução de Testes: Configuração do Ambiente de Teste, Equipe de Testes e Casos de Teste

> **Público-alvo:** Alunos do Curso Técnico em Desenvolvimento de Sistemas (SENAI)  
> **Base Normativa e Bibliográfica:** ISTQB CTFL v4.0 / v4.0.1 (Caps. 1, 4 e 5), BSTQB (Guias e Glossário em Português), ISO/IEC/IEEE 29119-3 e 29119-4, IEEE Std 829-2008, Glenford J. Myers, Lee Copeland, The Twelve-Factor App, Martin Fowler, Google Testing Blog, Microsoft Learn, LGPD (Lei nº 13.709/2018) e Documentação Oficial do Selenium IDE.

---

## Sumário

1. [Fundamentos da Execução, Modelagem e Normas de Teste](#1-fundamentos-da-execução-modelagem-e-normas-de-teste)
2. [Ambiente de Teste: Conceito, Configuração, Dados e Armadilhas](#2-ambiente-de-teste-conceito-configuração-dados-e-armadilhas)
3. [Equipe de Testes: Papéis, Responsabilidades e Independência](#3-equipe-de-testes-papéis-responsabilidades-e-independência)
4. [Anatomia de um Bom Caso de Teste (Com Exemplos Bons e Ruins)](#4-anatomia-de-um-bom-caso-de-teste-com-exemplos-bons-e-ruins)
5. [Técnicas Caixa-Preta e Baseadas na Experiência Aplicadas ao Sistema Escolar](#5-técnicas-caixa-preta-e-baseadas-na-experiência-aplicadas-ao-sistema-escolar)
6. [Da Especificação à Automação Visual: Etapas no Selenium IDE](#6-da-especificação-à-automação-visual-etapas-no-selenium-ide)
7. [Matriz de Rastreabilidade (Requisito × Caso de Teste)](#7-matriz-de-rastreabilidade-requisito--caso-de-teste)
8. [Roteiro de Prática Guiada de 90 Minutos (SENAI)](#8-roteiro-de-prática-guiada-de-90-minutos-senai)
9. [Quiz Avaliativo: 15 Questões de Múltipla Escolha com Gabarito Comentado](#9-quiz-avaliativo-15-questões-de-múltipla-escolha-com-gabarito-comentado)
10. [Referências e Fontes Consultadas](#10-referências-e-fontes-consultadas)

---

## 1. Fundamentos da Execução, Modelagem e Normas de Teste

Na formação técnica em Desenvolvimento de Sistemas, testar não significa apenas "clicar na tela para ver se funciona". Conforme destaca a matriz curricular do SENAI, o desenvolvimento de software exige domínio técnico sobre planejamento, modelagem, execução e evidência de testes para garantir **qualidade, confiabilidade, usabilidade, integridade e segurança da informação**.

### 1.1 A Psicologia do Teste e os Limites do Teste Exaustivo (Myers e Copeland)

Dois autores clássicos sustentam toda a teoria moderna de modelagem de testes:

* **Glenford J. Myers** (*The Art of Software Testing*, Wiley): no capítulo *"The Psychology and Economics of Software Testing"*, Myers rompe com a visão ingênua de que testar serve para provar que o software funciona. Para o autor, o teste é um processo mentalmente oposto ao da programação (que é construtiva):

  > *"Testing is the process of executing a program with the intent of finding errors."*  
  > — Glenford J. Myers, *The Art of Software Testing*

  Disso decorrem duas consequências práticas diretas para qualquer equipe de software:
  1. **Um caso de teste bem-sucedido é aquele que encontra um defeito ainda desconhecido**, não aquele em que tudo passa sem falhas.
  2. **O teste exaustivo é impossível:** mesmo em programas pequenos, combinar todas as entradas possíveis, formatos inválidos e sequências de estado geraria bilhões ou infinitos cenários — tornando o custo e o prazo inviáveis.

* **Lee Copeland** (*A Practitioner's Guide to Software Test Design*, Artech House): partindo da impossibilidade do teste exaustivo descrita por Myers, Copeland sistematiza como selecionar, de forma científica e econômica, um **subconjunto pequeno e altamente eficaz de casos de teste** com maior probabilidade de revelar falhas. É exatamente esse o papel das técnicas caixa-preta (Partição de Equivalência, Valor-Limite, Tabela de Decisão, Transição de Estado) e baseadas na experiência.

### 1.2 Da Base de Teste ao Procedimento de Teste (ISTQB CTFL 4.0 / 4.0.1)

O syllabus **ISTQB Certified Tester Foundation Level (CTFL)** — atualizado para a versão **4.0** (abril de 2023) e mantido na errata **v4.0.1** (setembro de 2024, com ajustes de redação, alinhamento ao Glossário ISTQB, inclusão de palavras-chave como *Test process*, *Traceability* e *Test strategy*, além da atualização para a norma ISO/IEC 25010) — organiza o processo de teste em artefatos encadeados. Segundo os documentos oficiais do ISTQB e as traduções do **BSTQB (Brazilian Software Testing Qualifications Board)**:

| Etapa do Processo de Teste | Artefato Principal Gerado | Definição (ISTQB / BSTQB) | Exemplo no Sistema Escolar |
| :--- | :--- | :--- | :--- |
| **Análise de Teste** | **Condições de Teste** | Item ou evento da base de teste (requisito, história de usuário) que pode ser verificado por um ou mais casos de teste. | *"Calcular a situação final do aluno quando a média estiver entre 4,0 e 5,9."* |
| **Modelagem de Teste** | **Casos de Teste** | Conjunto de pré-condições, entradas, ações, resultados esperados e pós-condições desenvolvido para cobrir uma condição de teste. | `CT-VL-04`: Inserir média `4,0` e verificar exibição de `"Recuperação"`. |
| **Implementação de Teste** | **Procedimentos de Teste** e **Suítes** | Sequência ordenada de casos de teste (scripts manuais ou automatizados) organizada em um cronograma de execução, respeitando dependências. | `PROC-01`: 1) Autenticar professor $\rightarrow$ 2) Abrir turma $\rightarrow$ 3) Lançar notas $\rightarrow$ 4) Conferir boletim. |
| **Execução de Teste** | **Logs e Relatórios de Defeitos** | Comparação do resultado real obtido com o resultado esperado, registrando evidências (*Pass/Fail/Blocked*) e reportando desvios. | Registro do defeito `BUG-12` se média `4,0` exibir `"Reprovado"`. |

### 1.3 Evolução das Normas: Da IEEE 829 à ISO/IEC/IEEE 29119 (-3 e -4)

Durante décadas, a indústria adotou a norma **IEEE Std 829** (*Standard for Software and System Test Documentation*, revisada até a edição **829-2008**) como referência para especificar planos e casos de teste. Entretanto, a IEEE 829 focava apenas *quais documentos escrever*, sem padronizar processos organizacionais ou técnicas formais de criação de casos de teste.

Por isso, a **IEEE 829 foi oficialmente substituída (superseded)** pela família internacional **ISO/IEC/IEEE 29119** (*Software and systems engineering — Software testing*). As duas partes diretamente ligadas à nossa aula são:

* **ISO/IEC/IEEE 29119-3:2021 (*Test Documentation*):** Moderniza os modelos da antiga IEEE 829, definindo requisitos de documentação para ciclos tradicionais e ágeis, incluindo a **Especificação de Caso de Teste** (identificador, objetivo, pré-condições, entradas, ações, resultados esperados e pós-condições), a especificação de procedimentos de teste e o relatório de prontidão do ambiente e dos dados de teste.
* **ISO/IEC/IEEE 29119-4:2021 (*Test Techniques*):** Preenche a lacuna histórica da IEEE 829 ao padronizar formalmente as técnicas de modelagem de testes e seus critérios de cobertura, classificadas em:
  1. **Baseadas em Especificação (Caixa-Preta):** Partição de Equivalência, Análise de Valor-Limite, Tabela de Decisão, Transição de Estado, Teste de Caso de Uso/Cenário.
  2. **Baseadas em Estrutura (Caixa-Branca):** Cobertura de Instrução (*Statement*), Ramo/Decisão (*Branch*), Condição.
  3. **Baseadas na Experiência:** Suposição de Erro, Teste Exploratório, Teste Baseado em Checklist.

> [!NOTE]
> Observe o alinhamento exato entre a **ISO/IEC/IEEE 29119-4** e o **Capítulo 4 do ISTQB CTFL 4.0.1**: ambos utilizam a mesma taxonomia de técnicas e definem métricas objetivas de cobertura para evitar testes improvisados.

---

## 2. Ambiente de Teste: Conceito, Configuração, Dados e Armadilhas

### 2.1 O que é um Ambiente de Teste?

Um **ambiente de teste** (*Test Environment*) é o conjunto controlado de **hardware, software, rede, configurações, serviços externos (ou simuladores/mocks), massa de dados e ferramentas de teste** onde um item de teste (*System Under Test — SUT*) é implantado e executado para verificação.

No Capítulo 5 do **ISTQB CTFL 4.0.1** (seção 5.4 — *Gerenciamento de Configuração*), o ambiente de teste e todos os artefatos que o acompanham (*testware*: scripts, planos, massas de dados, casos de teste) devem estar sob **controle de versão e baseline**. Sem gerenciamento de configuração, a equipe corre o risco de executar scripts desatualizados contra uma versão errada do código ou não conseguir reproduzir um defeito reportado.

### 2.2 Esteira de Ambientes: Dev, Teste/QA, Homologação e Produção

Em projetos profissionais — como descrevem os guias do **Microsoft Azure Well-Architected Framework / Cloud Adoption Framework** e os artigos de **Martin Fowler** sobre *Deployment Pipelines* — o código não salta do computador do programador para o usuário final. Ele percorre ambientes isolados e progressivos:

| Característica | Desenvolvimento (Dev) | Teste / QA | Homologação (Staging / UAT) | Produção (Prod) |
| :--- | :--- | :--- | :--- | :--- |
| **Finalidade** | Codificação, depuração e testes unitários/de componente rápidos. | Execução sistemática de testes funcionais, integração, API e regressão automatizada. | "Ensaio geral": validação E2E, performance e **aceitação pelo PO/cliente (UAT)** antes da publicação. | Atender usuários finais reais em operação contínua. |
| **Quem acessa** | Desenvolvedores. | Analistas de QA / Testadores / CI-CD. | QA, Product Owner, clientes-chave (UAT). | Usuários finais (acesso administrativo restrito). |
| **Estabilidade** | Baixa (alta volatilidade; *builds* frequentes). | Média/Controlada (atualizada por *release* ou PR). | Alta (espelho fiel da Produção). | Máxima (SLA, monitoramento e controle rígido). |
| **Dados** | Mocks locais e dados sintéticos mínimos. | Massa de teste controlada, isolada e versionada. | Dados sintéticos em volume realista ou anonimizados (nunca dados pessoais reais sem proteção). | Dados reais de clientes/alunos. |
| **Paridade com Prod** | Baixa (ex.: banco em memória ou SQLite local). | Média a Alta (mesmo SGBD, variáveis de ambiente próprias). | **Máxima** (mesma topologia, versão de runtime, SGBD e regras de segurança). | Referência oficial. |

### 2.3 O que Precisa Estar Pronto Antes da Execução?

Antes de iniciar a execução dos casos de teste (o que a ISO/IEC/IEEE 29119-3 formaliza por meio dos relatórios de prontidão de ambiente e de dados), cinco pilares devem estar verificados:

1. **Versão (*Build* / Tag) Rastreável:** Saber exatamente qual *commit* ou versão (ex.: `v1.4.2-rc1`) está implantada no ambiente de QA.
2. **Paridade de Dependências (*Runtime* e *Backing Services*):** Conforme o manifesto **The Twelve-Factor App** (Fatores III, IV e X), configurações (URLs de banco, chaves de API, portas) devem ser injetadas por **variáveis de ambiente**, jamais fixadas no código (*hardcoded*), e os serviços de apoio (ex.: PostgreSQL, Redis) devem ter o mesmo tipo e versão entre ambientes para eliminar o *tools gap*.
3. **Isolamento de Rede e Banco de Dados:** O ambiente de teste não pode compartilhar banco de dados com Dev nem disparar e-mails/cobranças reais para usuários da Produção.
4. **Massa de Dados Inicial (*Seed*) e Estratégia de Limpeza:** Dados conhecidos previamente cadastrados (usuários com diferentes perfis, alunos com notas variadas) e scripts para resetar o estado entre baterias de teste.
5. **Ferramentas e Acessos:** Navegadores nas versões-alvo, extensões (ex.: Selenium IDE), credenciais de teste para cada perfil (aluno, professor, coordenador) e acesso à ferramenta de registro de defeitos.

### 2.4 Dados de Teste, Isolamento e LGPD (Lei nº 13.709/2018)

Um erro grave — e infelizmente comum — em empresas iniciantes é copiar o banco de produção (com nomes, CPFs, e-mails e notas reais de alunos) para o servidor de testes ou para o notebook dos desenvolvedores. No Brasil, essa prática fere diretamente a **LGPD (Lei nº 13.709/2018)** pelos princípios da finalidade e da necessidade (Art. 6º), expondo dados pessoais a ambientes com menor rigor de segurança.

Ao preparar dados de teste, é indispensável distinguir os conceitos legais da LGPD:

* **Dado Pessoal Real:** Informação vinculada a pessoa natural identificada ou identificável. **Proibido** em ambientes de desenvolvimento e teste sem base legal e salvaguardas rigorosas.
* **Pseudonimização (Art. 13, § 4º da LGPD):** O dado perde a associação direta a um indivíduo, *porém* uma chave ou informação adicional mantida separadamente permite reidentificá-lo. **Atenção:** perante a LGPD, o dado pseudonimizado **continua sendo dado pessoal**.
* **Anonimização (Art. 5º, III e XI, e Art. 12 da LGPD):** Processo irreversível por meios técnicos razoáveis e disponíveis na ocasião do tratamento. Quando verdadeiramente anonimizado (e não reversível com esforços razoáveis), deixa de ser considerado dado pessoal pela LGPD.
* **Dados Sintéticos (*Synthetic Data*) — Prática Recomendada:** Dados gerados artificialmente por scripts ou bibliotecas (como *Faker*), que respeitam formatos e regras de negócio (ex.: CPFs matematicamente válidos, matrículas fictícias, notas variadas), mas **não pertencem a nenhuma pessoa real**.

Além da conformidade legal, os dados devem ser **isolados e atômicos**: cada caso de teste (especialmente automatizado) deve criar ou restaurar seus próprios registros (*setup* / *teardown*), evitando que a execução de um teste suje o estado esperado pelo teste seguinte.

### 2.5 Problemas Clássicos de Ambiente (e Como Evitá-los)

1. **"Na minha máquina funciona" (*Works on my machine*):**
   * *Causas:* Diferenças de sistema operacional (Windows vs. Linux), versão do Node/Python/Java, fuso horário (*timezone*), variáveis de ambiente ausentes, extensões locais ou banco local diferente (ex.: SQLite no notebook do aluno vs. PostgreSQL no servidor).
   * *Solução:* **Containerização (Docker / Docker Compose)** e **Infraestrutura como Código (IaC)** garantindo que a aplicação e suas dependências rodem na mesma imagem em Dev, QA e Homologação, além da paridade preconizada pelo *Twelve-Factor App*.
2. **Desvio de Configuração (*Configuration Drift*):**
   * *Causa:* Alguém acessa o servidor de homologação manualmente via SSH para corrigir um parâmetro ou criar uma tabela e não registra no repositório.
   * *Solução:* Tratar ambientes como "gado, não animais de estimação" (*cattle, not pets*): qualquer alteração deve vir de código versionado e automação de deploy, podendo destruir e recriar o ambiente do zero em minutos.
3. **Testes Intermitentes (*Flaky Tests*):**
   * *Causa:* Conforme documentado pelo **Google Testing Blog** (*"Flaky Tests at Google"*, *"Where do our flaky tests come from?"* e *"Hermetic Servers"*), testes falham de forma não determinística quando dependem de rede externa instável, condições de corrida assíncronas, timeouts curtos, estado residual no banco ou recursos compartilhados.
   * *Solução:* Construir ambientes **herméticos** (autossuficientes, sem dependências externas imprevisíveis) e usar esperas explícitas (*explicit waits*) em vez de tempos fixos arbitrários.
4. **Gargalo de Ambiente Compartilhado:**
   * *Causa:* Vários desenvolvedores sobem alterações simultaneamente no único servidor de homologação, quebrando o teste que o QA estava executando.
   * *Solução:* **Deployment Pipelines** (Martin Fowler), **ambientes efêmeros por Pull Request** ou estratégia **Blue-Green Deployment**, na qual dois ambientes espelho alternam entre ativo e validação final antes de receber tráfego real.

### 2.6 Checklist Prático de Prontidão do Ambiente de Teste

Use este checklist antes de iniciar qualquer bateria de testes em aula ou no trabalho:

- [ ] **Código e Versão:** A *branch* ou *release* correta foi implantada e a versão/build está visível (ex.: rodapé ou endpoint `/health`).
- [ ] **Serviços Ativos:** Aplicação web, API e banco de dados estão no ar e respondendo sem erros de conexão.
- [ ] **Configuração Isolada:** Variáveis de ambiente apontam exclusivamente para URLs e bancos de QA/Homologação (nunca Produção).
- [ ] **Relógio / Timezone:** Servidor e cliente estão sincronizados (crítico para regras de tempo como bloqueio de 30 segundos!).
- [ ] **Massa de Dados Limpa e Sintética:** Banco populado via *seed* com registros fictícios (sem dados reais de titulares), incluindo usuários válidos, bloqueáveis e turmas de teste.
- [ ] **Credenciais e Perfis:** Usuários de teste (Aluno, Professor, Admin) validados e com senhas conhecidas documentadas.
- [ ] **Ferramentas Prontas:** Navegador atualizado, cache/cookies limpos, Selenium IDE instalado e *Base URL* apontando para o ambiente de teste.
- [ ] **Canal de Evidências:** Planilha/ferramenta de gestão de casos e rastreador de bugs (*issues*) acessíveis para registrar resultados e prints.

---

## 3. Equipe de Testes: Papéis, Responsabilidades e Independência

### 3.1 Papéis e Responsabilidades na Equipe de Teste

No **Capítulo 5 do ISTQB CTFL 4.0.1**, o syllabus sintetiza as responsabilidades sob dois grandes papéis fundamentais — **Gerenciamento de Teste (*Test Management*)** e **Testador (*Tester*)** — destacando que, na prática organizacional e em equipes ágeis (*Whole-Team Approach*), esses papéis se distribuem entre diferentes funções colaborativas:

| Papel na Equipe | Foco Principal | Responsabilidades-Chave na Execução e Qualidade |
| :--- | :--- | :--- |
| **Líder / Gerente de Teste (*Test Manager / Test Lead*)** | Estratégia, governança, risco e controle. | Elaborar o Plano de Teste; conduzir análise de riscos; estimar esforço e cronograma; monitorar métricas (cobertura, taxa de defeitos); gerenciar impedimentos de ambiente; aprovar critérios de entrada/saída e relatório de conclusão. |
| **Analista de Teste / Testador (*Tester / QA*)** | Engenharia de casos de teste e validação funcional. | Analisar requisitos (identificar ambiguidades antes do código); derivar condições e casos de teste (técnicas caixa-preta e exploratórias); preparar massa de dados; executar testes; investigar falhas e reportar defeitos reproduzíveis; executar retestes e regressão. |
| **Engenheiro de Automação (*Test Automation Engineer*)** | Automação, arquitetura de testes e CI/CD. | Transformar casos de teste estáveis em scripts automatizados (ex.: Selenium WebDriver/IDE, Playwright, Cypress); manter *Page Objects* e seletores; integrar suítes ao pipeline de CI/CD; reduzir *flaky tests*. |
| **Desenvolvedor (*Developer*)** | Qualidade estrutural (caixa-branca) e correção. | Escrever testes unitários e de integração; revisar testabilidade do código (ex.: adicionar atributos `id` / `data-testid`); configurar ambientes com Docker/variáveis; analisar e corrigir defeitos reportados pelo QA; apoiar depuração. |
| **Product Owner (PO) / Cliente** | Valor de negócio e validação de aceitação (UAT). | Definir critérios de aceitação claros e testáveis; priorizar requisitos e defeitos conforme impacto ao negócio; validar o sistema em Homologação (**Teste de Aceitação do Usuário — UAT**) para liberar a ida à Produção. |

> [!TIP]
> **Abordagem de Equipe Completa (*Whole-Team Approach*, CTFL 4.0.1):** Em times ágeis, a qualidade não é "responsabilidade exclusiva do QA". Desenvolvedores, testadores e PO compartilham o mesmo espaço e objetivo: o QA ajuda o PO a refinar critérios de aceitação antes da implementação (*shift-left*), e o dev colabora na testabilidade e na automação.

### 3.2 Níveis de Independência do Teste

Retomando o princípio psicológico de **Glenford Myers**, autores de código tendem a ter **viés de confirmação** (*author bias*): eles testam inconscientemente aquilo que sabem que programaram para funcionar, evitando caminhos inesperados. Por isso, o **ISTQB CTFL 4.0.1 (Seção 1.5.3)** classifica a **independência do teste** em uma escala crescente:

1. **Nível 0 — Sem testadores independentes:** O próprio desenvolvedor testa apenas o código que escreveu. *(Menor independência; útil para testes unitários, insuficiente para validação final).*
2. **Nível 1 — Desenvolvedores ou testadores independentes dentro da mesma equipe:** Um colega de squad testa a funcionalidade implementada por outro dev, ou há um QA dedicado no time. *(Equilíbrio ágil comum).*
3. **Nível 2 — Equipe ou grupo de teste independente dentro da organização:** Um departamento de QA separado reporta-se à gerência de qualidade ou projeto. *(Alta objetividade sobre requisitos).*
4. **Nível 3 — Testadores independentes da área de negócio (ou especialistas externos ao time técnico):** Usuários-chave, PO ou especialistas de domínio validando regras reais (UAT).
5. **Nível 4 — Testadores externos à organização:** Empresas terceirizadas de QA, laboratórios de certificação ou auditorias independentes (ex.: segurança, acessibilidade, compliance). *(Maior independência).*

#### Benefícios vs. Riscos da Independência

* **Benefícios:** Testadores independentes identificam premissas ocultas e falhas de especificação que o autor não enxerga; desafiam interpretações ambíguas de requisitos; trazem olhar imparcial sobre a prontidão para entrega.
* **Riscos (se mal gerenciada):** Isolamento e falta de comunicação com os desenvolvedores; perda do senso de propriedade da qualidade pelos devs (*"jogar o código por cima do muro para o QA achar os bugs"*); percepção do time de testes como "gargalo" ou culpado por atrasos no projeto.

---

## 4. Anatomia de um Bom Caso de Teste (Com Exemplos Bons e Ruins)

Segundo o **ISTQB CTFL 4.0.1**, a **IEEE Std 829-2008** (*Test Case Specification*) e a **ISO/IEC/IEEE 29119-3**, um bom caso de teste deve ser **atômico, rastreável, determinístico e reprodutível**: dois testadores diferentes, executando o mesmo caso de teste no mesmo ambiente, devem obter exatamente o mesmo resultado (*Pass* ou *Fail*).

### 4.1 Os 9 Atributos Essenciais de um Caso de Teste

| # | Atributo | O que define | Exemplo no Sistema Escolar |
| :-: | :--- | :--- | :--- |
| 1 | **ID** | Identificador único e imutável que facilita rastreabilidade e automação. | `CT-ESC-001` |
| 2 | **Título / Objetivo** | Resumo claro e conciso do comportamento que está sendo verificado. | *Validar aprovação no limite inferior (média exatamente igual a 6,0)* |
| 3 | **Requisito (Rastreabilidade)** | Código da especificação, regra de negócio ou história de usuário vinculada. | `RF-03` (Regra de Aprovação: média $\ge 6,0$) |
| 4 | **Pré-condições** | Estado obrigatório do sistema, usuário e ambiente **antes** de executar o passo 1. | *Sistema no ar em QA; professor autenticado; aluno `2026001` matriculado na disciplina de Lógica sem notas lançadas.* |
| 5 | **Dados de Teste** | Valores exatos de entrada (e nunca "digite uma nota qualquer"). | `N1 = 6,0`; `N2 = 6,0` (Média resultante = `6,0`). |
| 6 | **Passos (Ações)** | Sequência numerada, objetiva e sem ambiguidades do que o ator executa na interface/API. | *1. Acessar `/notas/lancar`; 2. Selecionar aluno `2026001`; 3. Preencher N1=`6,0` e N2=`6,0`; 4. Clicar em "Salvar e Calcular".* |
| 7 | **Resultado Esperado** | Comportamento observável e verificável (mensagem exata, cálculo, mudança de tela/banco). | *Sistema calcula média `6,0`, exibe o badge de situação `"Aprovado"` e grava o registro com status `APROVADO`.* |
| 8 | **Pós-condição** | Estado em que o sistema/ambiente permanece **após** o término do caso (útil para encadear ou limpar testes). | *Boletim do aluno `2026001` salvo com média `6,0` e situação `Aprovado`; sessão do professor permanece ativa.* |
| 9 | **Prioridade** | Criticidade baseada em risco de negócio/uso (`Alta`, `Média`, `Baixa`), guiando a ordem de execução. | `Alta` (regra central de negócio escolar). |

*(Na execução, acrescentam-se ainda atributos operacionais: **Ambiente / Build**, **Executor**, **Status** [`Pass`, `Fail`, `Blocked`, `Not Run`], **Evidência** e **ID do Defeito**, se houver).*

### 4.2 Exemplo Ruim vs. Exemplo Bom (Sistema Escolar)

#### ❌ Exemplo RUIM (Anti-padrão comum de iniciantes)
> **ID:** Teste 1  
> **Título:** Testar notas  
> **Requisito:** —  
> **Pré-condições:** —  
> **Dados:** Umas notas aí  
> **Passos:** Entra no sistema, coloca as notas do aluno e vê se funcionou.  
> **Resultado Esperado:** O sistema funciona certo.  
> **Pós-condição:** —  
> **Prioridade:** Normal

**Por que este caso é ruim?**
* Não possui rastreabilidade (`Requisito` vazio).
* Não informa se o usuário precisa estar logado ou ter um aluno cadastrado (`Pré-condições` ausentes).
* *"Umas notas aí"* não testa fronteiras (`3,9`, `4,0`, `5,9`, `6,0`), nem diz se espera aprovação, recuperação ou reprovação.
* *"O sistema funciona certo"* é subjetivo — não permite saber se falhou quando um aluno com média `5,9` aparece como aprovado por um erro de arredondamento.

#### ✅ Exemplo BOM (Padrão ISO/IEC/IEEE 29119-3 e CTFL 4.0.1)
> **ID:** `CT-ESC-004`  
> **Título:** Validar classificação "Recuperação" no limite superior da faixa (média 5,9)  
> **Requisito:** `RF-03` — Classificação de situação escolar (Recuperação entre 4,0 e 5,9)  
> **Pré-condições:** Ambiente QA ativo (`v1.2.0`); usuário `prof.silva` autenticado; aluno `2026002` ativo na turma `DS-2026-M1` com notas zeradas/em aberto.  
> **Dados de Teste:** `matricula = "2026002"`, `N1 = "5.8"`, `N2 = "6.0"` (Média aritmética = `5.9`).  
> **Passos:**  
> 1. Abrir a página `/notas/lancar`.  
> 2. Informar a matrícula `2026002` no campo de busca e clicar em "Buscar".  
> 3. Digitar `5.8` no campo Nota 1 (`N1`) e `6.0` no campo Nota 2 (`N2`).  
> 4. Clicar no botão "Calcular e Salvar".  
> **Resultado Esperado:** O sistema exibe a média calculada `"5.9"` e o texto exato `"Recuperação"` no indicador de situação do aluno, sem mensagens de erro.  
> **Pós-condição:** Registro acadêmico do aluno `2026002` persistido com média `5.9` e status `RECUPERACAO` no banco de dados de QA.  
> **Prioridade:** `Alta`

---

## 5. Técnicas Caixa-Preta e Baseadas na Experiência Aplicadas ao Sistema Escolar

Para dominar as técnicas do **Capítulo 4 do ISTQB CTFL 4.0.1** e da **ISO/IEC/IEEE 29119-4**, vamos aplicá-las integralmente a um **Sistema Escolar de Notas e Acesso** com as seguintes especificações:

> **Especificação do Sistema Escolar (Base de Teste):**
> * **`RF-01` (Login e Bloqueio):** O usuário autentica-se com matrícula/e-mail e senha. Após **3 tentativas consecutivas com senha incorreta**, a conta é **bloqueada por 30 segundos**. Durante os 30s, nenhuma tentativa (nem com senha correta) deve autenticar. Após os 30s, o acesso é liberado novamente. Um login válido antes do 3º erro zera o contador.
> * **`RF-02` (Validação de Notas):** As notas lançadas (`N1` e `N2`) e a média final aceitam valores numéricos de **0,0 a 10,0** (precisão de 1 casa decimal, passo `0,1`). Valores `< 0,0`, `> 10,0`, vazios ou não numéricos devem ser rejeitados com mensagem de validação.
> * **`RF-03` (Situação pela Média):** Dada a média $M = (N1 + N2)/2$:
>   * **Aprovado:** $M \ge 6,0$ (ou seja, $6,0 \le M \le 10,0$)
>   * **Recuperação:** $4,0 \le M \le 5,9$
>   * **Reprovado:** $M < 4,0$ (ou seja, $0,0 \le M \le 3,9$)
> * **`RF-04` (Fechamento pós-Recuperação):** Apenas alunos em *Recuperação* realizam a Prova de Recuperação (`NR`). Se $NR \ge 6,0$, ficam *Aprovados após recuperação*; se $NR < 6,0$, ficam *Reprovados*.

---

### 5.1 Partição de Equivalência (EP — *Equivalence Partitioning*)

**Conceito (CTFL 4.0.1 / Lee Copeland):** Divide os dados de entrada (ou saída) em **partições (classes de equivalência)** nas quais se espera que o sistema trate todos os valores pertencentes à mesma classe de maneira idêntica. Para atingir **100% de cobertura de partições**, deve-se testar **pelo menos um valor representativo de cada partição válida e de cada partição inválida**.

#### Partições Identificadas para a Nota / Média Final (`RF-02` e `RF-03`)

| Código da Partição | Tipo | Intervalo / Domínio | Comportamento Esperado | Valor Representativo | Caso de Teste |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PE-01** | Inválida (Abaixo do mínimo) | $M < 0,0$ | Rejeitar entrada e exibir erro de faixa. | `-2,5` | `CT-PE-01` |
| **PE-02** | Válida (Reprovado) | $0,0 \le M \le 3,9$ | Aceitar notas e classificar como `"Reprovado"`. | `2,0` (`N1=2,0; N2=2,0`) | `CT-PE-02` |
| **PE-03** | Válida (Recuperação) | $4,0 \le M \le 5,9$ | Aceitar notas e classificar como `"Recuperação"`. | `5,0` (`N1=5,0; N2=5,0`) | `CT-PE-03` |
| **PE-04** | Válida (Aprovado) | $6,0 \le M \le 10,0$ | Aceitar notas e classificar como `"Aprovado"`. | `8,5` (`N1=8,0; N2=9,0`) | `CT-PE-04` |
| **PE-05** | Inválida (Acima do máximo) | $M > 10,0$ | Rejeitar entrada e exibir erro de faixa. | `12,0` | `CT-PE-05` |
| **PE-06** | Inválida (Tipo/Formato) | Não numérico / vazio | Rejeitar entrada e solicitar número válido. | `"abc"` / `""` | `CT-PE-06` |

*(Cobertura alcançada: 6/6 partições = **100% de cobertura de partição de equivalência** com apenas 6 casos de teste, em vez de testar centenas de combinações decimais).*

---

### 5.2 Análise de Valor-Limite (BVA — *Boundary Value Analysis*: 2 Valores vs. 3 Valores)

**Conceito (CTFL 4.0.1 / Lee Copeland):** Defeitos costumam se concentrar exatamente nas **bordas (limites)** entre partições ordenadas — por exemplo, quando um desenvolvedor escreve `if (media > 6)` em vez de `if (media >= 6)` (erro *off-by-one*), ou `if (media == 6)` em vez de `>=`.

Uma das atualizações mais importantes do **ISTQB CTFL 4.0 / 4.0.1** (reforçada pelos guias complementares do **BSTQB**) é a distinção explícita entre duas abordagens:

1. **BVA de 2 Valores (*2-Value BVA*):** Para cada limite entre duas partições adjacentes, testam-se **2 valores**: o próprio valor-limite e seu vizinho mais próximo na partição adjacente (considerando a precisão do sistema; aqui, passo $\Delta = 0,1$).
2. **BVA de 3 Valores (*3-Value BVA*):** Para cada valor-limite $b$, testam-se **3 valores**: o vizinho abaixo ($b - \Delta$), o próprio limite ($b$) e o vizinho acima ($b + \Delta$). É mais rigoroso porque detecta erros onde o programador confundiu `>=` com `==` ou falhou apenas *dentro* da faixa válida logo após a borda.

#### Mapeamento Completo das Fronteiras da Média Escolar ($\Delta = 0,1$)

Temos **6 valores-limite** nas bordas das partições ordenadas (`0,0`, `3,9`, `4,0`, `5,9`, `6,0`, `10,0`):

| Fronteira Analisada | BVA — 2 Valores | BVA — 3 Valores (por limite individual) |
| :--- | :--- | :--- |
| Entre **PE-01 (Inválida)** e **PE-02 (Reprovado)** (`0,0`) | `-0,1` ; `0,0` | `-0,1` ; `0,0` ; `0,1` |
| Entre **PE-02 (Reprovado)** e **PE-03 (Recuperação)** (`3,9` $\leftrightarrow$ `4,0`) | `3,9` ; `4,0` | Para `3,9`: `3,8 ; 3,9 ; 4,0` <br> Para `4,0`: `3,9 ; 4,0 ; 4,1` |
| Entre **PE-03 (Recuperação)** e **PE-04 (Aprovado)** (`5,9` $\leftrightarrow$ `6,0`) | `5,9` ; `6,0` | Para `5,9`: `5,8 ; 5,9 ; 6,0` <br> Para `6,0`: `5,9 ; 6,0 ; 6,1` |
| Entre **PE-04 (Aprovado)** e **PE-05 (Inválida)** (`10,0`) | `10,0` ; `10,1` | `9,9` ; `10,0` ; `10,1` |

#### Conjunto Consolidado de Casos de Teste (Sem Duplicatas)

* **Total com BVA de 2 Valores (8 valores únicos):** `{-0,1 ; 0,0 ; 3,9 ; 4,0 ; 5,9 ; 6,0 ; 10,0 ; 10,1}`
* **Total com BVA de 3 Valores (14 valores únicos):** `{-0,1 ; 0,0 ; 0,1 ; 3,8 ; 3,9 ; 4,0 ; 4,1 ; 5,8 ; 5,9 ; 6,0 ; 6,1 ; 9,9 ; 10,0 ; 10,1}`

| ID do Caso | Valor Testado (Média) | Entradas (`N1` e `N2`) | Abordagem | Resultado Esperado |
| :--- | :---: | :--- | :--- | :--- |
| `CT-VL-01` | `-0,1` | `N1 = -0,1` (campo individual) | 2 e 3 valores | Mensagem de erro: `"Nota deve estar entre 0,0 e 10,0"` |
| `CT-VL-02` | `0,0` | `N1 = 0,0 ; N2 = 0,0` | 2 e 3 valores | Média `0,0` $\rightarrow$ `"Reprovado"` |
| `CT-VL-03` | `0,1` | `N1 = 0,1 ; N2 = 0,1` | Apenas 3 valores | Média `0,1` $\rightarrow$ `"Reprovado"` |
| `CT-VL-04` | `3,8` | `N1 = 3,8 ; N2 = 3,8` | Apenas 3 valores | Média `3,8` $\rightarrow$ `"Reprovado"` |
| `CT-VL-05` | `3,9` | `N1 = 3,9 ; N2 = 3,9` | 2 e 3 valores | Média `3,9` $\rightarrow$ `"Reprovado"` |
| `CT-VL-06` | `4,0` | `N1 = 4,0 ; N2 = 4,0` | 2 e 3 valores | Média `4,0` $\rightarrow$ `"Recuperação"` |
| `CT-VL-07` | `4,1` | `N1 = 4,1 ; N2 = 4,1` | Apenas 3 valores | Média `4,1` $\rightarrow$ `"Recuperação"` |
| `CT-VL-08` | `5,8` | `N1 = 5,8 ; N2 = 5,8` | Apenas 3 valores | Média `5,8` $\rightarrow$ `"Recuperação"` |
| `CT-VL-09` | `5,9` | `N1 = 5,9 ; N2 = 5,9` | 2 e 3 valores | Média `5,9` $\rightarrow$ `"Recuperação"` |
| `CT-VL-10` | `6,0` | `N1 = 6,0 ; N2 = 6,0` | 2 e 3 valores | Média `6,0` $\rightarrow$ `"Aprovado"` |
| `CT-VL-11` | `6,1` | `N1 = 6,1 ; N2 = 6,1` | Apenas 3 valores | Média `6,1` $\rightarrow$ `"Aprovado"` |
| `CT-VL-12` | `9,9` | `N1 = 9,9 ; N2 = 9,9` | Apenas 3 valores | Média `9,9` $\rightarrow$ `"Aprovado"` |
| `CT-VL-13` | `10,0` | `N1 = 10,0 ; N2 = 10,0` | 2 e 3 valores | Média `10,0` $\rightarrow$ `"Aprovado"` |
| `CT-VL-14` | `10,1` | `N1 = 10,1` (campo individual) | 2 e 3 valores | Mensagem de erro: `"Nota deve estar entre 0,0 e 10,0"` |

> [!TIP]
> **Por que o BVA de 3 valores importa na prática?** Imagine um bug onde o desenvolvedor escreveu `if (media == 6.0) return "Aprovado"; else if (media < 6.0) ...` ou esqueceu o `else` para `6.1`. O BVA de 2 valores (`5.9` e `6.0`) passaria sem ver o defeito! O valor `6.1` do BVA de 3 valores o captura imediatamente.

---

### 5.3 Tabela de Decisão (*Decision Table Testing*)

**Conceito (CTFL 4.0.1 / Lee Copeland):** Ideal para regras de negócio que dependem de **combinações lógicas de múltiplas condições** resultando em ações específicas. Uma tabela completa de $n$ condições booleanas (V/F) possui $2^n$ combinações (regras), que em seguida podem ser **reduzidas/colapsadas** eliminando combinações matematicamente impossíveis ou marcando condições irrelevantes com `-` (*Don't Care*).

Vamos modelar a regra de **Fechamento Semestral com Recuperação (`RF-02`, `RF-03` e `RF-04`)** usando 4 condições booleanas:
* **C1:** Notas informadas são válidas ($0,0 \le N \le 10,0$)?
* **C2:** Média inicial $M \ge 6,0$?
* **C3:** Média inicial $M \ge 4,0$?
* **C4:** Nota da Prova de Recuperação $NR \ge 6,0$?

*(Com 4 condições booleanas teríamos $2^4 = 16$ colunas; aplicando o colapso de regras impossíveis — como C2=V e C3=F — e condições irrelevantes `-`, reduzimos para **5 regras efetivas**, mantendo 100% de cobertura lógica da tabela).*

#### Tabela de Decisão Reduzida (Fechamento Escolar)

| Condições / Ações | Regra 1 | Regra 2 | Regra 3 | Regra 4 | Regra 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **C1:** Notas válidas ($0,0$ a $10,0$)? | **F** | **V** | **V** | **V** | **V** |
| **C2:** Média inicial $\ge 6,0$? | `-` | **V** | **F** | **F** | **F** |
| **C3:** Média inicial $\ge 4,0$? | `-` | *(V)* | **V** | **V** | **F** |
| **C4:** Nota na Recuperação $\ge 6,0$? | `-` | `-` | **V** | **F** | `-` |
| **A1:** Exibir erro de validação | **X** | | | | |
| **A2:** Habilitar campo Prova de Recuperação | | | **X** | **X** | |
| **A3:** Situação final = `"Aprovado"` | | **X** | | | |
| **A4:** Situação final = `"Aprovado após recuperação"` | | | **X** | | |
| **A5:** Situação final = `"Reprovado"` | | | | **X** | **X** |

#### Casos de Teste Derivados da Tabela de Decisão

| ID do Caso | Regra | Entradas Concretas | Resultado Esperado |
| :--- | :---: | :--- | :--- |
| `CT-TD-01` | Regra 1 | `N1 = 11,0 ; N2 = 7,0` | Exibe mensagem de erro de validação; não calcula média nem situação. |
| `CT-TD-02` | Regra 2 | `N1 = 7,0 ; N2 = 6,0` (Média `6,5`) | Situação final `"Aprovado"`; campo de recuperação permanece desabilitado. |
| `CT-TD-03` | Regra 3 | `N1 = 5,0 ; N2 = 5,0` (Média `5,0`); `NR = 6,5` | Campo `NR` habilitado; após lançar `6,5`, situação final `"Aprovado após recuperação"`. |
| `CT-TD-04` | Regra 4 | `N1 = 4,0 ; N2 = 5,0` (Média `4,5`); `NR = 5,5` | Campo `NR` habilitado; após lançar `5,5`, situação final `"Reprovado"`. |
| `CT-TD-05` | Regra 5 | `N1 = 3,0 ; N2 = 4,0` (Média `3,5`) | Situação final `"Reprovado"` direto; campo de recuperação não é habilitado. |

---

### 5.4 Transição de Estado (*State Transition Testing*)

**Conceito (CTFL 4.0.1 / Lee Copeland):** Usada quando a resposta do sistema depende **não apenas da entrada atual, mas também do histórico de eventos e do estado atual**. Modelamos **Estados**, **Eventos**, **Transições** e **Ações**.

Aplicação exata à regra **`RF-01` (Login com bloqueio após 3 senhas erradas por 30 segundos)**:

```mermaid
stateDiagram-v2
    [*] --> S0_Desbloqueado : Sistema iniciado
    S0_Desbloqueado --> S4_Autenticado : "E1: Senha correta / Acesso liberado"
    S0_Desbloqueado --> S1_Erro1 : "E2: Senha errada / Erro (1/3)"
    S1_Erro1 --> S4_Autenticado : "E1: Senha correta / Zera contador"
    S1_Erro1 --> S2_Erro2 : "E2: Senha errada / Erro (2/3)"
    S2_Erro2 --> S4_Autenticado : "E1: Senha correta / Zera contador"
    S2_Erro2 --> S3_Bloqueado : "E2: Senha errada / Bloqueia 30s"
    S3_Bloqueado --> S3_Bloqueado : "E4: Qualquer login < 30s / Recusa acesso"
    S3_Bloqueado --> S0_Desbloqueado : "E3: Timer >= 30s / Desbloqueia conta"
    S4_Autenticado --> S0_Desbloqueado : "E5: Logout / Encerra sessão"
```

#### Tabela de Transição de Estados (Cobertura de Transições Válidas e Inválidas)

| Estado Atual | Evento | Próximo Estado | Ação / Saída Esperada | Validade da Transição |
| :--- | :--- | :--- | :--- | :---: |
| `S0: Desbloqueado (0 erros)` | `E1`: Credenciais válidas | `S4: Autenticado` | Redireciona para `/painel` | Válida |
| `S0: Desbloqueado (0 erros)` | `E2`: Senha incorreta | `S1: Erro 1` | Exibe `"Senha inválida (tentativa 1 de 3)"` | Válida |
| `S1: Erro 1` | `E1`: Credenciais válidas | `S4: Autenticado` | Zera contador e redireciona para `/painel` | Válida |
| `S1: Erro 1` | `E2`: Senha incorreta | `S2: Erro 2` | Exibe `"Senha inválida (tentativa 2 de 3)"` | Válida |
| `S2: Erro 2` | `E1`: Credenciais válidas | `S4: Autenticado` | Zera contador e redireciona para `/painel` | Válida |
| `S2: Erro 2` | `E2`: Senha incorreta | `S3: Bloqueado` | Bloqueia conta e exibe `"Conta bloqueada por 30 segundos"` | Válida |
| `S3: Bloqueado` | `E4`: Tentativa com senha **correta** antes de 30s | `S3: Bloqueado` | **Nega acesso** e mantém mensagem de bloqueio com contagem regressiva | **Transição Inválida (Bloqueada)** |
| `S3: Bloqueado` | `E3`: Decorridos $\ge 30$ segundos | `S0: Desbloqueado` | Contador resetado; próxima tentativa válida aceita | Válida |

#### Casos de Teste Derivados (Cobertura *0-Switch* + Transição Inválida)

| ID do Caso | Sequência de Eventos / Estados | Objetivo de Cobertura | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| `CT-TE-01` | `S0` $\xrightarrow{E1}$ `S4` | Caminho feliz de login. | Usuário autenticado no painel. |
| `CT-TE-02` | `S0` $\xrightarrow{E2}$ `S1` $\xrightarrow{E2}$ `S2` $\xrightarrow{E2}$ `S3` | Atingir bloqueio após exatas 3 falhas consecutivas. | Na 3ª falha, exibe bloqueio de 30 segundos. |
| `CT-TE-03` | `S0` $\xrightarrow{E2}$ `S1` $\xrightarrow{E2}$ `S2` $\xrightarrow{E1}$ `S4` $\xrightarrow{E5}$ `S0` $\xrightarrow{E2}$ `S1` | Verificar se login válido após 2 erros **zera o contador** (evitando falso bloqueio no erro seguinte). | Login válido funciona; erro após logout volta para tentativa 1 de 3 (não bloqueia!). |
| `CT-TE-04` | `S3` $\xrightarrow{E4\text{ (10s, senha certa)}}$ `S3` | **Transição inválida:** tentar entrar com a senha correta durante o bloqueio. | Login **recusado**; permanece bloqueado pelos segundos restantes. |
| `CT-TE-05` | `S3` $\xrightarrow{E3\text{ (31s)}}$ `S0` $\xrightarrow{E1}$ `S4` | Desbloqueio automático após expirar os 30 segundos. | Após 31s, login com senha correta é aceito normalmente. |

---

### 5.5 Técnicas Baseadas na Experiência (CTFL 4.0.1 — Seção 4.4)

Complementam as técnicas formais utilizando a intuição, o conhecimento de domínio e a memória de falhas recorrentes do testador:

1. **Suposição de Erro (*Error Guessing*):** Antecipar defeitos típicos de programação no sistema escolar:
   * Digitar nota com **vírgula** (`5,9`) em campo que só aceita ponto (`5.9`), causando erro `NaN` ou conversão incorreta no backend.
   * Problema de **arredondamento de ponto flutuante** (`(5.9 + 6.0) / 2 = 5.95`): o sistema exibe `6,0` na tela por máscara visual, mas compara `5.95 < 6.0` no `if` e classifica como `"Recuperação"`!
   * Enviar espaços em branco no início/fim da senha (`" Senha123 "`).
   * Abrir duas abas simultâneas para tentar burlar a contagem de 3 erros no login (condição de corrida no servidor).
2. **Teste Exploratório (*Exploratory Testing*):** Execução simultânea de aprendizado, modelagem e execução de testes em sessões com tempo delimitado (*time-boxed*) guiadas por uma **Carta de Teste (*Test Charter*)**.
   * *Exemplo de Charter (30 min):* *"Explorar a tela de Lançamento de Notas usando atalhos de teclado, botão Voltar do navegador e recarregamento de página durante o salvamento para identificar inconsistências de sessão ou duplicação de notas."*
3. **Teste Baseado em Checklist (*Checklist-Based Testing*):** Lista pré-estruturada de verificações para assegurar consistência entre entregas:
   * [ ] Mensagens de erro de nota inválida são claras e acessíveis?
   * [ ] O campo senha mascara os caracteres digitados (`type="password"`)?
   * [ ] O contador de 30s de bloqueio não é contornado limpando cookies/localStorage?
   * [ ] O layout do boletim escolar não quebra em tela de celular (responsividade)?

---

## 6. Da Especificação à Automação Visual: Etapas no Selenium IDE

O **Selenium IDE** é uma ferramenta visual oficial do ecossistema Selenium (extensão para Chrome/Edge/Firefox) que permite gravar, editar, organizar em suítes e reproduzir interações no navegador usando comandos no formato **Selenese**: **`Command` (Ação/Verificação) | `Target` (Seletor do Elemento) | `Value` (Dado/Texto Esperado)**.

### 6.1 Comandos Essenciais e Boas Práticas

* **`open`:** Abre uma URL. Ao configurar a **Base URL** no projeto (ex.: `http://localhost:3000` em Dev ou `https://qa-escola.senai.local` em QA), basta passar o caminho relativo no *Target* (ex.: `/login` ou `/notas/lancar`). Isso permite alternar de ambiente em segundos sem reescrever os testes!
* **`type`:** Limpa o campo localizado em *Target* e digita o texto informado em *Value*.
* **`click`:** Simula o clique do mouse sobre botões, links ou seletores.
* **`assertText` vs. `verifyText` (Diferença Crítica!):**
  * **`assertText`:** Se o texto do elemento não corresponder ao esperado, **a execução do teste é abortada imediatamente** (use para pré-condições críticas, como confirmar que o login funcionou antes de tentar lançar notas).
  * **`verifyText`:** Se falhar, **registra o erro no log, mas continua executando os próximos passos** (útil para validar múltiplos campos de uma tela no mesmo teste).
* **Sincronização e Seletores Estáveis:** Prefira seletores por `id=...` ou `css=[data-testid="..."]` em vez de XPath posicional frágil (`/html/body/div[3]/button`). Para aguardar elementos assíncronos ou o fim dos 30 segundos do bloqueio, use comandos de espera (`waitForElementVisible`, `pause` quando o requisito exige espera temporal real de 30s).

### 6.2 Conversão dos Casos de Teste em Etapas Visuais (Selenium IDE)

Abaixo estão casos representativos de **todas as 4 técnicas caixa-preta** traduzidos diretamente para tabelas Selenese prontas para execução no Selenium IDE (`Base URL = http://localhost:3000`).

#### Exemplo 1 — Partição de Equivalência & BVA (`CT-VL-10`: Média `6,0` $\rightarrow$ Aprovado)

| Passo | Command | Target | Value | Finalidade |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `open` | `/notas/lancar` | | Abre a página de lançamento de notas. |
| 2 | `type` | `id=matricula` | `2026001` | Informa matrícula do aluno de teste. |
| 3 | `click` | `id=btn-buscar` | | Carrega o registro do aluno. |
| 4 | `type` | `id=nota-n1` | `6.0` | Digita N1 no limite inferior de aprovação. |
| 5 | `type` | `id=nota-n2` | `6.0` | Digita N2 no limite inferior de aprovação. |
| 6 | `click` | `id=btn-salvar` | | Dispara o cálculo e salvamento. |
| 7 | `verifyText` | `id=media-final` | `6.0` | Verifica se a média calculada está exata (não aborta). |
| 8 | `assertText` | `id=status-aluno` | `Aprovado` | Valida criticamente o rótulo `"Aprovado"`. |

#### Exemplo 2 — BVA Fronteira de Recuperação & Nota Inválida (`CT-VL-09` e `CT-VL-14`)

| Caso | Passo | Command | Target | Value |
| :--- | :-: | :--- | :--- | :--- |
| **`CT-VL-09`** (`5,9`) | 1 | `open` | `/notas/lancar` | |
| | 2 | `type` | `id=matricula` | `2026002` |
| | 3 | `click` | `id=btn-buscar` | |
| | 4 | `type` | `id=nota-n1` | `5.9` |
| | 5 | `type` | `id=nota-n2` | `5.9` |
| | 6 | `click` | `id=btn-salvar` | |
| | 7 | `assertText` | `id=status-aluno` | `Recuperação` |
| **`CT-VL-14`** (`10,1`) | 1 | `open` | `/notas/lancar` | |
| | 2 | `type` | `id=nota-n1` | `10.1` |
| | 3 | `type` | `id=nota-n2` | `8.0` |
| | 4 | `click` | `id=btn-salvar` | |
| | 5 | `assertText` | `css=.alert-erro` | `Nota deve estar entre 0,0 e 10,0` |

#### Exemplo 3 — Tabela de Decisão (`CT-TD-03`: Média `5,0` + Recuperação `6,5` $\rightarrow$ Aprovado após recuperação)

| Passo | Command | Target | Value | Finalidade |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `open` | `/notas/lancar` | | Acessa tela de notas. |
| 2 | `type` | `id=matricula` | `2026003` | Seleciona aluno de teste. |
| 3 | `click` | `id=btn-buscar` | | Carrega ficha do aluno. |
| 4 | `type` | `id=nota-n1` | `5.0` | Informa N1. |
| 5 | `type` | `id=nota-n2` | `5.0` | Informa N2 (Média = `5,0`). |
| 6 | `click` | `id=btn-salvar` | | Salva notas regulares. |
| 7 | `assertText` | `id=status-aluno` | `Recuperação` | Confirma que abriu condição de recuperação. |
| 8 | `type` | `id=nota-recuperacao` | `6.5` | Informa nota na prova de recuperação ($\ge 6,0$). |
| 9 | `click` | `id=btn-fechar-recuperacao` | | Consolida fechamento. |
| 10 | `assertText` | `id=status-aluno` | `Aprovado após recuperação` | Valida ação A4 da Regra 3. |

#### Exemplo 4 — Transição de Estado (`CT-TE-02`, `CT-TE-04` e `CT-TE-05`: Bloqueio por 30s após 3 erros e desbloqueio)

| Passo | Command | Target | Value | Estado Esperado |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `open` | `/login` | | `S0: Desbloqueado` |
| 2 | `type` | `id=usuario` | `prof.silva` | — |
| 3 | `type` | `id=senha` | `Errada1` | — |
| 4 | `click` | `id=btn-entrar` | | `S1` |
| 5 | `verifyText` | `css=.msg-erro` | `Senha inválida (tentativa 1 de 3)` | Confirma 1º erro. |
| 6 | `type` | `id=senha` | `Errada2` | — |
| 7 | `click` | `id=btn-entrar` | | `S2` |
| 8 | `verifyText` | `css=.msg-erro` | `Senha inválida (tentativa 2 de 3)` | Confirma 2º erro. |
| 9 | `type` | `id=senha` | `Errada3` | — |
| 10 | `click` | `id=btn-entrar` | | `S3: Bloqueado` |
| 11 | `assertText` | `css=.msg-bloqueio` | `Conta bloqueada por 30 segundos` | Confirma bloqueio na 3ª falha. |
| 12 | `type` | `id=senha` | `SenhaCorreta123` | Testa transição inválida durante bloqueio (`CT-TE-04`). |
| 13 | `click` | `id=btn-entrar` | | `S3` (deve continuar bloqueado!). |
| 14 | `assertText` | `css=.msg-bloqueio` | `Conta bloqueada` | Valida que senha certa não fura bloqueio. |
| 15 | `pause` | `31000` | | Aguarda 31 segundos (em ms) para expirar o timer. |
| 16 | `type` | `id=senha` | `SenhaCorreta123` | Testa desbloqueio (`CT-TE-05`). |
| 17 | `click` | `id=btn-entrar` | | `S4: Autenticado` |
| 18 | `assertText` | `css=.header-usuario` | `Bem-vindo, prof.silva` | Valida retorno à operação normal. |

---

## 7. Matriz de Rastreabilidade (Requisito × Caso de Teste)

Segundo o **ISTQB CTFL 4.0.1**, a **rastreabilidade bidirecional** conecta os itens da base de teste (requisitos) às condições, casos de teste, scripts e defeitos. Ela serve para:
* **Para frente (*Forward*):** Garantir que **todo requisito** possui ao menos um caso de teste (sem lacunas de cobertura).
* **Para trás (*Backward*):** Garantir que **todo caso de teste** justifica-se por um requisito válido (sem testes órfãos) e permitir **análise de impacto** rápida quando uma regra muda (ex.: se a média de aprovação mudar de `6,0` para `7,0`, sabemos exatamente quais casos e scripts atualizar).

| ID Requisito | Descrição Resumida do Requisito | Condição de Teste | Casos de Teste Associados | Técnica Aplicada | Script Selenium IDE | Status / Defeito (Exemplo) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`RF-01`** | Autenticação e bloqueio de 30s após 3 senhas erradas | Login válido, contagem de erros, bloqueio, tentativa no bloqueio e desbloqueio após 30s | `CT-TE-01`, `CT-TE-02`, `CT-TE-03`, `CT-TE-04`, `CT-TE-05` | Transição de Estado + Suposição de Erro | `suite_login_bloqueio.side` | `Pass` (4) / `Fail` (`CT-TE-04` $\rightarrow$ `BUG-07`) |
| **`RF-02`** | Validação de notas individuais e média entre `0,0` e `10,0` | Valores abaixo de `0,0`, acima de `10,0` e formato não numérico/vazio | `CT-PE-01`, `CT-PE-05`, `CT-PE-06`, `CT-VL-01`, `CT-VL-14`, `CT-TD-01` | Partição de Equivalência + BVA (2/3 val.) + Tabela de Decisão | `suite_notas_validacao.side` | `Pass` (6) |
| **`RF-03`** | Classificação final: Reprovado (`< 4`), Recuperação (`4..5,9`), Aprovado (`>= 6`) | Faixas e todas as bordas (`0,0`, `3,9`, `4,0`, `5,9`, `6,0`, `10,0` e vizinhos) | `CT-PE-02..04`, `CT-VL-02..13`, `CT-TD-02`, `CT-TD-05` | Partição de Equivalência + BVA (2 e 3 val.) + Tabela de Decisão | `suite_notas_fronteiras.side` | `Fail` (`CT-VL-09` $\rightarrow$ `BUG-12` arredondamento) |
| **`RF-04`** | Fechamento com prova de recuperação (`NR >= 6,0`) | Habilitação de `NR` apenas na recuperação e cálculo final | `CT-TD-03`, `CT-TD-04` | Tabela de Decisão | `suite_recuperacao.side` | `Pass` (2) |

---

## 8. Roteiro de Prática Guiada de 90 Minutos (SENAI)

**Contexto:** Aula prática de laboratório no Curso Técnico em Desenvolvimento de Sistemas (SENAI) — Unidade Curricular de *Teste de Sistemas / Qualidade de Software*.  
**Organização:** Turma dividida em **squads de 3 alunos** (1 Líder de Teste/RTM, 1 Analista de Casos de Teste, 1 Executor/Automatizador no Selenium IDE — com rotação de papéis na segunda bateria para exercitar independência).  
**Infraestrutura prévia do instrutor:** Aplicação web de demonstração (*Sistema Escolar de Notas e Login* em Node/Python/Docker) rodando em `http://localhost:3000` (com 1 ou 2 bugs propositais plantados, como `< 6` vs `<= 6` ou bloqueio que não impede senha certa dentro dos 30s) + navegador com extensão **Selenium IDE** instalada + modelo de planilha compartilhada (Casos de Teste + RTM).

| Tempo | Bloco / Etapa | Atividades Conduzidas (Instrutor e Alunos) | Entregável / Evidência |
| :--- | :--- | :--- | :--- |
| **00–10 min** | **1. Briefing e Verificação de Ambiente** | Apresentação das regras do Sistema Escolar (`RF-01` a `RF-04`). Cada squad aplica o **Checklist de Prontidão do Ambiente** (verificar URL, versão do build, dados sintéticos de alunos `2026001..2026005`, relógio e Selenium IDE). Discussão rápida: *"Por que não usamos notas reais de alunos da escola?"* (LGPD). | Checklist de Ambiente preenchido e validado. |
| **10–20 min** | **2. Organização da Squad e Independência** | Definição dos papéis (Líder, Analista, Automatizador). O instrutor explica o princípio de Myers (*independência*): nenhuma squad testará o código que ela própria escreveu (troca de instâncias/repositórios ou uso de sistema com defeitos ocultos). | Quadro de papéis da squad registrado. |
| **20–45 min** | **3. Modelagem Caixa-Preta e Casos de Teste** | Cada squad aplica as 4 técnicas para cobrir `RF-01..RF-04`:<br>• **BVA 3 valores** nas fronteiras `3,9/4,0` e `5,9/6,0`;<br>• **Tabela de Decisão** para fechamento com recuperação;<br>• **Transição de Estado** para o bloqueio de 30s no login.<br>Redigir **no mínimo 6 casos completos** com os 9 atributos padronizados (ID, pré-condição, dados, passos, resultado esperado, pós-condição, prioridade). | Planilha com $\ge 6$ Casos de Teste completos. |
| **45–70 min** | **4. Automação Visual no Selenium IDE e Rastreabilidade** | O Automatizador converte **3 casos principais** (1 de limite de nota, 1 de tabela de decisão/recuperação e 1 do fluxo de bloqueio de login) em comandos Selenese (`open`, `type`, `click`, `verifyText`, `assertText`) no Selenium IDE. Enquanto isso, o Líder preenche a **Matriz de Rastreabilidade (RTM)** cruzando `RF` $\times$ `CT` $\times$ Script. | Arquivo `.side` exportado + RTM 100% preenchida para `RF-01..RF-04`. |
| **70–82 min** | **5. Execução Cruzada e Registro de Bugs** | Execução da suíte no Selenium IDE + 5 minutos de **Teste Exploratório (*Test Charter*)** para caçar bugs não previstos (ex.: vírgula vs. ponto, arredondamento `5,95`). Registro de pelo menos 1 defeito encontrado com passos reproduzíveis e captura de tela. | Log de execução (`Pass/Fail`) + Relatório de Bug reproduzível. |
| **82–90 min** | **6. Debriefing e Fechamento** | Revisão coletiva: quais bugs só foram achados pelo BVA de 3 valores ou pela transição inválida no bloqueio? Por que `assertText` parou antes de `verifyText`? Fechamento conectando ao fluxo profissional de CI/CD. | Síntese oral + entrega no AVA/GitHub. |

### Rubrica Rápida de Avaliação (100 pontos)
* **Configuração e Checklist de Ambiente + Papéis (15 pts):** Verificou paridade, dados sintéticos e dependências antes de executar.
* **Qualidade dos Casos de Teste (30 pts):** Contêm todos os 9 atributos, dados concretos e resultados esperados verificáveis.
* **Aplicação Correta das Técnicas Caixa-Preta (25 pts):** Valores de fronteira (2/3 valores), tabela de decisão sem lacunas e estados de bloqueio corretos.
* **Selenium IDE + RTM (20 pts):** Scripts executáveis com `assertText`/`verifyText` adequados e rastreabilidade bidirecional sem requisitos descobertos.
* **Report de Defeito (10 pts):** Clareza e reprodutibilidade do bug encontrado.

---

## 9. Quiz Avaliativo: 15 Questões de Múltipla Escolha com Gabarito Comentado

### Questões

**1. (K1 — Psicologia do Teste / Myers)** Segundo Glenford J. Myers em *The Art of Software Testing*, qual é a definição correta de um caso de teste bem-sucedido?  
A) Um teste que passa sem exibir mensagens de erro na tela, provando que o programa está livre de defeitos.  
B) Um teste planejado exclusivamente pelo próprio desenvolvedor logo após compilar o código.  
C) Um teste que consegue descobrir um defeito ainda não conhecido no software.  
D) Um teste que executa todas as combinações possíveis de entrada (teste exaustivo).

**2. (K2 — Normas ISO 29119 vs. IEEE 829)** Qual afirmação descreve corretamente a relação entre a norma IEEE Std 829 e a série ISO/IEC/IEEE 29119?  
A) A IEEE 829 substituiu a ISO/IEC/IEEE 29119-3 em 2021 para projetos ágeis.  
B) A série ISO/IEC/IEEE 29119 substituiu a antiga IEEE 829, tratando documentação na Parte 3 (29119-3) e técnicas de modelagem de teste na Parte 4 (29119-4).  
C) A ISO/IEC/IEEE 29119-4 trata exclusivamente de testes caixa-branca automatizados em Java.  
D) A IEEE 829 definia todas as técnicas caixa-preta, enquanto a ISO 29119-3 trata apenas de hardware de servidores.

**3. (K2 — Ambiente de Teste e Paridade)** Um aluno desenvolveu o sistema escolar no notebook usando SQLite local e caminho fixo `C:\escola\fotos`. Ao subir para o servidor Linux de Homologação com PostgreSQL, o upload e as consultas falharam, gerando o clássico *"na minha máquina funciona"*. Qual prática resolve esse problema na raiz?  
A) Copiar o banco de dados de Produção diretamente para o notebook do aluno.  
B) Desativar os testes automatizados no servidor de Homologação.  
C) Adotar variáveis de ambiente para configurações e manter paridade de serviços/dependências via containers (ex.: Docker), seguindo o *Twelve-Factor App*.  
D) Pedir ao cliente para testar apenas no computador do desenvolvedor.

**4. (K2 — Dados de Teste e LGPD)** Conforme a LGPD (Lei nº 13.709/2018), sobre o uso de dados em ambientes de teste e homologação, assinale a alternativa CORRETA:  
A) Dados pseudonimizados (com chave de reversão guardada em outra tabela pelo controlador) já não são mais considerados dados pessoais pela LGPD.  
B) A cópia irrestrita de CPFs e nomes reais de alunos da Produção para o servidor de testes de alunos do curso é recomendada para garantir fidelidade.  
C) Apenas dados anonimizados de forma irreversível (por meios razoáveis) ou **dados sintéticos** (gerados artificialmente sem vínculo com pessoas reais) eliminam a exposição de titulares reais no ambiente de teste.  
D) A LGPD se aplica somente ao ambiente de Produção, nunca a backups ou bancos de Homologação.

**5. (K2 — Papéis e Independência do Teste)** No ISTQB CTFL 4.0.1, sobre os níveis de independência do teste, qual afirmação é VERDADEIRA?  
A) Quanto maior a independência do testador, menor o risco de conflitos de comunicação ou isolamento com os desenvolvedores.  
B) O maior nível de independência ocorre quando o próprio programador executa testes unitários no método que acabou de escrever.  
C) Testadores independentes tendem a encontrar defeitos diferentes daqueles encontrados pelos autores do código, pois não sofrem do mesmo viés cognitivo (*author bias*).  
D) Na abordagem *Whole-Team* (equipe completa), apenas o Gerente de Testes pode opinar sobre critérios de aceitação.

**6. (K2 — Processo e Artefatos CTFL 4.0.1)** Qual é a sequência lógica correta de derivação dos artefatos nas atividades do processo de teste segundo o ISTQB CTFL 4.0.1?  
A) Caso de Teste $\rightarrow$ Condição de Teste $\rightarrow$ Procedimento de Teste $\rightarrow$ Base de Teste.  
B) Base de Teste $\rightarrow$ Condição de Teste (Análise) $\rightarrow$ Caso de Teste (Modelagem) $\rightarrow$ Procedimento de Teste (Implementação).  
C) Procedimento de Teste $\rightarrow$ Base de Teste $\rightarrow$ Caso de Teste $\rightarrow$ Condição de Teste.  
D) Script Selenium $\rightarrow$ Matriz de Rastreabilidade $\rightarrow$ Requisito $\rightarrow$ Pré-condição.

**7. (K2 — Anatomia do Caso de Teste)** Um colega escreveu o seguinte passo em um caso de teste: *"Digite uma nota baixa e veja se reprova."* Qual par de atributos está gravemente mal especificado e impede a reprodutibilidade do teste?  
A) Prioridade e Pós-condição.  
B) Dados de Teste concretos e Resultado Esperado verificável.  
C) ID do caso e Nome do ambiente.  
D) Autor do caso e Sistema operacional.

**8. (K3 — Partição de Equivalência)** No sistema escolar, as notas válidas vão de `0,0` a `10,0` (Reprovado `< 4,0`; Recuperação de `4,0` a `5,9`; Aprovado $\ge 6,0$). Desconsiderando entradas não numéricas, qual conjunto de valores atinge **100% de cobertura das partições válidas e inválidas** de faixa numérica com o número mínimo de testes?  
A) `{0,0 ; 4,0 ; 6,0 ; 10,0}`  
B) `{-1,0 ; 2,5 ; 5,0 ; 8,0 ; 11,0}`  
C) `{3,9 ; 4,0 ; 5,9 ; 6,0}`  
D) `{1,0 ; 3,0 ; 7,0 ; 9,0}`

**9. (K3 — Análise de Valor-Limite de 2 Valores)** Aplicando **Análise de Valor-Limite de 2 valores** (precisão `0,1`) para a média escolar (`0,0` a `10,0`, com faixas `0,0..3,9`, `4,0..5,9` e `6,0..10,0`), quantos valores únicos de fronteira devem ser testados?  
A) 4 valores (`0,0 ; 4,0 ; 6,0 ; 10,0`)  
B) 6 valores (`-0,1 ; 3,9 ; 4,0 ; 5,9 ; 6,0 ; 10,1`)  
C) 8 valores (`-0,1 ; 0,0 ; 3,9 ; 4,0 ; 5,9 ; 6,0 ; 10,0 ; 10,1`)  
D) 14 valores (`-0,1 ; 0,0 ; 0,1 ; 3,8 ; 3,9 ; 4,0 ; 4,1 ; 5,8 ; 5,9 ; 6,0 ; 6,1 ; 9,9 ; 10,0 ; 10,1`)

**10. (K3 — Análise de Valor-Limite de 3 Valores)** Aplicando **Análise de Valor-Limite de 3 valores** (precisão `0,1`) especificamente apenas para o limite inferior da faixa de **Aprovação** (`6,0`), qual é o conjunto correto de valores?  
A) `{5,9 ; 6,0}`  
B) `{5,9 ; 6,0 ; 6,1}`  
C) `{5,8 ; 5,9 ; 6,0 ; 6,1}`  
D) `{6,0 ; 6,1 ; 6,2}`

**11. (K3 — Tabela de Decisão)** Um sistema escolar decide a promoção final com base em 3 condições: `C1: Média inicial >= 6,0`, `C2: Média inicial >= 4,0` e `C3: Nota na Recuperação >= 6,0`. Ao reduzir a tabela completa de $2^3 = 8$ regras, por que as linhas onde `C1 = Verdadeiro` e `C2 = Falso` são descartadas?  
A) Porque são casos de baixa prioridade que o PO pediu para ignorar.  
B) Porque representam uma combinação logicamente impossível (se a média é $\ge 6,0$, ela obrigatoriamente é $\ge 4,0$).  
C) Porque a técnica de Tabela de Decisão proíbe mais de 4 colunas no total.  
D) Porque a nota de recuperação anula a média inicial positiva.

**12. (K3 — Transição de Estado)** No requisito de login (`RF-01`), após 3 senhas incorretas consecutivas a conta muda para `Bloqueado` por 30 segundos. Considere a sequência de ações de um usuário a partir do estado inicial (`0 erros`):  
*1) Erra a senha $\rightarrow$ 2) Erra a senha $\rightarrow$ 3) Acerta a senha $\rightarrow$ 4) Faz logout $\rightarrow$ 5) Erra a senha.*  
Se o sistema funcionar conforme a especificação, qual deve ser o estado após o passo 5?  
A) `Bloqueado` por 30 segundos (pois acumulou 3 erros ao todo).  
B) `Tentativa Falha 1 (1 erro)`, pois o login bem-sucedido no passo 3 zerou o contador de erros anteriores.  
C) `Autenticado`, pois o logout mantém a sessão ativa.  
D) `Bloqueado` permanentemente até o administrador resetar.

**13. (K2 — Testes Baseados na Experiência)** Um testador lembra que cálculos em JavaScript/Python frequentemente geram imprecisões ou divergências de arredondamento (ex.: `5,95` exibido na tela como `6,0`, mas tratado internamente como `< 6,0`) e cria um caso específico para `N1 = 5,9` e `N2 = 6,0`. Qual técnica ele aplicou?  
A) Tabela de Decisão.  
B) Cobertura de Ramo (Caixa-Branca).  
C) Suposição de Erro (*Error Guessing*).  
D) Transição de Estado *1-Switch*.

**14. (K2 — Ferramenta Visual Selenium IDE)** Durante a execução automatizada de um caso de teste no Selenium IDE, você precisa validar uma mensagem secundária de rodapé, mas deseja que o script **continue executando** os passos seguintes caso esse texto falhe, registrando apenas o erro no log. Qual comando Selenese deve ser utilizado?  
A) `assertText`  
B) `verifyText`  
C) `type`  
D) `open`

**15. (K2 — Matriz de Rastreabilidade)** A coordenação pedagógica alterou a regra `RF-03`: a média de aprovação subiu de `6,0` para `7,0`. Qual artefato permite à equipe identificar rapidamente todos os casos de teste e scripts do Selenium IDE que precisam ser atualizados devido a essa mudança?  
A) O relatório de erro de sintaxe do compilador.  
B) O log de acesso ao servidor de Produção.  
C) A Matriz de Rastreabilidade (Requisito $\times$ Caso de Teste).  
D) O diagrama de classes do banco de dados.

---

### Gabarito Comentado

| Questão | Resposta | Comentário Explicativo |
| :---: | :---: | :--- |
| **1** | **C** | Para Glenford Myers (*The Art of Software Testing*), testar é executar um programa com a intenção de encontrar erros; logo, um teste bem-sucedido é o que revela um defeito desconhecido (A é o oposto; D é impossível). |
| **2** | **B** | A família internacional ISO/IEC/IEEE 29119 substituiu oficialmente a IEEE 829-2008. A Parte 3 (`29119-3`) padroniza a documentação de testes e a Parte 4 (`29119-4`) padroniza as técnicas de modelagem. |
| **3** | **C** | O problema *"na minha máquina funciona"* nasce da falta de paridade entre ambientes e configurações fixas no código. Containers (Docker) e configuração por variáveis de ambiente (*Twelve-Factor App*) garantem paridade entre Dev, QA e Homologação. |
| **4** | **C** | Pela LGPD (Arts. 5º, 12 e 13, § 4º), dados pseudonimizados continuam sendo dados pessoais; copiar bases reais de produção para teste viola princípios de finalidade e minimização. Dados sintéticos ou anonimização irreversível são as práticas corretas. |
| **5** | **C** | No CTFL 4.0.1 (Seção 1.5.3), a independência reduz o viés do autor (*author bias*), ajudando a descobrir outros tipos de defeitos. Porém, independência excessiva pode gerar isolamento (A incorreta) e no *Whole-Team* todos colaboram pela qualidade (D incorreta). |
| **6** | **B** | Conforme o fluxo do CTFL 4.0.1: analisa-se a **Base de Teste** para extrair **Condições de Teste** (Análise); modelam-se **Casos de Teste** a partir das condições (Modelagem); organizam-se os casos em **Procedimentos de Teste** executáveis (Implementação). |
| **7** | **B** | *"Uma nota baixa"* não especifica o valor exato (ex.: `3,9` vs `4,0`), e *"veja se reprova"* não define a saída observável esperada (mensagem ou status exato). Sem **Dados de Teste** e **Resultado Esperado** objetivos, o teste não é reprodutível. |
| **8** | **B** | Existem 5 partições numéricas: inválida `< 0` (`-1,0`), Reprovado `0..3,9` (`2,5`), Recuperação `4..5,9` (`5,0`), Aprovado `6..10` (`8,0`) e inválida `> 10` (`11,0`). A opção B cobre exatamente 1 valor de cada uma das 5 partições. |
| **9** | **C** | Na BVA de 2 valores para as 4 fronteiras entre partições (`0,0`, `3,9/4,0`, `5,9/6,0`, `10,0`), obtêm-se os 8 valores únicos: `-0,1`, `0,0`, `3,9`, `4,0`, `5,9`, `6,0`, `10,0` e `10,1`. (14 valores seria o total da BVA de 3 valores). |
| **10** | **B** | Na BVA de 3 valores, para o limite `b = 6,0` com passo `0,1`, testam-se `b - 0,1`, `b` e `b + 0,1`: exatamente `{5,9 ; 6,0 ; 6,1}`. *(Se considerássemos ambos os limites `5,9` e `6,0`, seriam `{5,8; 5,9; 6,0; 6,1}`, mas a pergunta pediu especificamente apenas o limite inferior da aprovação: `6,0`)*. |
| **11** | **B** | Na redução de tabelas de decisão (CTFL 4.0.1 / Lee Copeland), combinações logicamente impossíveis (como média $\ge 6,0$ e simultaneamente $< 4,0$) são eliminadas porque nunca podem ocorrer na realidade. |
| **12** | **B** | Pela regra `RF-01`, o login bem-sucedido antes da 3ª falha **zera o contador**. Assim, após 2 erros e 1 acerto (com posterior logout), o próximo erro leva ao estado `S1: Tentativa Falha 1`, e não ao bloqueio. |
| **13** | **C** | Antecipar erros típicos da tecnologia ou do domínio (como arredondamento de ponto flutuante, divisão por zero ou vírgula vs. ponto) com base na experiência do testador é a definição exata de **Suposição de Erro (*Error Guessing*)**. |
| **14** | **B** | No Selenium IDE, `verifyText` compara o texto do elemento e, em caso de falha, registra o erro no log **continuando** os comandos seguintes; já `assertText` **aborta** imediatamente o caso de teste ao falhar. |
| **15** | **C** | A **Matriz de Rastreabilidade (RTM)** liga bidirecionalmente cada requisito (`RF-03`) aos casos de teste e scripts associados, viabilizando a **análise de impacto** imediata quando um requisito é alterado. |

---

## 10. Referências e Fontes Consultadas

### Normas, Syllabi e Guias Oficiais (ISTQB, BSTQB, ISO, IEEE)
1. **ISTQB — International Software Testing Qualifications Board (CTFL v4.0 / v4.0.1 Official Page & Downloads):**  
   https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/
2. **ISTQB — Portal Oficial:**  
   https://istqb.org
3. **ISTQB — Glossário Oficial de Termos de Teste (com suporte ao Português do Brasil):**  
   https://glossary.istqb.org/
4. **BSTQB — Brazilian Software Testing Qualifications Board (Portal Principal):**  
   https://bstqb.qa/
5. **BSTQB Online — Exames, Syllabus em Português e Materiais de Apoio (BVA, Pirâmide de Testes):**  
   https://bstqb.online/
6. **ISO/IEC/IEEE 29119-3:2021 — Software and systems engineering — Software testing — Part 3: Test documentation:**  
   https://www.iso.org/standard/79429.html
7. **ISO/IEC/IEEE 29119-4:2021 — Software and systems engineering — Software testing — Part 4: Test techniques:**  
   https://www.iso.org/standard/79430.html
8. **IEEE Standards Association — IEEE Std 829-2008 (Software and System Test Documentation — Superseded):**  
   https://standards.ieee.org/ieee/829/3855/
9. **IEEE Standards Association — IEEE/ISO/IEC 29119-3-2021:**  
   https://standards.ieee.org/ieee/29119_3/7456/

### Ambientes de Teste, Arquitetura, Dados e Automação Visual
10. **Selenium IDE — Documentação Oficial:**  
    https://www.selenium.dev/selenium-ide/
11. **Selenium IDE — Referência da API de Comandos (`open`, `type`, `click`, `assertText`, `verifyText`):**  
    https://www.selenium.dev/selenium-ide/docs/api/commands
12. **The Twelve-Factor App (Visão Geral):**  
    https://12factor.net/
13. **The Twelve-Factor App — III. Config (Armazenamento de configuração no ambiente):**  
    https://12factor.net/config
14. **The Twelve-Factor App — IV. Backing services (Serviços de apoio como recursos anexados):**  
    https://12factor.net/backing-services
15. **The Twelve-Factor App — X. Dev/prod parity (Paridade entre desenvolvimento e produção):**  
    https://12factor.net/dev-prod-parity
16. **Martin Fowler — Deployment Pipeline:**  
    https://martinfowler.com/bliki/DeploymentPipeline.html
17. **Martin Fowler — Blue-Green Deployment:**  
    https://martinfowler.com/bliki/BlueGreenDeployment.html
18. **Martin Fowler — The Practical Test Pyramid:**  
    https://martinfowler.com/articles/practical-test-pyramid.html
19. **Google Testing Blog — Hermetic Servers:**  
    https://testing.googleblog.com/2012/10/hermetic-servers.html
20. **Google Testing Blog — Flaky Tests at Google and How We Mitigate Them:**  
    https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
21. **Google Testing Blog — Where do our flaky tests come from?:**  
    https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html
22. **Google Testing Blog — Test Flakiness — One of the main challenges of automated testing:**  
    https://testing.googleblog.com/2020/12/test-flakiness-one-of-the-main-challenges-of-automated-testing.html
23. **Microsoft Learn — Environments (Cloud Adoption Framework):**  
    https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/environments
24. **Microsoft Learn — Architecture strategies for testing (Azure Well-Architected Framework):**  
    https://learn.microsoft.com/en-us/azure/well-architected/resiliency/testing-strategy
25. **Brasil — Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018, Arts. 5º, 6º, 12 e 13):**  
    https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm

### Referências Bibliográficas Clássicas
* **MYERS, Glenford J.; SANDLER, Corey; BADGETT, Tom.** *The Art of Software Testing*. 3rd ed. Hoboken, NJ: John Wiley & Sons. (Capítulo 2: *The Psychology and Economics of Software Testing*).
* **COPELAND, Lee.** *A Practitioner's Guide to Software Test Design*. Norwood, MA: Artech House, 2004. ISBN 978-1580537919. (Capítulos 3, 4, 5 e 7: *Equivalence Class Testing*, *Boundary Value Testing*, *Decision Table Testing* e *State-Transition Testing*).
