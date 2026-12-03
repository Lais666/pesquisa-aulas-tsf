# Análise de Risco e Plano de Teste em Engenharia de Software

**Público-alvo:** Alunos do Curso Técnico em Desenvolvimento de Sistemas (SENAI) — Unidade Curricular de Teste de Sistemas  
**Referências Principais:** ISTQB CTFL v4.0 / v4.0.1 (Capítulo 5), Glossário ISTQB, BSTQB, ISO/IEC/IEEE 29119-2 e 29119-3, IEEE Std 829-2008, NIST, relatórios oficiais de incidentes (SEC, FCA/PRA, ESA, HHS OIG, CrowdStrike/Microsoft) e práticas ágeis (*One-Page Test Plan* / *10-Minute Test Plan*).

---

## Sumário

1. [Por que Planejar Testes e Analisar Riscos? (O Cenário Real)](#1-por-que-planejar-testes-e-analisar-riscos-o-cenário-real)
2. [O que é Risco em Teste de Software](#2-o-que-é-risco-em-teste-de-software)
3. [Riscos de Produto x Riscos de Projeto](#3-riscos-de-produto-x-riscos-de-projeto)
4. [Ciclo de Gerenciamento de Riscos em Testes (ISTQB CTFL 4.0 / 4.0.1)](#4-ciclo-de-gerenciamento-de-riscos-em-testes-istqb-ctfl-40--401)
5. [Matrizes de Risco (3×3 e 5×5) e FMEA Aplicada a Software](#5-matrizes-de-risco-3x3-e-5x5-e-fmea-aplicada-a-software)
6. [Como o Risco Define Prioridade, Profundidade e Técnicas de Teste](#6-como-o-risco-define-prioridade-profundidade-e-técnicas-de-teste)
7. [Normas e Modelos de Plano de Teste: Do Tradicional ao Ágil](#7-normas-e-modelos-de-plano-de-teste-do-tradicional-ao-ágil)
8. [Seções Essenciais de um Plano de Teste (Visão Didática e Técnica)](#8-seções-essenciais-de-um-plano-de-teste-visão-didática-e-técnica)
9. [Exemplo Completo Preenchido: Plano de Teste para Sistema Escolar de Notas (com Selenium IDE)](#9-exemplo-completo-preenchido-plano-de-teste-para-sistema-escolar-de-notas-com-selenium-ide)
10. [Dicas Simples de Estimativa de Testes (CTFL 4.0 / 4.0.1)](#10-dicas-simples-de-estimativa-de-testes-ctfl-40--401)
11. [Erros Comuns ao Elaborar Planos de Teste](#11-erros-comuns-ao-elaborar-planos-de-teste)
12. [Casos Reais de Falhas por Falta de Planejamento e Análise de Risco](#12-casos-reais-de-falhas-por-falta-de-planejamento-e-análise-de-risco)
13. [Roteiro de Prática Guiada de 90 Minutos (Laboratório SENAI)](#13-roteiro-de-prática-guiada-de-90-minutos-laboratório-senai)
14. [Quiz de Revisão — 15 Perguntas de Múltipla Escolha com Gabarito Comentado](#14-quiz-de-revisão--15-perguntas-de-múltipla-escolha-com-gabarito-comentado)
15. [Fontes Consultadas e URLs Reais](#15-fontes-consultadas-e-urls-reais)

---

## 1. Por que Planejar Testes e Analisar Riscos? (O Cenário Real)

No início da formação técnica em Desenvolvimento de Sistemas, é comum pensar que "testar" significa apenas abrir a tela pronta, clicar em alguns botões e ver se nada quebrou. No mercado profissional, porém, tempo, dinheiro e pessoas são recursos limitados — e **testar tudo de forma exaustiva é impossível**, como já estabelecem os princípios clássicos de teste de software (ISTQB).

Sem planejamento e sem análise de risco:
- A equipe gasta horas testando telas secundárias (como a página "Sobre o Sistema") e deixa passar falhas críticas (como um erro de arredondamento no cálculo de notas ou uma brecha no login).
- Os testes são espremidos no fim do cronograma quando o desenvolvimento atrasa.
- Ninguém sabe responder com segurança: *"Já podemos colocar o sistema no ar?"*

Para dimensionar o impacto econômico da falta de qualidade em testes, o **NIST** (*National Institute of Standards and Technology*), no clássico estudo *Planning Report 02-3* (*The Economic Impacts of Inadequate Infrastructure for Software Testing*, 2002), estimou que a infraestrutura inadequada de testes custava à economia dos Estados Unidos entre **US$ 22,2 bilhões e US$ 59,5 bilhões por ano** — dos quais **US$ 22,2 bilhões** poderiam ser evitados com melhorias viáveis em métodos, ferramentas e infraestrutura de testes, sendo aproximadamente **64% (US$ 38,3 bilhões)** arcados pelos usuários finais e **36% (US$ 21,2 bilhões)** pelos desenvolvedores e fornecedores em retrabalho e depuração ([NIST](https://www.nist.gov/document/report02-3pdf)).

No contexto brasileiro de formação técnica, o plano de curso nacional do **SENAI** para o **Técnico em Desenvolvimento de Sistemas** (1.200 horas) prevê a unidade curricular de **Teste de Sistemas** (com carga horária típica de 60 horas), cujo objetivo é capacitar o estudante a planejar, executar e documentar rotinas de teste alinhadas à qualidade, segurança e integridade exigidas pelo mercado ([Portal da Indústria / SENAI](https://static.portaldaindustria.com.br/media/filer_public/53/07/53078ff2-63bf-4582-973b-8834b002eabf/041_plano_de_curso_-_tecnico_em_desenvolvimento_de_sistemas_-_1200h.pdf)).

---

## 2. O que é Risco em Teste de Software

De acordo com o **Glossário Oficial do ISTQB** (mantido e traduzido no Brasil pelo **BSTQB** — *Brazilian Software Testing Qualifications Board*), **risco** é definido como:

> *"Um evento potencial, perigo, ameaça ou situação cuja ocorrência causa um efeito adverso."* ([ISTQB Glossary](https://glossary.istqb.org/en_US/term/risk-based-testing/2); [BSTQB Syllabus CTFL 4.0](https://bstqb.online/files/syllabus_ctfl_4.0br.pdf))

Dois atributos determinam o **nível de risco** (*risk level*):
1. **Probabilidade (*Likelihood*):** A chance de o evento indesejado acontecer.
2. **Impacto (*Impact*):** A gravidade do prejuízo ou da consequência caso o evento realmente aconteça.

Em termos simples para a sala de aula:
- **Bug / Defeito** é um problema que *já existe* no código ou na documentação.
- **Risco** é a *possibilidade futura* de algo dar errado e causar dano ao usuário, ao negócio ou ao andamento do projeto.

O **Teste Baseado em Risco** (*Risk-Based Testing* — RBT) é, segundo o ISTQB, uma abordagem na qual o gerenciamento, a seleção, a priorização e a alocação de atividades e recursos de teste são guiados pela análise de risco ([ISTQB Glossary — Risk-Based Testing](https://glossary.istqb.org/en_US/term/risk-based-testing/2)). Em vez de tratar todas as telas e regras com o mesmo peso, usamos o risco como bússola para decidir **o que testar primeiro** e **quanto esforço investir em cada parte**.

---

## 3. Riscos de Produto x Riscos de Projeto

O **ISTQB CTFL v4.0 / v4.0.1** (Seção 5.2, *Gerenciamento de Riscos*) divide os riscos em duas grandes categorias, que têm responsáveis e formas de tratamento diferentes ([ISTQB CTFL 4.0](https://istqb.org/istqb-releases-certified-tester-foundation-level-v4-0-ctfl/); [BSTQB Syllabus CTFL 4.0](https://bstqb.online/files/syllabus_ctfl_4.0br.pdf); [ASTQB 5.2](https://astqb.org/5-2-risk-management/)):

### 3.1 Riscos de Produto (*Product Risks*)
São riscos ligados diretamente às **características de qualidade do software** (objeto de teste) — ou seja, a possibilidade de o sistema falhar em atender às necessidades dos usuários, clientes ou requisitos técnicos ([ISTQB Glossary — Product Risk](https://glossary.istqb.org/en_US/term/product-risk)).

- **Exemplos no mercado:**
  - Sistema bancário exibe saldo de outro cliente após migração de banco de dados.
  - E-commerce cobra duas vezes o cartão quando o gateway demora para responder.
  - Portal público cai quando 250 mil usuários acessam simultaneamente.
- **Exemplos em um Sistema Escolar de Notas:**
  - Cálculo de média aritmética ou ponderada arredonda errado e aprova/reprova o aluno indevidamente.
  - Um aluno consegue visualizar ou editar notas de outro aluno manipulando o ID na URL (falha de autorização).
  - Boletim em PDF corta disciplinas quando o aluno cursa mais de 10 matérias.

> **Como são tratados?** Principalmente por meio do **Teste Baseado em Risco** (testes mais profundos, automatizados, revisão antecipada de requisitos/código).

### 3.2 Riscos de Projeto (*Project Risks*)
São riscos relacionados ao **gerenciamento, controle, pessoas, prazos, orçamento e infraestrutura** do projeto de desenvolvimento e teste. Eles afetam a *capacidade da equipe de entregar* no prazo e com os recursos previstos ([Trusted Institute — Project vs Product Risks](https://trustedinstitute.com/concept/istqb-ctfl/managing-test-activities/project-risks-product-risks/)).

- **Exemplos no mercado:**
  - Atraso na entrega do ambiente de homologação ou do banco de dados de testes.
  - Rotatividade da equipe (saída de um desenvolvedor ou QA sênior no meio da sprint).
  - Dependência de uma API de terceiros que ainda não foi disponibilizada para testes.
  - Mudanças frequentes de requisitos sem reajuste de prazo.
- **Exemplos no projeto da turma (SENAI):**
  - O servidor local da escola ou o banco MySQL fica fora do ar durante a semana de testes.
  - O módulo de login atrasa 3 dias, comprimindo o tempo de teste do módulo de boletim.
  - A equipe não tem massa de dados realista (alunos com notas limítrofes, faltas, recuperação).

> **Como são tratados?** Por ações de **gestão e contingência** no Plano de Teste (ex.: preparar dados simulados/mocks, negociar escopo, antecipar preparação do ambiente, treinar a equipe antes da sprint).

### Quadro Comparativo Rápido

| Critério | Risco de Produto | Risco de Projeto |
| :--- | :--- | :--- |
| **O que afeta?** | A qualidade, segurança, desempenho ou funcionamento do software | O prazo, o custo, o escopo ou a capacidade da equipe entregar |
| **Quem sente primeiro?** | Usuário final, cliente, negócio | Equipe de TI, gestão, cronograma |
| **Exemplo típico** | Fórmula de cálculo de média incorreta | Ambiente de testes indisponível por 2 dias |
| **Principal resposta** | Priorizar testes, aumentar profundidade e cobertura técnica | Plano de contingência, realocação, mocks, ajuste de cronograma |

---

## 4. Ciclo de Gerenciamento de Riscos em Testes (ISTQB CTFL 4.0 / 4.0.1)

No **Syllabus CTFL v4.0** (e na errata oficial **v4.0.1**, publicada em setembro de 2024 sem alterações estruturais no Capítulo 5), a Seção 5.2 organiza o gerenciamento de riscos em **quatro atividades contínuas** ([BSTQB Syllabus CTFL 4.0](https://bstqb.online/files/syllabus_ctfl_4.0br.pdf); [ASTQB 5.2](https://astqb.org/5-2-risk-management/)):

```
┌─────────────────────────┐     ┌─────────────────────────┐
│ 1. Identificação        │ ──► │ 2. Análise / Avaliação  │
│    de Riscos            │     │    (Prob. x Impacto)    │
└─────────────────────────┘     └─────────────────────────┘
            ▲                                 │
            │                                 ▼
┌─────────────────────────┐     ┌─────────────────────────┐
│ 4. Monitoramento        │ ◄── │ 3. Mitigação /          │
│    de Riscos            │     │    Resposta ao Risco    │
└─────────────────────────┘     └─────────────────────────┘
```

1. **Identificação de Riscos (*Risk Identification*):**
   - Reunir desenvolvedores, analistas, testadores e *Product Owner* (ou professor/cliente) para listar o que pode dar errado.
   - Técnicas úteis para alunos: *brainstorming* por funcionalidade, revisão de requisitos/histórias de usuário, análise de histórico de bugs anteriores e checklists de qualidade (funcionalidade, segurança, desempenho, usabilidade).
2. **Avaliação / Análise de Riscos (*Risk Assessment*):**
   - Classificar cada risco quanto à **Probabilidade** de ocorrer (complexidade técnica, código novo, pressa, falta de experiência da equipe) e ao **Impacto** caso ocorra (prejuízo financeiro, perda de dados, falha legal/acadêmica, bloqueio do usuário).
   - Calcular o **Nível de Risco** usando matriz 3×3, matriz 5×5 ou FMEA.
3. **Mitigação de Riscos (*Risk Mitigation*):**
   - Definir ações concretas para reduzir a probabilidade e/ou o impacto.
   - Em testes de produto: executar testes mais rigorosos, aplicar *shift-left* (revisar requisitos e fazer testes unitários antes), automatizar regressão crítica.
   - Além do teste: treinar desenvolvedores, usar validação dupla no backend, criar ambiente espelho.
4. **Monitoramento de Riscos (*Risk Monitoring*):**
   - Acompanhar os riscos durante todo o ciclo: riscos antigos perderam força após os testes? Novos riscos surgiram após uma mudança de regra ou novo bug encontrado? O plano de teste deve ser ajustado continuamente.

---

## 5. Matrizes de Risco (3×3 e 5×5) e FMEA Aplicada a Software

### 5.1 Matriz de Risco 3×3 (Ágil / Turmas e Sprints Curtas)
A matriz **3×3** usa escalas simples (1 = Baixo, 2 = Médio, 3 = Alto) para **Probabilidade** e **Impacto**, gerando pontuações de **1 a 9**. É excelente para *planning* rápido em equipes ágeis e projetos escolares, pois evita discussões longas sobre "nota 3 ou 4" ([B2B Network — RBT](https://b2bnetwork.ai/en/knowledge/risk-based-testing)).

| Probabilidade \ Impacto | 1 — Baixo | 2 — Médio | 3 — Alto |
| :--- | :---: | :---: | :---: |
| **3 — Alta** | 3 (Médio) | 6 (Alto) | **9 (Crítico)** |
| **2 — Média** | 2 (Baixo) | 4 (Médio) | 6 (Alto) |
| **1 — Baixa** | 1 (Baixo) | 2 (Baixo) | 3 (Médio) |

**Interpretação prática:**
- **6 a 9 (Alto / Crítico):** Testar primeiro, cobertura rigorosa, automação prioritária e critério de saída rígido (zero defeitos críticos abertos).
- **3 a 4 (Médio):** Testar após os itens críticos, cobertura padrão com particionamento e cenários principais.
- **1 a 2 (Baixo):** Teste exploratório rápido ou verificação básica (*smoke/sanity*); se faltar tempo, é o primeiro candidato a ser reduzido com aprovação explícita dos envolvidos.

### 5.2 Matriz de Risco 5×5 (Sistemas Médios, Corporativos e Críticos)
A matriz **5×5** adota escalas de **1 a 5** para Probabilidade e Impacto (25 células, pontuação de **1 a 25**), oferecendo maior granularidade para separar riscos moderados de riscos críticos ([GeeksforGeeks — RBT & FMEA](https://www.geeksforgeeks.org/software-testing/risk-based-testing-and-failure-mode-and-effects-analysis/)).

- **Escala de Probabilidade (P):** `1` Muito Improvável | `2` Improvável | `3` Possível | `4` Provável | `5` Muito Provável
- **Escala de Impacto (I):** `1` Insignificante | `2` Menor | `3` Moderado | `4` Grave | `5` Catastrófico

| P \ I | 1 (Insignif.) | 2 (Menor) | 3 (Moderado) | 4 (Grave) | 5 (Catastrófico) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **5** | 5 (Médio) | 10 (Alto) | 15 (Alto) | **20 (Crítico)** | **25 (Crítico)** |
| **4** | 4 (Baixo) | 8 (Médio) | 12 (Alto) | **16 (Crítico)** | **20 (Crítico)** |
| **3** | 3 (Baixo) | 6 (Médio) | 9 (Médio) | 12 (Alto) | 15 (Alto) |
| **2** | 2 (Baixo) | 4 (Baixo) | 6 (Médio) | 8 (Médio) | 10 (Alto) |
| **1** | 1 (Baixo) | 2 (Baixo) | 3 (Baixo) | 4 (Baixo) | 5 (Médio) |

### 5.3 FMEA Aplicada a Software (*Failure Mode and Effects Analysis*)
A **FMEA** (Análise de Modos de Falha e Efeitos), originária da engenharia de confiabilidade, é aplicada ao software para analisar **como** um módulo pode falhar, **quais os efeitos**, **quais as causas** e **se os testes atuais conseguem detectar a falha antes do usuário** ([GeeksforGeeks — RBT & FMEA](https://www.geeksforgeeks.org/software-testing/risk-based-testing-and-failure-mode-and-effects-analysis/)).

Na FMEA tradicional, calcula-se o **RPN (*Risk Priority Number*)** multiplicando três fatores avaliados de **1 a 10**:

$$\text{RPN} = \text{Severidade (S)} \times \text{Ocorrência (O)} \times \text{Detecção (D)}$$

- **Severidade ($S$):** Gravidade do efeito para o usuário/negócio (1 = trivial; 10 = catastrófico / perda de dados / falha de segurança).
- **Ocorrência ($O$):** Frequência esperada da causa da falha (1 = raríssima; 10 = muito frequente).
- **Detecção ($D$):** Dificuldade de os controles/testes atuais detectarem o erro *antes* da produção (**atenção:** `1` = quase certo que o teste pega; `10` = quase impossível de detectar antes do lançamento!).

#### Exemplo Prático de FMEA no Sistema Escolar de Notas

| Módulo / Etapa | Modo de Falha | Efeito no Usuário / Escola | $S$ | Causa Provável | $O$ | Controle Atual | $D$ | **RPN** ($S\times O\times D$) | Ação Recomendada |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **Cálculo de Média** | Arredondamento ou peso errado na média final | Aluno reprovado ou aprovado indevidamente no boletim | 9 | Divisão inteira ou fórmula sem parênteses | 5 | Revisão manual rápida | 6 | **270** | Aplicar Análise de Valor Limite + testes unitários e automatizados no Selenium IDE |
| **Login / Sessão** | Acesso à rota `/boletim?alunoId=2` sem validar perfil | Aluno vê ou altera notas de colegas (LGPD) | 10 | Falta de validação de autorização no backend | 4 | Nenhum teste de autorização | 8 | **320** | Testar troca de ID/sessão (teste de segurança funcional) e corrigir controle de acesso |
| **Cadastro de Alunos** | Aceita CPF inválido ou matrícula duplicada | Dois registros para o mesmo aluno geram notas divididas | 7 | Validação apenas no HTML (front-end) | 5 | Teste manual apenas no caminho feliz | 5 | **175** | Testar envio direto/negativo, máscara e regra de unicidade no banco |
| **Exportação Boletim** | Logo da escola desalinhada no rodapé do boletim | Problema puramente visual sem perda de informação | 2 | CSS sem largura fixa para impressão | 4 | Inspeção visual | 3 | **24** | Baixa prioridade; corrigir se sobrar tempo |

---

## 6. Como o Risco Define Prioridade, Profundidade e Técnicas de Teste

De acordo com o ISTQB (CTFL 4.0 e nível avançado), a análise de risco não serve apenas para "preencher uma tabela": ela controla diretamente **três decisões práticas** no Plano de Teste ([B2B Network — RBT](https://b2bnetwork.ai/en/knowledge/risk-based-testing); [ISTQB CTFL 4.0](https://istqb.org/istqb-releases-certified-tester-foundation-level-v4-0-ctfl/)):

1. **O que testar primeiro (Priorização):**
   - Se o ciclo de testes durar apenas 3 dias (ou 90 minutos em aula), os casos de teste ligados aos riscos **Críticos/Altos** são executados logo no início (*Day 1*). Assim, os defeitos mais graves são descobertos cedo, quando ainda há tempo de corrigi-los.
2. **Com que profundidade testar (Cobertura e Rigor):**
   - **Risco Alto/Crítico:** Exige cobertura rigorosa (caminhos válidos, inválidos, valores limites, combinações de regras, automação de regressão e reteste rigoroso).
   - **Risco Médio:** Cobre fluxos principais e principais exceções.
   - **Risco Baixo:** Cobertura enxuta (teste de sanidade ou sessão exploratória curta).
3. **Com que técnicas testar (Seleção de Técnicas):**
   - **Risco Alto / Regras de Negócio Complexas:** Técnicas formais de **caixa-preta** e **caixa-branca**:
     - *Particionamento em Equivalência* e *Análise de Valor Limite* (ex.: notas `0.0`, `5.9`, `6.0`, `10.0`, `-0.1`, `10.1`).
     - *Tabela de Decisão* (ex.: combinação de média + frequência para definir `Aprovado`, `Recuperação` ou `Reprovado`).
     - *Teste de Transição de Estados* (ex.: ciclo de vida do usuário/sessão: deslogado → logado → bloqueado após 3 tentativas → desbloqueado).
     - *Cobertura de Instrução e Desvio/Decisão* (caixa-branca) para funções críticas de cálculo.
   - **Risco Médio a Baixo:** Técnicas baseadas na experiência e leves:
     - *Suposição de Erros (Error Guessing)*.
     - *Teste Baseado em Checklist* e *Teste Exploratório* com *timebox* definido.

---

## 7. Normas e Modelos de Plano de Teste: Do Tradicional ao Ágil

### 7.1 IEEE Std 829-2008 (Estrutura Clássica/Histórica)
A norma **IEEE 829-2008** (*Standard for Software and System Test Documentation*) foi durante décadas a principal referência para documentação de testes e **ainda é amplamente citada em cursos técnicos (como o SENAI), faculdades e editais de concursos**. Ela diferenciava o **Master Test Plan (MTP)** (visão geral de vários níveis) do **Level Test Plan (LTP)** (focado em um nível, como Teste de Sistema) e propunha **16 seções clássicas** ([ICDST — IEEE 829 PDF](https://dl.icdst.org/pdfs/files3/729e5abcef3748912096536550f28bb1.pdf); [Testriq — Test Plan Template](https://www.testriq.com/test-plan-template)):

1. Identificador do Plano de Teste (*Test Plan Identifier*)
2. Referências (*References*)
3. Introdução (*Introduction*)
4. Itens de Teste (*Test Items*)
5. Funcionalidades a Serem Testadas (*Features to Be Tested*)
6. Funcionalidades Não Testadas (*Features Not to Be Tested*)
7. Abordagem (*Approach*)
8. Critérios de Aprovação/Falha do Item (*Item Pass/Fail Criteria*)
9. Critérios de Suspensão e Requisitos de Retomada (*Suspension Criteria and Resumption Requirements*)
10. Entregáveis de Teste (*Test Deliverables*)
11. Tarefas Restantes de Teste (*Remaining Test Tasks*)
12. Necessidades de Ambiente (*Environmental Needs*)
13. Necessidades de Pessoal e Treinamento (*Staffing and Training Needs*)
14. Responsabilidades (*Responsibilities*)
15. Cronograma (*Schedule*) — com Riscos e Contingências (*Risks and Contingencies*)
16. Aprovações (*Approvals*)

### 7.2 ISO/IEC/IEEE 29119-2 e 29119-3 (Padrão Internacional Vigente)
A série **ISO/IEC/IEEE 29119**, desenvolvida conjuntamente por ISO, IEC e IEEE, substituiu oficialmente normas anteriores como a IEEE 829, padronizando processos e documentos de teste para qualquer ciclo de vida (Cascata, Ágil ou DevOps) ([IEEE 29119-2](https://standards.ieee.org/ieee/29119-2/7498/); [IEEE TOC 29119](https://standards.ieee.org/wp-content/uploads/import/documents/tocs/ISO_IEC_IEEE_29119.pdf); [Stuart Reid — ISO 29119](https://www.stureid.info/wp-content/uploads/2015/08/ISO-29119-The-New-International-Software-Testing-Standards.pdf); [Vinícius Pessoni — ISO 29119](https://viniciuspessoni.com/norma-isoiecieee-29119-software-testing-the-international-standard-for-software-testing/)).

- **ISO/IEC/IEEE 29119-2 (Processos de Teste):** Organiza os testes em três camadas:
  1. *Processos Organizacionais de Teste* (política e estratégia organizacional de testes).
  2. *Processos de Gerenciamento de Teste* (**Planejamento de Testes**, Monitoramento e Controle, Conclusão de Testes).
  3. *Processos Dinâmicos de Teste* (Projeto e Implementação, Configuração de Ambiente/Dados, Execução e Registro de Incidentes).
  O **Processo de Planejamento de Testes** da Parte 2 exige compreender o contexto, **identificar e analisar riscos**, definir a estratégia, estimar esforço, montar o cronograma e obter aprovação.

- **ISO/IEC/IEEE 29119-3 (Documentação de Teste):** Fornece modelos (*templates*) mapeados aos processos da Parte 2. Um **Plano de Teste** alinhado à 29119-3 estrutura-se em torno de ([DeviQA — Test Plan Guide](https://www.deviqa.com/blog/what-is-a-test-plan-a-detailed-guide-to-writing-a-software-test-plan-from-scratch/); [Stuart Reid — ISO 29119](https://www.stureid.info/wp-content/uploads/2015/08/ISO-29119-The-New-International-Software-Testing-Standards.pdf)):
  - Controle do documento e introdução;
  - Contexto do teste (itens sob teste, funcionalidades em escopo e fora de escopo);
  - Premissas e restrições;
  - Partes interessadas (*stakeholders*) e comunicação;
  - **Registro de Riscos / Teste Baseado em Risco** (riscos de produto e projeto + mitigações);
  - Estratégia de teste para o projeto/release (níveis, tipos, técnicas, automação);
  - Atividades e estimativas;
  - Equipe, papéis e cronograma/marcos;
  - Critérios de entrada, saída, suspensão e retomada;
  - Requisitos de ambiente e massa de dados;
  - Limitações conhecidas e aprovações.

### 7.3 O Plano de Teste Ágil: *One-Page Test Plan* e *10-Minute Test Plan*
Em times ágeis modernos, planos de 40 páginas costumam virar **"documentos mortos"** — ninguém lê e ninguém atualiza quando a sprint muda ([Google Testing Blog — 10-Minute Test Plan](https://testing.googleblog.com/2011/09/10-minute-test-plan.html); [Ministry of Testing — The One Page Test Plan](https://www.ministryoftesting.com/insights/the-one-page-test-plan)).

- **10-Minute Test Plan (James Whittaker, Google Testing Blog):** Propõe restringir o tempo de criação inicial para forçar foco no essencial usando o modelo **ACC** (*Attributes* = adjetivos de qualidade como rápido/seguro; *Components* = módulos/substantivos; *Capabilities* = verbos/ações do usuário).
- **One-Page Test Plan (Claire Reckless / Ministry of Testing):** Comprime o plano em **uma única página** (ou tela no Confluence/Notion/Markdown) contendo apenas o indispensável para alinhar QA, devs e Product Owner: objetivo, o que está dentro e fora de escopo, abordagem/tipos de teste, ambiente/ferramentas, **principais riscos + mitigações**, e responsáveis.

> **Qual usar no SENAI e no mercado?**  
> O aluno técnico deve conhecer a **estrutura completa** (base IEEE 829 / ISO 29119-3) para entender o papel de cada critério e saber adaptar para um **One-Page Test Plan** ágil no dia a dia de startups e squads.

---

## 8. Seções Essenciais de um Plano de Teste (Visão Didática e Técnica)

| Seção | Pergunta que Responde | O que deve conter |
| :--- | :--- | :--- |
| **1. Identificação e Objetivo** | *Qual é este documento e para que serve?* | Código, versão, autor, data, sistema alvo e objetivo do ciclo. |
| **2. Escopo e Itens de Teste** | *O que será testado?* | Módulos, versões/builds, requisitos e histórias de usuário incluídas. |
| **3. Fora de Escopo** | *O que NÃO será testado agora?* | Exclusões explícitas com justificativa (ex.: teste de carga, app mobile, legado). Evita falsas expectativas. |
| **4. Abordagem / Estratégia** | *Como vamos testar?* | Níveis (unidade, integração, sistema, aceitação), tipos (funcional, segurança, usabilidade), técnicas e ferramentas (manual x automatizado). |
| **5. Critérios de Entrada (*Entry*)** | *O que precisa estar pronto para começar?* | Build disponível, ambiente estável, massa de dados carregada, testes unitários passando. Equivalente ágil próximo ao *Definition of Ready (DoR)*. |
| **6. Critérios de Saída (*Exit*)** | *Quando sabemos que terminamos?* | Cobertura atingida (ex.: 100% dos testes de risco alto executados), taxa de aprovação, zero defeitos críticos/bloqueadores abertos. Conecta-se à *Definition of Done (DoD)*. |
| **7. Suspensão e Retomada** | *Quando pausar e quando voltar?* | Condições de parada (ex.: falha no login impede 100% dos fluxos; servidor caiu) e condição de retorno (ex.: correção aplicada + *Smoke Test* aprovado). |
| **8. Ambiente e Massa de Dados** | *Onde e com quais dados vamos testar?* | URL/servidor, SGBD, navegadores, resolução, ferramenta (ex.: Selenium IDE), usuários e registros fictícios (LGPD: nunca usar dados reais sem anonimização). |
| **9. Papéis e Responsabilidades** | *Quem faz o quê?* | Matriz simples indicando quem planeja, cria dados, automatiza, executa, corrige e aprova. |
| **10. Cronograma e Estimativa** | *Quanto tempo leva e quando ocorre?* | Datas/janelas das etapas (planejamento, criação, execução, regressão, relatório) e esforço estimado. |
| **11. Entregáveis (*Deliverables*)** | *Quais arquivos serão gerados?* | Plano de Teste, suíte `.side` (Selenium IDE), planilha/casos de teste, relatórios de defeito e Relatório Final de Teste. |
| **12. Riscos e Contingência** | *O que pode dar errado e qual o plano B?* | Riscos de produto e projeto priorizados, mitigação preventiva e ação de contingência. |
| **13. Aprovação** | *Quem valida o acordo?* | Assinatura/aceite formal (ou registro em ata/ticket) do PO, Tech Lead/Professor e QA Lead. |

---

## 9. Exemplo Completo Preenchido: Plano de Teste para Sistema Escolar de Notas (com Selenium IDE)

Abaixo está um **modelo completo e realista**, pronto para servir de referência em projetos do SENAI.

---

### PLANO DE TESTE DE SISTEMA — `PT-SIGEN-2026-v1.0`

**Sistema Sob Teste:** SIGEN Web (Sistema Integrado de Gestão Escolar e Notas) — Release `v1.2.0`  
**Responsável pelo Plano:** Equipe de QA — Turma Técnico em Desenvolvimento de Sistemas  
**Data:** 03/12/2026 | **Ferramenta Principal de Automação Visual:** Selenium IDE ([selenium.dev/selenium-ide](https://www.selenium.dev/selenium-ide/))

#### 1. Objetivo e Contexto
Validar funcionalmente a versão `v1.2.0` do sistema web **SIGEN**, garantindo a confiabilidade dos fluxos críticos de **autenticação (login)**, **cadastro de alunos**, **lançamento e cálculo de média** e **emissão/consulta do boletim escolar** antes da liberação para uso piloto na secretaria e pelos professores.

#### 2. Itens de Teste e Escopo (O que SERÁ testado)
1. **Módulo `AUTH-01` — Login e Controle de Sessão:** Autenticação de perfis (Secretaria, Professor, Aluno), mensagens de erro para credenciais inválidas, bloqueio temporário após tentativas falhas e redirecionamento por perfil.
2. **Módulo `CAD-02` — Cadastro de Alunos:** Inclusão, edição, busca e validação de campos obrigatórios (nome, matrícula única, CPF válido, data de nascimento, turma).
3. **Módulo `NOTA-03` — Lançamento e Cálculo de Média:** Lançamento de notas bimestrais (`N1, N2, N3, N4` no intervalo `0,0` a `10,0`), cálculo da média ponderada/aritmética, aplicação de arredondamento oficial e definição automática de situação (`Aprovado >= 6,0`, `Recuperação >= 4,0 e < 6,0`, `Reprovado < 4,0`).
4. **Módulo `BOL-04` — Consulta e Geração de Boletim:** Exibição consolidada de notas, médias, faltas e situação final por aluno e período letivo.

#### 3. Fora de Escopo (O que NÃO será testado neste ciclo)
- **Testes de Carga/Estresse** (ex.: 5.000 acessos simultâneos) — serão planejados em ciclo dedicado com JMeter/k6 após estabilização funcional.
- **Compatibilidade com navegadores descontinuados** (Internet Explorer) e aplicativo mobile nativo (ainda não desenvolvido).
- **Módulo financeiro/mensalidades** (não faz parte da release `v1.2.0`).

#### 4. Análise de Riscos do Produto e Priorização (Matriz 3×3)

| ID | Risco de Produto | P | I | Nível (`P×I`) | Prioridade | Profundidade e Técnicas Aplicadas |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **RP-01** | Cálculo de média ou situação final incorreto (ex.: `5,95` arredondado errado ou aluno com `6,0` marcado como recuperação) | 3 | 3 | **9 (Crítico)** | **P1 — Testar Primeiro** | **Alta profundidade:** Análise de Valor Limite (`-0.1`, `0.0`, `3.9`, `4.0`, `5.9`, `6.0`, `10.0`, `10.1`), Tabela de Decisão e suíte automatizada no **Selenium IDE** com `assert text`. |
| **RP-02** | Falha de autenticação/autorização (aluno acessando notas de colega ou login aceitando senha vazia/SQL Injection simples) | 2 | 3 | **6 (Alto)** | **P1 — Testar Primeiro** | **Alta profundidade:** Particionamento em Equivalência, Transição de Estados da sessão, testes negativos e verificação de acesso direto por URL no **Selenium IDE**. |
| **RP-03** | Cadastro de aluno duplicado (mesmo CPF/matrícula) ou aceitação de campos inválidos gerando erro no boletim | 2 | 2 | **4 (Médio)** | **P2 — Testar em Seguida** | **Média profundidade:** Particionamento em Equivalência (CPF válido/inválido, campos vazios/extremos) + gravação e playback no **Selenium IDE**. |
| **RP-04** | Layout do boletim desalinhado em telas menores ou com nomes muito longos | 2 | 1 | **2 (Baixo)** | **P3 — Testar por Último** | **Baixa profundidade:** Teste exploratório rápido de usabilidade e responsividade (DevTools). |

#### 5. Abordagem e Estratégia de Teste
- **Níveis de Teste:** Assumem-se testes de unidade concluídos pelos devs; o foco deste plano é **Teste de Sistema** (caixa-preta funcional ponta a ponta) e **Teste de Aceitação** (validação das regras escolares).
- **Automação Visual com Selenium IDE:**
  - Gravação dos fluxos críticos (`Login`, `Cadastro`, `Lançamento de Notas`, `Conferência de Boletim`) em projeto único `SIGEN_Regressao.side`.
  - Uso de seletores resilientes (múltiplos localizadores capturados pelo Selenium IDE, priorizando `id` ou `data-testid`).
  - Substituição de cliques cegos por **asserções explícitas**: `assert text` (para conferir a média calculada e o status `Aprovado`/`Reprovado`, parando em caso de falha), `verify text` (para checagens secundárias sem abortar) e `assert element present` (para confirmar elementos do boletim).
  - Reuso de fluxo de login com o comando `run` chamando o caso `CT00_Login_Professor` dentro dos demais testes, e uso de variáveis (`store` / `store text`) ou laços (`times` / `if` / `end`) quando necessário validar múltiplos alunos ([Selenium IDE Control Flow](https://www.selenium.dev/selenium-ide/docs/en/introduction/control-flow)).
- **Testes Manuais Complementares:** Testes exploratórios com *timebox* de 30 minutos focados em usabilidade, mensagens de erro amigáveis e quebra de layout no boletim.

#### 6. Critérios de Entrada, Saída, Suspensão e Retomada
- **Critérios de Entrada (*Entry Criteria*):**
  1. Código da versão `v1.2.0` implantado no ambiente de homologação (`http://localhost:3000` ou servidor da turma).
  2. Banco de dados populado com massa de teste inicial (1 usuário Secretaria, 2 Professores, 5 Alunos fictícios e 3 Disciplinas).
  3. Testes unitários da camada de cálculo de média aprovados pela equipe de desenvolvimento.
  4. Extensão **Selenium IDE** instalada no Chrome/Firefox da estação de testes.
- **Critérios de Saída (*Exit Criteria*):**
  1. **100%** dos casos de teste de prioridade **P1** (Login/Autorização e Cálculo de Média/Boletim) executados e aprovados.
  2. Pelo menos **95%** dos casos de teste **P2** executados e aprovados.
  3. **Zero** defeitos de severidade **Crítica** ou **Alta** em aberto.
  4. Suíte `SIGEN_Regressao.side` executando sem falhas intermitentes (*flaky*) e Relatório Final de Teste entregue.
- **Critérios de Suspensão (*Suspension Criteria*):**
  - Os testes serão imediatamente suspensos se: (a) a tela de login falhar impedindo o acesso de todos os perfis; (b) o servidor ou banco de dados ficar indisponível por mais de 20 minutos; ou (c) houver mais de 3 defeitos bloqueadores impedindo o fluxo principal.
- **Requisitos de Retomada (*Resumption Requirements*):**
  - Os testes serão retomados somente após a equipe de desenvolvimento publicar nova *build* com a correção documentada e a execução do **Smoke Test** (login + abertura da página inicial + consulta de um aluno) obter 100% de sucesso.

#### 7. Ambiente de Teste e Massa de Dados
- **Aplicação:** SIGEN Web `v1.2.0` (Frontend HTML/CSS/JS + Backend API REST + Banco PostgreSQL/MySQL de homologação).
- **Estação de Trabalho:** Windows 10/11 ou Linux, navegador Google Chrome (versão atual) com extensão **Selenium IDE** (`v3.x/v4.x`), resolução mínima `1366×768`.
- **Massa de Dados Fictícia (sem dados pessoais reais — conformidade LGPD):**
  - Professor: `prof.ana@escola.teste` / senha de teste;
  - Alunos de teste para Análise de Valor Limite:
    - *Aluno Limite Reprovado:* notas `3.9, 3.9, 4.0, 3.8` → média esperada `3.9` (`Reprovado`);
    - *Aluno Limite Recuperação:* notas `4.0, 4.0, 4.0, 4.0` → média `4.0` (`Recuperação`);
    - *Aluno Limite Aprovado:* notas `6.0, 6.0, 6.0, 6.0` → média `6.0` (`Aprovado`);
    - *Aluno Limite Superior:* notas `10.0, 10.0, 10.0, 10.0` → média `10.0` (`Aprovado`).

#### 8. Papéis e Responsabilidades

| Papel | Responsável (Exemplo em Dupla/Trio) | Responsabilidades |
| :--- | :--- | :--- |
| **Líder de Teste / QA** | Aluno A | Elaborar plano de teste, matriz de risco, acompanhar critérios de entrada/saída e consolidar relatório final. |
| **Analista de Automação** | Aluno B | Gravar, parametrizar e depurar suíte `.side` no Selenium IDE com `assert`/`verify` e gerar evidências. |
| **Desenvolvedor de Apoio** | Aluno C | Garantir ambiente ativo, restaurar banco de dados de teste e corrigir defeitos críticos reportados. |
| **Aprovador / PO** | Instrutor SENAI | Validar regras de negócio (cálculo de média/boletim) e aprovar o plano e a liberação final. |

#### 9. Cronograma e Estimativa (Ciclo de 1 Semana / Sprint Escolar)

| Atividade | Esforço Estimado | Janela |
| :--- | :---: | :--- |
| Análise de riscos e redação do Plano de Teste | 2h | Dia 1 (Manhã) |
| Preparação de ambiente e massa de dados | 1h30 | Dia 1 (Tarde) |
| Gravação e asserções dos testes P1 e P2 no Selenium IDE | 3h | Dia 2 |
| Execução completa (automatizada + exploratória) e reporte de bugs | 2h30 | Dia 3 |
| Reteste após correções + regressão final + Relatório de Sumário | 2h | Dia 4 |
| **Total Estimado** | **11h** | — |

#### 10. Entregáveis
1. Este Plano de Teste (`PT-SIGEN-2026-v1.0.md`).
2. Matriz de Riscos e Casos de Teste Priorizados.
3. Projeto Selenium IDE (`SIGEN_Regressao.side`) versionado no Git.
4. Relatórios de Defeitos (Issues no GitHub/Jira/Trello com passos para reproduzir, print e severidade).
5. Relatório Final de Execução de Testes.

#### 11. Riscos de Projeto e Plano de Contingência

| ID | Risco de Projeto | Prob. | Impacto | Mitigação Preventiva | Plano de Contingência |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **RJ-01** | Quebra de seletores no Selenium IDE por alteração de classes CSS | Alta | Médio | Solicitar `id` ou `data-testid` fixos aos devs nos campos de login, nota e boletim | Utilizar seletores alternativos gravados pelo Selenium IDE ou XPath relativo estável |
| **RJ-02** | Atraso na entrega do módulo de Boletim pelos desenvolvedores | Média | Alto | Testar Login, Cadastro e Cálculo de Média de forma antecipada assim que disponíveis | Aplicar critérios de saída parciais para os módulos prontos e estender janela do boletim |
| **RJ-03** | Sujeira no banco de dados após múltiplos testes de cadastro | Alta | Baixo | Criar script SQL `reset_test_db.sql` antes da execução | Usar timestamp/sufixo dinâmico no nome/matrícula dos testes automatizados |

#### 12. Exemplo de Roteiro de Comandos no Selenium IDE (`CT03_Calculo_Media_Limite`)

| Passo | Comando (Selenium IDE) | Target (Alvo) | Value (Valor) | Objetivo |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `run` | `CT00_Login_Professor` | — | Reutilizar rotina de login do professor |
| 2 | `click` | `id=menu-lancar-notas` | — | Acessar tela de lançamento de notas |
| 3 | `select` | `id=select-aluno` | `label=Aluno Teste Limite` | Selecionar aluno da massa |
| 4 | `type` | `id=nota-b1` | `5.9` | Inserir nota 1 |
| 5 | `type` | `id=nota-b2` | `6.0` | Inserir nota 2 |
| 6 | `type` | `id=nota-b3` | `6.0` | Inserir nota 3 |
| 7 | `type` | `id=nota-b4` | `6.0` | Inserir nota 4 (média exata = `5.975`) |
| 8 | `click` | `id=btn-salvar-notas` | — | Salvar e disparar cálculo |
| 9 | `assert text` | `id=media-calculada` | `6.0` *(ou regra oficial)* | Validar arredondamento oficial da escola |
| 10 | `assert text` | `id=situacao-aluno` | `Aprovado` *(conforme regra)* | Garantir classificação correta no boletim |

#### 13. Aprovações

| Papel | Nome | Data | Status |
| :--- | :--- | :---: | :---: |
| Líder de QA | *(Nome do aluno)* | 03/12/2026 | Aprovado |
| Representante de Dev | *(Nome do aluno)* | 03/12/2026 | Aprovado |
| Product Owner / Instrutor | *(Nome do professor)* | 03/12/2026 | Aprovado |

---

## 10. Dicas Simples de Estimativa de Testes (CTFL 4.0 / 4.0.1)

O **ISTQB CTFL 4.0 / 4.0.1** (Seção 5.1.4, nível cognitivo K3 — saber aplicar) agrupa as técnicas de estimativa em duas famílias ([BSTQB Syllabus CTFL 4.0](https://bstqb.online/files/syllabus_ctfl_4.0br.pdf); [Cooltesters — CTFL 4.0](https://cooltesters.com/en-intl/blogs/istqb/istqb-foundation-level-ctfl-4-0-certification)):

### 10.1 Técnicas Baseadas em Métricas (*Metrics-Based*)
1. **Estimativa Baseada em Proporção (*Ratio-Based*):** Usa uma proporção histórica entre desenvolvimento e teste.
   - *Exemplo simples:* Se em projetos passados o esforço de teste foi **40%** do esforço de desenvolvimento, e programar o módulo de notas levou **20 horas**, estima-se **8 horas** para testar.
2. **Extrapolação:** Mede-se o tempo real logo no início do projeto (ex.: os 2 primeiros casos de teste levaram 1 hora ao todo → 30 min cada) e projeta-se para os demais (12 casos restantes $\approx$ 6 horas).

### 10.2 Técnicas Baseadas em Especialistas (*Expert-Based*)
3. **Wideband Delphi / Planning Poker:** Cada membro da equipe estima em segredo (cartas `1, 2, 3, 5, 8, 13`), revela ao mesmo tempo e discute discrepâncias (ex.: por que alguém deu `8` e outro deu `2`? Porque lembrou da complexidade de configurar a massa de dados!). Repete-se até haver consenso.
4. **Estimativa de Três Pontos (Fórmula PERT):** Combina três cenários para lidar com incerteza e risco ([Cooltesters — CTFL 4.0](https://cooltesters.com/en-intl/blogs/istqb/istqb-foundation-level-ctfl-4-0-certification)):
   - **$a$ (Otimista):** Tudo funciona de primeira, sem bugs graves.
   - **$m$ (Mais Provável):** Cenário realista com alguns ajustes normais.
   - **$b$ (Pessimista):** Bugs bloqueadores, ambiente cai, retrabalho de scripts.

$$E = \frac{a + 4m + b}{6}$$

- **Exemplo numérico pronto para aula:**  
  Para testar e automatizar o módulo de Boletim: $a = 4\text{h}$, $m = 7\text{h}$, $b = 16\text{h}$:
  $$E = \frac{4 + 4(7) + 16}{6} = \frac{4 + 28 + 16}{6} = \frac{48}{6} = 8\text{ horas}$$

### 5 Regras de Ouro para Alunos Não Errarem Estimativas
1. **Nunca estime apenas o "caminho feliz":** inclua tempo para preparar dados de teste, reportar bugs e **retestar** correções.
2. **Separe criação de execução:** gravar um script no Selenium IDE leva de 3 a 5 vezes mais tempo do que executá-lo depois.
3. **Considere a curva de aprendizado:** se é o primeiro contato da turma com uma ferramenta, multiplique a estimativa inicial por `1,5` ou `2`.
4. **Inclua margem para imprevistos (buffer de risco):** nunca agende testes até o último minuto antes da entrega.
5. **Registre o tempo real gasto:** anotar quanto tempo levou hoje transforma sua próxima estimativa em estimativa baseada em dados reais!

---

## 11. Erros Comuns ao Elaborar Planos de Teste

Baseado nas análises da literatura de engenharia de software (CMU/SEI, TestDevLab, Ministry of Testing e Google Testing Blog) ([TestDevLab — Common Pitfalls](https://www.testdevlab.com/blog/common-pitfalls-software-testing); [SEI/CMU — Common Testing Problems](https://www.sei.cmu.edu/blog/common-testing-problems-pitfalls-to-prevent-and-mitigate/)):

1. **Criar um "documento morto":** Escrever um plano longo no início do projeto e nunca mais atualizá-lo quando o escopo ou os prazos mudam. *Solução:* trate-o como documento vivo (versões enxutas ou *One-Page Test Plan*).
2. **Prometer "testar 100% de tudo":** Ceder à pressão e não definir a seção *Fora de Escopo*. Quando o prazo aperta, a equipe corta testes aleatoriamente sem critério de risco.
3. **Escopo e objetivos vagos:** Escrever *"o sistema será amplamente testado para garantir zero bugs"* sem especificar módulos, técnicas, tipos de teste ou critérios objetivos de entrada e saída.
4. **Confundir Plano de Teste com Casos de Teste:** Entregar uma lista de cliques passo a passo achando que é um Plano de Teste. O plano define estratégia, riscos, ambiente, critérios e recursos; os casos de teste detalham as entradas e resultados esperados.
5. **Ignorar riscos de projeto e dependências:** Planejar assumindo que o ambiente estará perfeito, os devs nunca atrasarão e a API externa sempre responderá.
6. **Esquecer massa de dados e ambiente:** Começar o dia de testes sem usuários cadastrados, sem banco de homologação ou usando dados reais de clientes (risco grave à LGPD).
7. **Deixar o plano isolado na gaveta do QA:** Não validar os critérios de entrada/saída com os desenvolvedores e o PO, gerando conflito na hora de suspender ou reprovar uma entrega.

---

## 12. Casos Reais de Falhas por Falta de Planejamento e Análise de Risco

Nada convence mais um aluno da importância de um bom plano de teste e análise de risco do que números reais verificados em relatórios oficiais de investigação:

### Caso 1: Knight Capital Group (2012) — US$ 440 milhões perdidos em 45 minutos
- **O que aconteceu:** Em 1º de agosto de 2012, ao implantar uma atualização em seu roteador de ordens de ações (*SMARS*), a corretora americana Knight Capital reaproveitou uma *flag* ligada a um código antigo e desativado de 2003 (*Power Peg*) que não havia sido removido do sistema. Como a implantação era manual em **8 servidores** e um técnico esqueceu de atualizar **1 dos 8 servidores**, esse servidor executou o código antigo durante a abertura da bolsa. Em apenas **45 minutos**, o sistema disparou milhões de ordens erradas em **154 ações** (mais de **397 milhões de ações** negociadas).
- **Números verificados:** Prejuízo pré-impostos de aproximadamente **US$ 440 milhões** (quase levando a empresa à falência e forçando sua aquisição) e multa adicional de **US$ 12 milhões** aplicada pela SEC em outubro de 2013 por violação à *Market Access Rule (Rule 15c3-5)*.
- **Falha de planejamento/risco:** Ausência de testes automatizados de regressão pós-implantação, código morto não higienizado, falta de procedimento de *rollback* testado e ausência de limites automáticos de segurança (*kill switch*).
- **Fontes:** [SEC Press Release 2013-222](https://www.sec.gov/newsroom/press-releases/2013-222) | [SEC Order Release No. 34-70694 (PDF)](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf).

### Caso 2: TSB Bank (2018) — 1,9 milhão de clientes bloqueados e multa de £48,65 milhões
- **O que aconteceu:** Em abril de 2018, o banco britânico TSB migrou os dados de cerca de 5 milhões de clientes da plataforma do Lloyds para uma nova plataforma (*Proteo4UK*). Logo após a virada, o sistema entrou em colapso: clientes ficaram semanas sem acesso ao banco digital, móvel e por telefone, e alguns chegaram a visualizar saldos e dados de outros clientes. A normalização completa levou até dezembro de 2018.
- **Números verificados:** Aproximadamente **1,9 milhão de clientes** gravemente afetados; **£32,7 milhões** pagos em ressarcimento aos clientes; e multa conjunta recorde de **£48.650.000** aplicada em dezembro de 2022 pelos reguladores britânicos **FCA (£29,75 milhões)** e **PRA (£18,9 milhões)** por falhas de governança, gestão de risco operacional e supervisão de terceiros.
- **Falha de planejamento/risco:** Testes pré-migração e testes de integridade de dados insuficientes, subestimação de riscos de projeto com fornecedores e entrada em produção mesmo diante de alertas críticos de prontidão.
- **Fonte:** [FCA — TSB fined £48.65m for operational resilience failings](https://www.fca.org.uk/news/press-releases/tsb-fined-48m-operational-resilience-failings).

### Caso 3: Voo Ariane 5 (Voo 501, 1996) — US$ 370 milhões destruídos em 37 segundos
- **O que aconteceu:** Em 4 de junho de 1996, o voo inaugural do foguete europeu Ariane 5 desviou-se bruscamente da trajetória e se autodestruiu **37 segundos após o lançamento** (a cerca de 3.700 metros de altitude). A causa foi a reutilização de software do sistema de referência inercial (SRI) do foguete anterior (Ariane 4): durante o voo mais rápido do Ariane 5, a conversão de um número de ponto flutuante de 64 bits para um inteiro com sinal de 16 bits sofreu *overflow*, travando o computador principal e o reserva idêntico.
- **Números verificados:** Destruição de carga útil científica (quatro satélites *Cluster*) avaliada em cerca de **US$ 370 milhões**.
- **Falha de planejamento/risco:** O relatório oficial do Comitê de Inquérito (presidido por Jacques-Louis Lions) apontou que **o sistema de referência inercial nunca havia sido testado em simulação com o perfil real de trajetória do Ariane 5**, além de manter ativo em voo um código de alinhamento que só era necessário antes da decolagem e assumir que software "reutilizado" não exigia reavaliação de risco.
- **Fonte:** [ESA — Inquiry Board Report (Ariane 501)](https://www.esa.int/media-advisories/news-media/media/media-advisories/n-33-1996-ariane-501-presentation-of-inquiry-board-report).

### Caso 4: CrowdStrike Falcon (Julho de 2024) — 8,5 milhões de dispositivos Windows fora do ar
- **O que aconteceu:** Em 19 de julho de 2024, uma atualização rotineira de configuração (*Channel File 291*) do sensor Falcon causou telas azuis da morte (*BSOD*) e loops de reinicialização em escala global, paralisando hospitais, bancos e companhias aéreas. Um bug lógico no validador de conteúdo deixou passar um arquivo com incompatibilidade de campos de entrada direto para produção, causando leitura fora dos limites de memória no kernel do Windows.
- **Números verificados:** A Microsoft estimou que aproximadamente **8,5 milhões de dispositivos Windows** foram afetados globalmente (cerca de menos de 1% de todas as máquinas Windows, mas com impacto massivo em infraestruturas críticas). Companhias aéreas como a Delta cancelaram milhares de voos e relataram prejuízos na casa das centenas de milhões de dólares.
- **Falha de planejamento/risco:** Falha nos critérios de validação automática de conteúdo (*Content Validator*), ausência de testes com dados malformados para o interpretador de kernel e falta de implantação em anéis/estágios (*staged rollout*) para conter o raio de impacto antes da liberação global.
- **Fontes:** [CrowdStrike Preliminary Post-Incident Report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/) | [Microsoft Official Blog — CrowdStrike Outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/).

### Caso 5: Healthcare.gov (2013) — Colapso no lançamento por falta de testes de carga e integração
- **O que aconteceu:** Em 1º de outubro de 2013, o portal federal de seguros de saúde dos EUA foi projetado esperando cerca de 50 mil a 60 mil usuários simultâneos, mas recebeu cerca de **250 mil usuários simultâneos** nas primeiras horas, colapsando em menos de duas horas e gerando um número ínfimo de cadastros bem-sucedidos no primeiro dia.
- **Falha de planejamento/risco:** Investigações do **HHS OIG** e do **GAO** apontaram planejamento fragmentado entre dezenas de contratados sem responsável único pela integração ponta a ponta, além de **testes completos de carga e desempenho adiados ou apressados** para cumprir uma data política fixa de lançamento — ignorando critérios objetivos de saída.
- **Fonte:** [HHS Office of Inspector General Report OEI-06-14-00350 (PDF)](https://oig.hhs.gov/documents/evaluation/2981/OEI-06-14-00350-Complete%20Report.pdf).

---

## 13. Roteiro de Prática Guiada de 90 Minutos (Laboratório SENAI)

**Tema:** Análise de Risco, Plano de Teste Enxuto e Automação Priorizada no Selenium IDE  
**Cenário:** Sistema Escolar de Notas (`SIGEN` ou protótipo HTML/Web fornecido pelo docente)  
**Organização:** Duplas ou trios nos computadores do laboratório.

| Tempo | Bloco | Atividade Prática do Aluno | Entregável do Bloco |
| :---: | :--- | :--- | :--- |
| **00–10 min** | **1. Briefing e Reconhecimento** | O instrutor apresenta as regras de negócio da escola (login por perfil, matrícula única, fórmula da média e faixas: `< 4,0` Reprovado, `4,0–5,9` Recuperação, `>= 6,0` Aprovado). As duplas exploram o sistema por 5 min sem roteiro. | Lista rápida de módulos e fluxos observados. |
| **10–25 min** | **2. Matriz de Risco (3×3)** | Cada dupla identifica **6 riscos** (4 riscos de produto + 2 riscos de projeto), atribui Probabilidade (`1–3`) e Impacto (`1–3`), calcula `P × I` e define prioridade (`P1, P2, P3`). | Tabela de Matriz de Risco preenchida (no caderno, Markdown ou planilha). |
| **25–45 min** | **3. One-Page Test Plan** | Usando a matriz de risco, a dupla preenche um **Plano de Teste de 1 Página** contendo: Escopo, Fora de Escopo, Abordagem, Critérios de Entrada/Saída/Suspensão, Ambiente, Massa de Dados (valores limites) e Contingência. | Arquivo `plano-teste-sigen.md` aprovado pelo instrutor (simulação de *PO*). |
| **45–75 min** | **4. Automação Guiada por Risco (Selenium IDE)** | Somente os riscos **P1** (Login + Cálculo de Média/Boletim com valores limite `3.9`, `4.0`, `5.9`, `6.0`) são gravados no **Selenium IDE**. Os alunos substituem passos manuais por `assert text` / `assert element present` e criam ao menos 1 caso negativo (ex.: nota `11` ou login inválido). | Arquivo `sigen-p1.side` executando em verde ou expondo bugs reais. |
| **75–85 min** | **5. Registro de Defeito e Critério de Saída** | Se um teste falhar (bug plantado pelo instrutor ou real), a dupla registra 1 *Bug Report* objetivo (passos, esperado x obtido, print) e avalia: *"Atendemos aos Critérios de Saída do nosso plano?"* | Decisão justificada: **Liberar** ou **Bloquear Release**. |
| **85–90 min** | **6. Fechamento e Retrospectiva** | Debate rápido com a turma: qual erro teria passado despercebido se tivessem testado sem matriz de risco? O que ajustar na estimativa para o próximo ciclo? | Síntese coletiva da aula. |

---

## 14. Quiz de Revisão — 15 Perguntas de Múltipla Escolha com Gabarito Comentado

### Questões

**1.** Segundo o Glossário do ISTQB e o Capítulo 5 do CTFL 4.0 / 4.0.1, quais dois fatores determinam basicamente o **nível de risco**?  
A) Custo do software e quantidade de linhas de código.  
B) Probabilidade (*likelihood*) e impacto (*impact*).  
C) Número de testadores e velocidade da internet.  
D) Quantidade de telas e linguagem de programação.

**2.** Em um projeto de sistema escolar no SENAI, o servidor do banco de dados de homologação quebrou e ficará indisponível por 2 dias. Segundo o ISTQB, esse evento é classificado como:  
A) Risco de Produto.  
B) Defeito de Usabilidade.  
C) Risco de Projeto.  
D) Critério de Saída.

**3.** Qual das alternativas apresenta um exemplo exclusivo de **Risco de Produto**?  
A) Saída de um programador da equipe no meio da sprint.  
B) Atraso na compra de licenças da ferramenta de teste.  
C) Fórmula de cálculo de média escolar arredonda `5,9` para `5,0` no boletim.  
D) Falta de treinamento da equipe em Selenium IDE.

**4.** No ciclo de Gerenciamento de Riscos do ISTQB CTFL 4.0 / 4.0.1 (Seção 5.2), qual é a sequência lógica das quatro atividades principais?  
A) Execução → Reporte de Bug → Reteste → Encerramento.  
B) Identificação → Avaliação (Análise) → Mitigação → Monitoramento.  
C) Codificação → Compilação → Publicação → Venda.  
D) Compra de Ferramenta → Contratação → Automação → Demissão.

**5.** Na aplicação de **FMEA** (*Failure Mode and Effects Analysis*) a software, como é calculado o **RPN (*Risk Priority Number*)** e o que significa uma nota alta em **Detecção ($D$)**?  
A) $\text{RPN} = S + O + D$; nota alta em $D$ significa que o teste detecta o bug com facilidade.  
B) $\text{RPN} = S \times O \times D$; nota alta em $D$ significa que os controles/testes atuais têm baixa chance de detectar a falha antes do usuário.  
C) $\text{RPN} = (S \times O) / D$; nota alta em $D$ significa que o bug não tem impacto.  
D) $\text{RPN} = \text{Tempo} \times \text{Custo}$; nota alta em $D$ significa código bem documentado.

**6.** Em uma **Matriz de Risco 3×3**, o módulo de Boletim recebeu Probabilidade = 3 (Alta) e Impacto = 3 (Alto), resultando em nível **9 (Crítico)**. Como isso deve orientar a estratégia de testes?  
A) Deve ser testado por último, apenas se sobrar tempo no final da semana.  
B) Não precisa ser testado porque o código provavelmente já foi revisado.  
C) Deve ser testado primeiro (prioridade P1), com maior profundidade e técnicas formais como Análise de Valor Limite e automação de asserções.  
D) Deve ser incluído na seção "Fora de Escopo" para evitar trabalho extra.

**7.** Qual é a diferença prática entre **Critérios de Entrada (*Entry Criteria*)** e **Critérios de Saída (*Exit Criteria*)** em um Plano de Teste?  
A) Critérios de entrada definem quando o sistema pode ir para produção; critérios de saída definem quando contratar estagiários.  
B) Critérios de entrada definem as pré-condições para iniciar o teste (ex.: build e ambiente prontos); critérios de saída definem as condições para concluir o teste (ex.: cobertura atingida e zero bugs críticos abertos).  
C) Critérios de entrada são usados apenas em Cascata; critérios de saída existem apenas no Scrum.  
D) Não há diferença; ambos são sinônimos de casos de teste.

**8.** Durante a execução dos testes no sistema escolar, descobre-se que o botão "Entrar" do login está quebrado e ninguém consegue acessar o sistema. A equipe decide interromper os testes até a correção e só voltar após rodar um *Smoke Test* positivo. Essa regra está definida em qual seção do Plano de Teste?  
A) Fora de Escopo.  
B) Entregáveis de Teste.  
C) Critérios de Suspensão e Requisitos de Retomada.  
D) Necessidades de Treinamento.

**9.** Por que a seção **"Funcionalidades Não Testadas / Fora de Escopo"** (presente tanto na IEEE 829-2008 quanto na ISO/IEC/IEEE 29119-3) é considerada indispensável?  
A) Para preencher páginas e deixar o documento mais bonito.  
B) Para esconder bugs que a equipe tem preguiça de corrigir.  
C) Para alinhar expectativas com os *stakeholders*, deixando explícito o que não será coberto neste ciclo e por quê.  
D) Para proibir qualquer desenvolvedor de criar novas telas.

**10.** Qual afirmação compara corretamente a **IEEE 829-2008** e a série **ISO/IEC/IEEE 29119 (Partes 2 e 3)**?  
A) A IEEE 829-2008 é um modelo de documentação clássico (16 seções) ainda citado em cursos, enquanto a ISO/IEC/IEEE 29119 é o padrão internacional vigente que integra processos (Parte 2) e templates de documentação adaptáveis inclusive a métodos ágeis (Parte 3).  
B) A ISO/IEC/IEEE 29119 proíbe qualquer uso de planos de teste em empresas de software.  
C) A IEEE 829-2008 foi criada especificamente para automação visual com Selenium IDE.  
D) Ambas tratam exclusivamente de hardware e redes de computadores.

**11.** Sobre o conceito ágil de **One-Page Test Plan** (e o *10-Minute Test Plan* de James Whittaker), qual é o seu principal objetivo?  
A) Eliminar completamente a análise de riscos nos projetos ágeis.  
B) Substituir o código-fonte do sistema por documentos em PDF.  
C) Evitar planos gigantes que viram "documentos mortos", concentrando apenas o essencial (objetivo, escopo, fora de escopo, abordagem, riscos e responsáveis) de forma viva e legível.  
D) Garantir que o testador gaste exatamente 10 minutos executando todos os testes do sistema.

**12.** Utilizando a técnica de **Estimativa de Três Pontos (PERT)** prevista no CTFL 4.0 ($\frac{a + 4m + b}{6}$), um aluno estimou o esforço para testar o módulo de cadastro de alunos como: Otimista ($a$) = 2 horas, Mais Provável ($m$) = 5 horas e Pessimista ($b$) = 14 horas. Qual é a estimativa resultante?  
A) 5 horas.  
B) 6 horas.  
C) 7 horas.  
D) 10,5 horas.

**13.** Ao automatizar a verificação do cálculo de média no **Selenium IDE**, qual comando garante que a execução **pare imediatamente** caso o texto da média exibida no boletim seja diferente do esperado?  
A) `echo`  
B) `verify text`  
C) `assert text`  
D) `pause`

**14.** Qual erro comum na elaboração de Planos de Teste ocorreu, em essência, no colapso do lançamento do **Healthcare.gov (2013)**?  
A) Excesso de testes de carga antes do prazo.  
B) Falta de documentação do layout do rodapé.  
C) Adiamento/compressão de testes completos de carga e integração para cumprir uma data fixa sem respeitar critérios objetivos de prontidão.  
D) Uso exclusivo de Selenium IDE em vez de testes manuais.

**15.** No incidente da **Knight Capital Group (2012)** — que gerou prejuízo de cerca de US$ 440 milhões em 45 minutos — qual combinação de falhas de controle, implantação e teste desencadeou o desastre?  
A) Queda de energia elétrica nos 8 servidores durante um feriado.  
B) Reaproveitamento de *flag* ligada a código morto antigo somado à falha de implantação manual em 1 de 8 servidores e ausência de testes automatizados/travas de segurança.  
C) Ataque hacker externo explorando um campo de CPF no cadastro de clientes.  
D) Erro de conversão de temperatura de Celsius para Fahrenheit no sistema de ar-condicionado.

---

### Gabarito Comentado

1. **Resposta: B** — Segundo o Glossário ISTQB, o nível de risco é determinado pela combinação entre a **probabilidade** (*likelihood*) de o evento adverso ocorrer e o **impacto** (*impact*) de suas consequências.
2. **Resposta: C** — Falha ou indisponibilidade do ambiente de testes ameaça o cronograma e a capacidade de a equipe executar o projeto; portanto, é um **risco de projeto**, tratado com ações de gestão e contingência.
3. **Resposta: C** — O arredondamento errado afeta diretamente a qualidade e a confiabilidade funcional do software entregue ao usuário final (**risco de produto**). As letras A, B e D são riscos de projeto.
4. **Resposta: B** — Na Seção 5.2 do CTFL 4.0 / 4.0.1, o gerenciamento de riscos segue o ciclo contínuo: **Identificação → Avaliação (Análise) → Mitigação → Monitoramento**.
5. **Resposta: B** — Na FMEA, $\text{RPN} = S \times O \times D$. Diferente do instinto inicial dos alunos, uma nota alta em **Detecção ($D$)** indica que os testes/controles atuais *não* conseguem detectar o erro facilmente, elevando a urgência de melhorar os testes.
6. **Resposta: C** — Riscos críticos (`P1`) dirigem o Teste Baseado em Risco: devem ser testados o quanto antes, com maior profundidade e técnicas rigorosas como Análise de Valor Limite e asserções automatizadas.
7. **Resposta: B** — Critérios de Entrada respondem *"Estamos prontos para começar a testar?"*; Critérios de Saída respondem *"Temos evidência e qualidade suficiente para encerrar e liberar?"*.
8. **Resposta: C** — Quando um defeito bloqueador inviabiliza a continuação dos testes, aplicam-se os **Critérios de Suspensão**; a exigência de um *Smoke Test* após a correção define os **Requisitos de Retomada**.
9. **Resposta: C** — Definir o que está **Fora de Escopo** evita a ilusão de "testar 100%" e garante transparência e acordo formal com os interessados sobre os limites daquele ciclo.
10. **Resposta: A** — A IEEE 829-2008 é a referência histórica de 16 seções muito usada em ensino técnico; a ISO/IEC/IEEE 29119 a sucedeu como padrão internacional unificado de processos (Parte 2) e documentação adaptável (Parte 3).
11. **Resposta: C** — Planos ágeis enxutos combatem a burocracia de documentos extensos e desatualizados, mantendo apenas informações úteis, visíveis e atualizadas continuamente pela equipe.
12. **Resposta: B** — Cálculo: $E = \frac{2 + 4(5) + 14}{6} = \frac{2 + 20 + 14}{6} = \frac{36}{6} = 6\text{ horas}$.
13. **Resposta: C** — No Selenium IDE, comandos `assert` interrompem imediatamente a execução do caso de teste quando falham, enquanto `verify` apenas registra a falha e continua executando os próximos passos.
14. **Resposta: C** — As investigações do HHS OIG/GAO apontaram falhas de integração centralizada e testes de carga apressados/adiados por pressão de calendário, levando ao colapso com 250 mil usuários simultâneos.
15. **Resposta: B** — Como registrado na ordem da SEC (34-70694), código antigo dormente (*Power Peg*) foi reativado acidentalmente quando apenas 7 dos 8 servidores receberam a atualização manual, sem controles automatizados de verificação ou *rollback*.

---

## 15. Fontes Consultadas e URLs Reais

Todas as referências abaixo foram consultadas e verificadas diretamente durante a pesquisa:

1. **ISTQB — Lançamento e Materiais do Syllabus CTFL v4.0 / v4.0.1:**  
   https://istqb.org/istqb-releases-certified-tester-foundation-level-v4-0-ctfl/
2. **ISTQB — Glossário Oficial (*Risk-Based Testing*):**  
   https://glossary.istqb.org/en_US/term/risk-based-testing/2
3. **ISTQB — Glossário Oficial (*Product Risk*):**  
   https://glossary.istqb.org/en_US/term/product-risk
4. **ISTQB Glossário em Português (*Estratégia de Teste*):**  
   https://istqb-glossary.page/br/estrategia-de-teste/
5. **BSTQB — Syllabus CTFL 4.0 em Português (PDF Oficial):**  
   https://bstqb.online/files/syllabus_ctfl_4.0br.pdf
6. **ASTQB — Seção 5.2 Risk Management (CTFL):**  
   https://astqb.org/5-2-risk-management/
7. **Trusted Institute — Project Risks vs. Product Risks (ISTQB CTFL):**  
   https://trustedinstitute.com/concept/istqb-ctfl/managing-test-activities/project-risks-product-risks/
8. **Cooltesters — Guia CTFL 4.0 (Estimativa de 3 Pontos e Técnicas):**  
   https://cooltesters.com/en-intl/blogs/istqb/istqb-foundation-level-ctfl-4-0-certification
9. **B2B Network — Risk-Based Testing (Priorização, Profundidade e Técnicas):**  
   https://b2bnetwork.ai/en/knowledge/risk-based-testing
10. **IEEE — ISO/IEC/IEEE 29119-2 (Test Processes):**  
    https://standards.ieee.org/ieee/29119-2/7498/
11. **IEEE — Sumário da Série ISO/IEC/IEEE 29119 (PDF):**  
    https://standards.ieee.org/wp-content/uploads/import/documents/tocs/ISO_IEC_IEEE_29119.pdf
12. **Stuart Reid — ISO 29119: The New International Software Testing Standards (PDF):**  
    https://www.stureid.info/wp-content/uploads/2015/08/ISO-29119-The-New-International-Software-Testing-Standards.pdf
13. **Vinícius Pessoni — Norma ISO/IEC/IEEE 29119:**  
    https://viniciuspessoni.com/norma-isoiecieee-29119-software-testing-the-international-standard-for-software-testing/
14. **DeviQA — Guia Completo de Plano de Teste (ISO/IEC/IEEE 29119-3):**  
    https://www.deviqa.com/blog/what-is-a-test-plan-a-detailed-guide-to-writing-a-software-test-plan-from-scratch/
15. **IEEE Std 829-2008 — Standard for Software and System Test Documentation (PDF):**  
    https://dl.icdst.org/pdfs/files3/729e5abcef3748912096536550f28bb1.pdf
16. **Testriq — Modelo de Plano de Teste (Estrutura IEEE 829):**  
    https://www.testriq.com/test-plan-template
17. **GeeksforGeeks — Risk-Based Testing e FMEA (RPN e Matrizes):**  
    https://www.geeksforgeeks.org/software-testing/risk-based-testing-and-failure-mode-and-effects-analysis/
18. **Ministry of Testing — The One Page Test Plan:**  
    https://www.ministryoftesting.com/insights/the-one-page-test-plan
19. **Google Testing Blog (James Whittaker) — The 10 Minute Test Plan:**  
    https://testing.googleblog.com/2011/09/10-minute-test-plan.html
20. **SENAI / Portal da Indústria — Plano de Curso Técnico em Desenvolvimento de Sistemas (1200h, PDF):**  
    https://static.portaldaindustria.com.br/media/filer_public/53/07/53078ff2-63bf-4582-973b-8834b002eabf/041_plano_de_curso_-_tecnico_em_desenvolvimento_de_sistemas_-_1200h.pdf
21. **SENAI-SP — Curso Técnico em Desenvolvimento de Sistemas:**  
    https://www.sp.senai.br/curso/tecnico-em-desenvolvimento-de-sistemas/102655
22. **Selenium — Documentação Oficial do Selenium IDE:**  
    https://www.selenium.dev/selenium-ide/
23. **Selenium IDE — Documentação de Controle de Fluxo (*Control Flow*):**  
    https://www.selenium.dev/selenium-ide/docs/en/introduction/control-flow
24. **TestDevLab — Common Pitfalls in Software Testing:**  
    https://www.testdevlab.com/blog/common-pitfalls-software-testing
25. **SEI / Carnegie Mellon University — Common Testing Problems and Pitfalls:**  
    https://www.sei.cmu.edu/blog/common-testing-problems-pitfalls-to-prevent-and-mitigate/
26. **NIST — Planning Report 02-3: The Economic Impacts of Inadequate Infrastructure for Software Testing (PDF):**  
    https://www.nist.gov/document/report02-3pdf
27. **U.S. SEC — Comunicado 2013-222 (Knight Capital Group):**  
    https://www.sec.gov/newsroom/press-releases/2013-222
28. **U.S. SEC — Ordem Administrativa 34-70694 (Knight Capital Group, PDF):**  
    https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf
29. **UK FCA — Comunicado de Multa ao TSB Bank (£48,65 milhões):**  
    https://www.fca.org.uk/news/press-releases/tsb-fined-48m-operational-resilience-failings
30. **ESA — Relatório do Comitê de Inquérito do Voo Ariane 501:**  
    https://www.esa.int/media-advisories/news-media/media/media-advisories/n-33-1996-ariane-501-presentation-of-inquiry-board-report
31. **CrowdStrike — Preliminary Post-Incident Report (Channel File 291):**  
    https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/
32. **Microsoft Official Blog — Helping Our Customers Through the CrowdStrike Outage (8,5 milhões de dispositivos):**  
    https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/
33. **HHS OIG — Relatório OEI-06-14-00350 sobre o Healthcare.gov (PDF):**  
    https://oig.hhs.gov/documents/evaluation/2981/OEI-06-14-00350-Complete%20Report.pdf
