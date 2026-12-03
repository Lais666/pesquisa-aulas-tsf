# Aula 10 — Relatório e normalização + projeto final

**Curso:** Técnico SENAI — Teste de Software  
**Duração total:** 4h30 (270 minutos)  
**Contexto de prática:** site Escola Nota10; teste visual no DEV CODE (IDE no estilo Selenium IDE); evidências no relatório HTML; defeitos registrados em GitHub Issues.  
**Conhecimentos:** 3.5 Relatório de teste; 3.6 Normalização.  
**Capacidades:** validar resultados e elaborar relatório.  
**Socioemocionais:** pensamento analítico, autogestão, autonomia e inteligência emocional.

> **Nota de escopo e atualização (verificação em 03/12/2026).** O DEV CODE é tratado conforme o contexto fornecido: relatório HTML com etapas, passou/falhou/pulou, duração e captura de tela por falha. Não foi localizada documentação pública do produto; portanto, nomes exatos de botões/campos devem ser ajustados à versão instalada no laboratório. As normas ISO/ABNT são protegidas por direito autoral: esta pesquisa apresenta finalidade, estrutura e aplicação didática, não reproduz o texto normativo.

---

## 1. Resultados de aprendizagem da aula

Ao final, o estudante deverá conseguir:

1. diferenciar relatório de progresso/status e relatório de conclusão;
2. validar se o resultado automatizado é confiável antes de reportá-lo;
3. converter o HTML técnico do DEV CODE em informação de decisão para um gestor;
4. calcular e interpretar taxa de aprovação, cobertura de requisitos e defeitos por severidade;
5. relacionar evidências às normas ISO/IEC/IEEE 29119 e ao modelo de qualidade ISO/IEC 25010;
6. emitir recomendação **go**, **go condicionado** ou **no-go**, declarando riscos residuais;
7. comunicar resultado ruim com objetividade, empatia e foco em ações;
8. organizar e defender o projeto final com rastreabilidade entre requisito, caso, execução, defeito e relatório.

### Evidências de aprendizagem

- leitura crítica de um relatório HTML do DEV CODE;
- uma folha executiva de uma página;
- três métricas calculadas e dois gráficos simples;
- GitHub Issues rastreáveis às falhas;
- relatório de conclusão;
- apresentação final de 10 minutos.

---

## 2. Roteiro de 4h30

| Tempo | Bloco | Estratégia | Produto do aluno |
|---:|---|---|---|
| 0–15 min | Abertura: “passou no robô = pode publicar?” | Caso-problema e votação go/no-go | Hipóteses e critérios de decisão |
| 15–50 min | Relatórios de teste | Exposição dialogada: status × conclusão; ISTQB × 29119-3 | Mapa das seções |
| 50–85 min | Anatomia do HTML do DEV CODE | Demonstração guiada e validação de evidências | Checklist preenchido |
| 85–100 min | **Intervalo** | — | — |
| 100–140 min | Do técnico ao executivo | Oficina: reescrever saída do DEV CODE para o gestor | Resumo executivo + recomendação |
| 140–170 min | Métricas e gráficos | Cálculo em planilha/quadro e interpretação | 3 indicadores + 2 gráficos |
| 170–205 min | Normalização | Linha do tempo, quebra-cabeça das normas e aplicação ao Nota10 | Matriz norma → artefato |
| 205–215 min | **Pausa curta** | — | — |
| 215–245 min | Projeto final | Organização do dossiê, revisão por pares e rubrica | Entrega revisada |
| 245–260 min | Apresentações-relâmpago / comunicação difícil | Pitch de 3 min por amostra e feedback SBI | Mensagem de status ruim |
| 260–270 min | Quiz e fechamento | 15 questões (usar seleção oral ou formulário) | Gabarito comentado |

> Se todas as equipes apresentarem por 10 minutos na mesma aula, reserve uma banca separada: 6 equipes exigem 60 minutos, além das transições. Nesta aula, a apresentação-relâmpago serve como ensaio.

---

## 3. Relatório de teste: de evidência a decisão

### 3.1 O que um relatório faz — e o que ele não faz

O relatório não é um “certificado de ausência de bugs”. Teste demonstra o que foi observado sob um escopo, ambiente, dados e momento definidos. O documento deve permitir:

- saber **o que foi e não foi testado**;
- avaliar a qualidade observada e a confiança nas evidências;
- comparar realizado com planejado;
- enxergar defeitos abertos, desvios, impedimentos e riscos residuais;
- decidir a próxima ação.

O syllabus CTFL v4.0.1 do ISTQB distingue dois produtos principais. Relatórios de **progresso** apoiam controle enquanto o teste acontece; relatórios de **conclusão** consolidam uma atividade encerrada. O ISTQB também reforça que conteúdo, formalidade e frequência dependem do público: a equipe precisa de detalhe operacional; um gestor precisa de impacto, tendência, risco e decisão ([ISTQB, CTFL v4.0.1, seções 5.3.1–5.3.3](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=54)).

### 3.2 Relatório de progresso/status × relatório de conclusão

| Aspecto | Progresso/status | Conclusão |
|---|---|---|
| Momento | Durante ciclo/sprint, diário ou semanal | Ao fim do ciclo, nível, release ou projeto |
| Pergunta | “Onde estamos e o que precisa mudar?” | “O que aprendemos e qual decisão recomendamos?” |
| Conteúdo central | período, avanço, testes executados/não executados, bloqueios, novos riscos, desvios, próximos passos | resumo, avaliação contra objetivos/critérios de saída, métricas finais, desvios, riscos não mitigados, defeitos não corrigidos, lições |
| Público típico | equipe, PO, líder técnico, gerente | patrocinador, gestor, cliente, auditoria, equipe futura |
| Decisão | replanejar escopo, recursos, ambiente e prioridades | aceitar, aceitar com condições, adiar ou rejeitar a entrega |

**Exemplo de status — Escola Nota10, quarta-feira:**

> Executados 18/30 casos (60%); 14 passaram, 3 falharam e 1 foi bloqueado. A suíte está 2 casos atrás do plano porque o ambiente de homologação ficou indisponível por 35 min. Há um defeito alto no fechamento de notas (#47). Hoje: retestar #47 após correção e executar matrícula. Risco: boletim pode exibir média incorreta; proprietário: equipe de desenvolvimento; nova avaliação às 16h.

**Exemplo de conclusão — release candidata:**

> Foram executados 28 dos 30 casos planejados; 24 passaram, 3 falharam e 1 foi pulado por falta de perfil responsável. Cobertura de requisitos: 8/10 (80%). Permanece aberto o defeito alto #47, que afeta cálculo/exibição da média. Recomendação: **no-go para produção escolar** até correção e reteste de #47; depois, regressão mínima de lançamento e boletim. Os dois requisitos não cobertos permanecem como risco residual.

### 3.3 Relação com ISO/IEC/IEEE 29119-3

A [ISO/IEC/IEEE 29119-3:2021](https://www.iso.org/standard/79429.html) especifica modelos de documentação de teste aplicáveis a diferentes organizações, projetos, atividades e ciclos de desenvolvimento. A documentação é saída dos processos da Parte 2. Isso não significa produzir papel por produzir: o conjunto pode ser **adaptado**, desde que a adaptação, suas razões e aprovação sejam declaradas. Para o projeto didático, um único relatório enxuto pode reunir os elementos relevantes, com links para plano, casos, HTML e Issues.

### 3.4 Estrutura recomendada do relatório de conclusão

#### 1. Identificação e controle

- projeto/produto, versão/build e data;
- ciclo de teste e responsável;
- versão do documento e aprovadores;
- links permanentes para plano, casos, relatório HTML e Issues.

#### 2. Resumo executivo

Em 5–8 linhas: objetivo, quantidade testada, resultado mais importante, risco principal e recomendação. Escrever por último, posicionar primeiro.

#### 3. Escopo e fora do escopo

- funcionalidades, requisitos e jornadas cobertas;
- tipos de teste realmente executados;
- exclusões explícitas. “Não testado” nunca deve parecer “aprovado”.

#### 4. Ambiente e configuração

- URL/ambiente, build/commit, navegador e versão, sistema operacional;
- data/hora, massa e perfis de acesso;
- versão do DEV CODE e da suíte, quando disponível;
- dependências/serviços e limitações.

#### 5. Resultados e métricas

- planejados, executados, passados, falhos, pulados/bloqueados;
- duração total e comportamentos anormais;
- cobertura de requisitos;
- defeitos por severidade e situação;
- comparação com os critérios de saída.

#### 6. Defeitos relevantes

Tabela com Issue, título, severidade, requisito afetado, estado, impacto e evidência. Não duplicar toda a Issue no relatório; resumir e criar link.

#### 7. Desvios, impedimentos e confiabilidade da execução

- casos retirados/adicionados;
- ambiente instável, dados diferentes, mudança de requisito;
- falha do script/locator versus falha do produto;
- repetição manual ou reteste realizado;
- impacto do desvio na confiança.

#### 8. Riscos residuais

Risco residual é o que permanece depois dos controles/testes. Formulação útil:

> **Causa/condição** → **evento incerto** → **impacto**; probabilidade; impacto; mitigação; responsável; prazo.

Exemplo: “Como o perfil responsável não estava disponível, o fechamento anual não foi executado; pode haver erro não detectado na publicação do resultado, com impacto alto no calendário escolar. Mitigação: teste assistido antes da liberação. Responsável: PO.”

#### 9. Recomendação e decisão

- **Go:** critérios atendidos; riscos aceitos.
- **Go condicionado:** pode avançar somente com condições mensuráveis, responsáveis e prazo.
- **No-go:** risco/defeito viola critério essencial; indicar o caminho para nova avaliação.

O teste **informa** a decisão; a autoridade de negócio aceita ou rejeita o risco. Evitar “QA garante qualidade” ou “QA bloqueou a entrega”.

#### 10. Lições e próximos passos

Retestes, regressão, melhorias de caso, dados, ambiente e automação. Cada ação deve ter dono e data.

---

## 4. Como ler o relatório HTML do DEV CODE

### 4.1 Leitura em quatro passagens

#### Passagem 1 — identidade e contexto

Antes da cor verde/vermelha, confirme: suíte correta? versão/build correta? ambiente e usuário corretos? data e hora plausíveis? navegador esperado? Uma execução perfeita no build errado não prova nada sobre a release.

#### Passagem 2 — resumo e contabilidade

Anote total, passou, falhou, pulou e duração. Valide a invariante:

`total = passou + falhou + pulou`  

Se a interface contabilizar etapas e não casos, declare a unidade. Não misture “20 etapas” com “10 casos”. Verifique ainda se “pulou” significa não executado, bloqueado por etapa anterior ou decisão do operador.

#### Passagem 3 — sequência de etapas

Abra primeiro caso falho, depois pulado e por fim uma amostra dos passados. Para cada falha, pergunte:

1. Qual ação/asserção era esperada?
2. Qual mensagem foi registrada?
3. A captura mostra produto defeituoso, estado inesperado ou elemento não encontrado?
4. As etapas anteriores deixaram o sistema no pré-estado certo?
5. O teste é repetível?

#### Passagem 4 — triangulação

Cruze três fontes:

- **log/etapa**: o que o robô tentou e retornou;
- **captura**: estado visual no instante da falha;
- **reprodução**: comportamento observado novamente, idealmente com dados controlados.

Uma captura sozinha não prova causa. Mensagem “elemento não encontrado” pode indicar defeito visual, mudança legítima de tela, locator frágil, carregamento lento, sessão expirada ou dado ausente.

### 4.2 Classificação antes de abrir Issue

| Classe | Indício | Ação |
|---|---|---|
| Falha do produto | requisito violado e reprodução consistente | abrir/vincular Issue; severidade pelo impacto |
| Falha do teste | locator, dado, pré-condição ou asserção incorreta | corrigir caso/script; não inflar defeitos do produto |
| Falha de ambiente | indisponibilidade, timeout amplo, serviço externo | registrar impedimento/desvio; repetir quando estável |
| Resultado inconclusivo | evidência insuficiente ou intermitente | investigar; reportar como inconclusivo, não “passou” |
| Mudança esperada | requisito/tela mudou e caso ficou obsoleto | atualizar base de teste e caso com rastreabilidade |

### 4.3 Checklist de validação da execução

- [ ] build/URL e suíte identificados;
- [ ] ambiente, navegador, usuário/perfil e massa registrados;
- [ ] totais conciliados e unidade definida (caso ou etapa);
- [ ] cada falha revisada no detalhe;
- [ ] capturas sem exposição desnecessária de dados pessoais/senhas;
- [ ] falha de produto separada de teste e ambiente;
- [ ] defeitos reproduzidos ou marcados como intermitentes/inconclusivos;
- [ ] Issue contém passos, esperado, obtido, ambiente e evidência;
- [ ] pulados/bloqueados têm motivo e risco;
- [ ] reteste não foi confundido com regressão;
- [ ] relatório HTML preservado como evidência e vinculado ao ciclo.

### 4.4 Da saída técnica à mensagem de gestor

Use a transformação **dado → significado → impacto → decisão/ação**.

| Dado bruto do DEV CODE | Interpretação | Tradução gerencial |
|---|---|---|
| `assertText failed: expected 7.0, actual 5.0` | regra ou exibição de média divergente | “Boletim pode publicar média incorreta; afeta decisão de aprovação; defeito alto #47; no-go até correção e reteste.” |
| `element not found` no botão Salvar | pode ser produto, locator ou timing | “Execução inconclusiva; ainda não atribuir defeito ao produto. QA investigará locator e carregamento até 15h.” |
| 4 testes pulados após falha de login | encadeamento impediu execução | “Quatro jornadas não foram avaliadas; não contam como aprovadas e ampliam o risco de cobertura.” |
| duração subiu de 3 para 11 min | sinal, não diagnóstico | “Execução 267% mais lenta; requer repetição controlada. Este teste visual não substitui teste de desempenho.” |

#### Modelo de página executiva

> **Escola Nota10 — Ciclo RC-10 — 03/12/2026**  
> **Estado:** vermelho | **Recomendação:** NO-GO  
> **Escopo:** login, cadastro de aluno, lançamento de notas e boletim; fora do escopo: carga, segurança e mobile.  
> **Resultado:** 30 planejados; 28 executados; 24 passaram; 3 falharam; 1 pulado; cobertura 8/10 requisitos.  
> **Risco principal:** média divergente no boletim (#47, alta), com potencial de decisão escolar incorreta.  
> **Confiança:** média; duas jornadas não cobertas e uma execução afetada por perfil indisponível.  
> **Para liberar:** corrigir e retestar #47; executar regressão de notas/boletim; testar os 2 requisitos faltantes.  
> **Decisão solicitada:** manter release em homologação; reavaliar em 04/12 às 14h.  
> **Evidências:** [HTML da execução] · [Issues] · [matriz requisito × caso].

---

## 5. Métricas e gráficos simples

### 5.1 Taxa de aprovação

Escolha e declare o denominador:

`taxa de aprovação dos executados = passados / executados × 100`  

onde `executados = passados + falhos`. Pulados/não executados ficam fora **mas aparecem separadamente**.

Exemplo: 24 passaram, 3 falharam e 3 não foram executados.  
Taxa dos executados = `24 / (24 + 3) × 100 = 88,9%`.  
Progresso de execução = `27 / 30 × 100 = 90%`.

Não escrever “90% aprovado”: isso confunde progresso com qualidade. Tampouco use taxa alta para esconder um único defeito crítico.

### 5.2 Cobertura de requisitos

`cobertura = requisitos com pelo menos um teste executado / requisitos no escopo × 100`

Exemplo: 8 requisitos com execução em 10 no escopo = 80%. Para maior rigor, use matriz:

| Requisito Escola Nota10 | Caso(s) | Execução | Evidência | Defeito |
|---|---|---|---|---|
| RN-01 autenticar usuário | CT-01, CT-02 | passou | HTML E10 | — |
| RN-07 calcular média | CT-15, CT-16 | falhou | screenshot E10-15 | #47 |
| RN-09 fechar ano letivo | CT-22 | não executado | — | risco R-03 |

Ter caso escrito não equivale a cobertura executada. E “um teste por requisito” não mede profundidade, combinações, risco ou qualidade do caso.

### 5.3 Defeitos por severidade

Severidade é impacto; prioridade é ordem/urgência de correção. Uma escala didática:

- **Crítica:** impede operação essencial, perda/corrupção séria, segurança grave, sem contorno aceitável.
- **Alta:** função importante incorreta, forte impacto, contorno difícil.
- **Média:** impacto limitado, contorno viável.
- **Baixa:** cosmético ou pequena inconsistência sem impedir a tarefa.

Exemplo de distribuição aberta: 0 crítica, 1 alta, 2 médias, 3 baixas. Apresentar contagem, não uma “média de severidade” artificial. Na Issue, usar rótulos acordados (`severity:critical`, `high`, `medium`, `low`) e não classificar pelo tom emocional.

### 5.4 Gráficos adequados

1. **Barra empilhada de resultados:** passou/falhou/pulou; exibe volume e composição.
2. **Barras de defeitos por severidade:** quatro categorias ordenadas; melhor que pizza para comparar.
3. **Tabela/matriz de cobertura:** preferível quando há poucos requisitos e o gestor precisa saber *quais* faltam.

Exemplo textual para o quadro:

```text
Resultados (30 planejados)
Passou  ████████████████████████ 24
Falhou  ███                       3
Pulou   ███                       3

Defeitos abertos
Crítica                           0
Alta    █                         1
Média   ██                        2
Baixa   ███                       3
```

**Regras de honestidade visual:** começar eixo em zero para barras; mostrar números; não usar 3D; manter cores e definições; informar período/filtro; usar texto/ícone além de verde/vermelho; registrar fonte dos dados.

### 5.5 Métrica sem contexto vira vaidade

- 95% de aprovação não autoriza go se o 5% contém o cálculo de média.
- zero defeitos pode significar qualidade, teste fraco ou baixa cobertura.
- muitas Issues podem indicar boa detecção, produto instável ou duplicação.
- duração do teste visual não é, por si, tempo de resposta do produto.
- automação executa verificações; a análise humana interpreta risco.

---

## 6. Normalização: mapa das normas e certificações

### 6.1 Norma não é lei, método único ou certificação pessoal

Uma norma cria linguagem, processos, modelos e critérios compartilháveis. A obrigação de adotá-la depende de contrato, regulação, política ou decisão organizacional. A certificação CTFL avalia conhecimento de uma pessoa; não “certifica o software” nem prova conformidade com a ISO 29119.

### 6.2 Série ISO/IEC/IEEE 29119 — Partes 1 a 5

| Parte vigente internacional | Papel | Aplicação no Escola Nota10 |
|---|---|---|
| [29119-1:2022 — Conceitos gerais](https://www.iso.org/standard/81291.html) | conceitos e vocabulário comum | diferenciar resultado, defeito, risco, reteste, regressão |
| [29119-2:2021 — Processos de teste](https://www.iso.org/standard/79428.html) | governar, gerenciar e implementar processos de teste | planejar, monitorar, controlar, executar e concluir o ciclo |
| [29119-3:2021 — Documentação de teste](https://www.iso.org/standard/79429.html) | modelos de documentação resultantes dos processos | plano, caso, log, resultado, status e conclusão adaptados ao projeto |
| [29119-4:2021 — Técnicas de teste](https://www.iso.org/standard/79430.html) | técnicas de projeto/implementação dos testes | particionamento, valor-limite, tabela de decisão etc., mesmo que a execução seja visual |
| [29119-5:2024 — Teste orientado por palavras-chave](https://www.iso.org/standard/87233.html) | abordagem, frameworks, ferramentas, intercâmbio e hierarquia de palavras-chave | relacionar comandos visuais reutilizáveis a ações de negócio, sem afirmar conformidade automática do DEV CODE |

A própria ISO resume a relação: processos no centro (Parte 2), documentação como saída (Parte 3), técnicas separadas (Parte 4) e conceitos comuns (Parte 1) ([visão oficial da série](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html)).

> **Cuidado de versão:** não chamar toda a série de “29119:2021”. Cada parte tem seu próprio ano. Há ainda relatórios técnicos e partes adicionais, mas o recorte solicitado aqui é 1–5.

### 6.3 ISO/IEC 25010: modelo da qualidade

A [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) define um modelo de qualidade de produto com **nove** características. A edição 2011 tinha oito; em 2023, “usabilidade” foi reorganizada como capacidade de interação, “portabilidade” como flexibilidade, e segurança operacional (*safety*) tornou-se característica própria.

| Característica (tradução didática) | Pergunta para o Escola Nota10 | Possível evidência |
|---|---|---|
| Adequação funcional | faz as funções completas, corretas e apropriadas? | cálculo de média esperado × obtido |
| Eficiência de desempenho | responde e usa recursos dentro de limites? | requer teste específico; duração do robô é apenas indício |
| Compatibilidade | coexiste e troca informação? | navegador/integração definidos no escopo |
| Capacidade de interação | usuário reconhece, aprende, opera e evita erros? | mensagens, rótulos, fluxo de lançamento |
| Confiabilidade | permanece disponível e recupera-se? | repetição, recuperação após queda |
| Segurança | protege confidencialidade, integridade, autenticidade etc.? | controle de acesso por perfil; teste dedicado |
| Manutenibilidade | é analisável, modificável, modular e testável? | não é concluída apenas pela interface externa |
| Flexibilidade | adapta, escala, instala e pode ser substituído? | navegadores/resoluções e implantação, conforme requisito |
| Segurança operacional (*safety*) | evita estados que causem dano a pessoas/ambiente? | analisar se aplicável ao domínio; não confundir com cibersegurança |

As características ajudam a descobrir perguntas e requisitos; não autorizam concluir “compatibilidade aprovada” se só houve Chrome, nem “segurança aprovada” porque o login funcionou.

### 6.4 IEEE 829: referência histórica

O IEEE 829 foi muito influente na estruturação de documentos de teste (plano, especificações, logs, incidentes e resumo). Contudo, o [IEEE 829-2008 consta como **superseded**](https://standards.ieee.org/ieee/1187/3787/) pelas primeiras edições da série ISO/IEC/IEEE 29119. Pode ser ensinado como história e origem de muitos templates, não como principal norma vigente.

### 6.5 ABNT NBR: equivalência e cautela

No Brasil, uma norma internacional adotada recebe designação **ABNT NBR ISO/IEC** ou **ABNT NBR ISO/IEC/IEEE**, com ano próprio da publicação brasileira. “Equivalente” significa adoção nacional do conteúdo indicado, mas a edição brasileira pode não acompanhar imediatamente a revisão internacional.

- Há registro da **ABNT NBR ISO/IEC/IEEE 29119-1:2014**, em português, correspondente à primeira edição internacional ([registro bibliográfico](https://www.dinmedia.de/en/standard/abnt-nbr-iso-iec-ieee-29119-1/215178688)).
- É citada academicamente a **ABNT NBR ISO/IEC 25010:2011**, correspondente ao modelo de oito características daquela edição; isso não a torna automaticamente equivalente à ISO/IEC 25010:2023.
- Para compra, contrato, auditoria ou citação formal, consultar o [Catálogo ABNT](https://www.abntcatalogo.com.br/) pelo número e confirmar **título, ano, situação e eventual substituta**. Não acrescentar “NBR” à edição ISO mais recente sem verificar a adoção nacional.

Formulação segura em aula: “A referência internacional vigente consultada é ISO/IEC 25010:2023; a edição ABNT disponível deve ser confirmada no catálogo oficial.”

### 6.6 ISTQB/BSTQB CTFL

O ISTQB mantém o esquema internacional; o BSTQB é o *member board* brasileiro e disponibiliza material/exame em português. Na [página oficial CTFL do BSTQB](https://bstqb.online/index.php/ctfl), o exame v4.0 tem, na consulta realizada, nenhum pré-requisito, 40 questões de múltipla escolha, 60 minutos e aprovação com 26/40. O capítulo 5 cobre métricas, relatórios, comunicação de status e defeitos — conexão direta com esta aula.

**Valor:** vocabulário comum, estrutura de estudo, sinal de conhecimento fundamental.  
**Limite:** certificação não substitui portfólio, prática, comunicação, investigação, conhecimento do produto ou capacidade técnica. O [ISTQB descreve trilhas posteriores](https://istqb.org/help/certifications-2/) em níveis avançados, Agile e especialidades.

---

## 7. Erros comuns e como comunicar resultados ruins

### 7.1 Erros frequentes no relatório

| Erro | Consequência | Correção |
|---|---|---|
| colar o HTML e chamar de relatório gerencial | excesso de detalhe e ausência de decisão | sintetizar impacto, risco e ação; manter HTML como anexo |
| omitir fora do escopo/pulados | falsa sensação de aprovação | apresentar lacunas e risco residual |
| contar falha de script como bug | métricas contaminadas e conflito | classificar causa antes da Issue |
| dizer “100% testado” | afirmação não demonstrável | declarar requisitos/casos/ambientes cobertos |
| severidade sem definição | disputa subjetiva | escala acordada, baseada em impacto |
| usar só porcentagem | esconde volume e criticidade | numerador/denominador + defeitos relevantes |
| sem build/ambiente | resultado irreproduzível | identificação mínima obrigatória |
| screenshot sem contexto | evidência fraca ou exposição de dados | passos, esperado/obtido, horário; mascarar dados |
| recomendação vaga (“avaliar”) | ninguém sabe o que decidir | go/no-go condicionado a critérios |
| linguagem acusatória | defensividade e perda de confiança | fatos observáveis, impacto e colaboração |
| dashboard arco-íris | leitura ambígua/inacessível | rótulos, números, legenda e poucas cores |
| Issue duplicada ou sem vínculo | retrabalho e rastreabilidade quebrada | pesquisar antes; linkar caso, execução e requisito |

O GitHub recomenda Issues para rastrear ideias, feedback, tarefas e bugs; campos, labels e formulários podem padronizar a coleta ([documentação oficial do GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)).

### 7.2 Como dar uma notícia ruim

Estrutura em seis movimentos:

1. **Contexto:** release, escopo e momento.
2. **Fato:** observado, quantificado, sem adjetivo dramático.
3. **Impacto:** usuário/processo/requisito afetado.
4. **Incerteza:** o que ainda não se sabe e confiança da evidência.
5. **Recomendação:** decisão proporcional ao risco.
6. **Plano:** ação, responsável, prazo e próxima atualização.

Exemplo:

> “Na RC-10, ao executar o caso CT-16 em Chrome 131, a média exibida foi 5,0 quando a regra esperava 7,0; repetimos com a mesma massa e anexamos evidência à #47. Isso pode levar a decisão escolar incorreta. Ainda verificaremos se o erro ocorre em todas as turmas. Recomendamos manter em homologação, corrigir #47 e retestar notas/boletim. Desenvolvimento responde até 11h; QA atualiza o status às 14h.”

**Inteligência emocional aplicada:** respirar e checar fatos antes de anunciar; separar pessoa de problema; ouvir a explicação técnica sem abandonar evidência; admitir incerteza; não suavizar risco para evitar desconforto; oferecer opções, não culpa.

**Feedback SBI para o trabalho da equipe:** Situação (“na execução RC-10”), Comportamento observável (“a Issue não registrou o resultado esperado”) e Impacto (“o desenvolvedor não conseguiu reproduzir”). Depois, pedido concreto: “inclua esperado/obtido e link do HTML”.

---

## 8. Projeto final — estrutura, entrega e avaliação

### 8.1 Desafio

Cada equipe assume a qualidade de uma release candidata do Escola Nota10. Deve planejar, projetar, executar no DEV CODE, investigar, registrar defeitos no GitHub, consolidar resultados e recomendar uma decisão baseada em evidências.

### 8.2 Pacote de entrega

```text
/projeto-final-equipe-X
  README.md
  plano-de-teste.md
  matriz-rastreabilidade.csv (ou tabela no README)
  casos-de-teste/                 # export/formato disponível
  evidencias/
    relatorio-dev-code.html
    screenshots/                 # somente se não embutidas; sem dados sensíveis
  relatorio-conclusao.md (ou PDF)
  apresentacao.pdf (ou link)
  links-issues.md
```

Se o DEV CODE não exportar casos, documentar nome, objetivo, pré-condição, dados, passos/ações, resultado esperado, requisito, prioridade e estado. Não alterar o HTML de evidência; registrar hash/commit se a turma já dominar o conceito.

### 8.3 Fluxo obrigatório

1. **Plano:** objetivo, escopo/fora, riscos, ambiente, papéis, cronograma, critérios de entrada/saída.
2. **Requisitos e riscos:** numerar e priorizar jornadas do Nota10.
3. **Casos:** cobrir caminho principal e pelo menos alternativas/limites relevantes.
4. **Execução DEV CODE:** registrar build, dados, perfil, navegador, data e resultado.
5. **Validação:** classificar falha de produto, teste, ambiente ou inconclusiva.
6. **Issues:** um defeito reproduzível por Issue, salvo decisão explícita; título, contexto, passos, esperado, obtido, severidade, evidência e vínculos.
7. **Rastreabilidade:** requisito ↔ risco ↔ caso ↔ execução ↔ Issue.
8. **Relatório:** resumo executivo, métricas, desvios, riscos residuais, recomendação e ações.
9. **Revisão por pares:** outra dupla tenta entender/reproduzir uma Issue e contesta a recomendação.
10. **Apresentação de 10 min:** defender decisão, não narrar cada clique.

### 8.4 Critérios de saída sugeridos

- 100% dos requisitos de risco alto com ao menos um teste executado;
- 100% dos casos críticos executados;
- nenhum defeito crítico aberto;
- defeitos altos corrigidos ou formalmente aceitos pelo dono do risco;
- resultados inconclusivos e pulados com tratamento definido;
- evidência e rastreabilidade auditáveis.

São critérios didáticos: a equipe pode propor outros, mas deve fazê-lo **antes** de conhecer os resultados e justificar pelo risco.

### 8.5 Roteiro da apresentação (10 min)

| Tempo | Conteúdo |
|---:|---|
| 0:00–1:00 | produto, release, objetivo e escopo |
| 1:00–2:30 | estratégia, riscos e ambiente |
| 2:30–4:00 | casos e rastreabilidade |
| 4:00–6:00 | execução, métricas e gráficos |
| 6:00–7:30 | 1–2 defeitos decisivos e evidências |
| 7:30–9:00 | riscos residuais e go/go condicionado/no-go |
| 9:00–10:00 | próximos passos, lição e decisão solicitada |

### 8.6 Rubrica analítica — 100 pontos

| Critério | Peso | Excelente | Adequado | Em desenvolvimento | Insuficiente |
|---|---:|---|---|---|---|
| Plano, risco e escopo | 15 | 13–15: objetivo, inclusões/exclusões, ambiente, critérios e riscos coerentes | 10–12: quase completo; pequenas lacunas | 6–9: genérico ou critérios tardios | 0–5: ausente/incoerente |
| Casos e cobertura | 15 | 13–15: casos claros, dados, esperado e variações priorizadas | 10–12: caminho principal sólido | 6–9: ambiguidade/lacunas relevantes | 0–5: não reproduzível |
| Execução e evidências DEV CODE | 15 | 13–15: configuração e resultados íntegros; falhas validadas | 10–12: evidência suficiente com pequenas lacunas | 6–9: evidência parcial | 0–5: resultado não confiável |
| GitHub Issues | 10 | 9–10: reproduzíveis, severidade/impacto e links corretos | 7–8: úteis, pequenos campos ausentes | 4–6: vagas/duplicadas | 0–3: ausentes ou sem prova |
| Rastreabilidade e organização | 10 | 9–10: cadeia completa e navegável | 7–8: maioria vinculada | 4–6: vínculos manuais incompletos | 0–3: não há cadeia |
| Relatório, métricas e normalização | 20 | 18–20: síntese gerencial, fórmulas honestas, desvios/riscos e uso pertinente das normas | 14–17: completo, interpretação limitada | 8–13: lista dados, mas não sustenta decisão | 0–7: contraditório/ausente |
| Recomendação e pensamento analítico | 10 | 9–10: decisão proporcional, contrapontos e condições mensuráveis | 7–8: decisão coerente | 4–6: decisão pouco justificada | 0–3: opinião sem evidência |
| Apresentação e socioemocionais | 5 | 5: 10 min, participação equilibrada, clareza, autonomia e resposta respeitosa | 4: boa comunicação | 2–3: leitura/tempo/participação irregular | 0–1: não comunica/conduta inadequada |

**Regra de integridade:** evidência fabricada, alteração enganosa do HTML ou omissão consciente de falha deve ser tratada conforme a política escolar e impede nota máxima nos critérios relacionados. Erro admitido e corrigido durante a revisão demonstra aprendizagem e autogestão.

### 8.7 Avaliação socioemocional observável

- **Pensamento analítico:** diferencia sintoma, causa e impacto; testa hipóteses; não força conclusão.
- **Autogestão:** organiza arquivos, prazos e versionamento; sinaliza bloqueio cedo.
- **Autonomia:** consulta fontes, investiga e propõe ação antes de escalar, sem esconder dúvida.
- **Inteligência emocional:** comunica falha sem culpa, recebe contestação e muda de posição diante de evidência melhor.

---

## 9. Caminhos de carreira em QA no Brasil

A CBO brasileira reconhece **Analista de testes de tecnologia da informação — 2124-30**, incluindo “analista de testes automatizados de TI” como sinônimo em lista oficial ([CBO 2002, Governo Federal](https://www.gov.br/cultura/pt-br/assuntos/noticias/minc-lanca-consulta-publica-para-atualizar-regulamentacao-das-profissoes-do-setor-cultural/cbo2002_lista.pdf/@@download/file#page=23)). CBO identifica ocupações; não é, por si, regulamentação profissional nem promessa de vaga/salário.

### 9.1 Trilhas possíveis

- **QA/testador funcional:** exploração, casos, requisitos, evidências, defeitos e aceite.
- **Analista de testes/QA Engineer:** estratégia, risco, API, banco, integração, automação e CI/CD.
- **SDET/engenharia de automação:** código de teste, arquitetura de framework, confiabilidade de suítes e observabilidade.
- **Especialista:** desempenho, segurança, acessibilidade, mobile, dados/IA, usabilidade ou domínio (financeiro, industrial, saúde).
- **Liderança:** QA Lead, Test Manager, Quality Engineering Lead; processo, pessoas, risco e indicadores.
- **Qualidade como competência transversal:** PO/BA, desenvolvimento, DevOps/SRE, suporte e auditoria também se beneficiam da mentalidade de teste.

### 9.2 Ponte de aprendizagem após o DEV CODE

1. consolidar teste baseado em risco, técnicas e comunicação;
2. aprender HTTP/API, SQL básico, Git/GitHub e DevTools;
3. estudar lógica e uma linguagem (JavaScript/TypeScript, Java, Python ou a usada pelas vagas-alvo);
4. migrar conceitos do gravador visual para Playwright, Cypress ou Selenium: locator, espera, asserção, dados e Page Object;
5. integrar testes a pipeline e ler logs;
6. construir portfólio ético: plano, casos, Issues, relatório e código, sem dados de empresa;
7. usar CTFL como complemento, não substituto da prática.

O [CTFL v4.0.1](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=10) apresenta progressão para níveis avançados e especialidades como automação, IA, desempenho, usabilidade, segurança e mobile. Para buscar vagas, compare requisitos reais de 15–20 anúncios na sua região/remoto e monte uma matriz de lacunas; títulos variam muito entre empresas.

### 9.3 Portfólio final sugerido

Publicar, quando autorizado, uma versão sanitizada deste projeto: README com contexto e decisão, matriz de rastreabilidade, casos sem credenciais, Issues exemplares, dashboard simples, relatório executivo e reflexão “o que eu mudaria”. O diferencial não é quantidade de screenshots, mas a cadeia lógica que leva de requisito a decisão.

---

## 10. Atividades prontas para aplicação

### Atividade A — Semáforo contestável (10 min)

Apresente: “29/30 passaram; 1 falhou no cálculo da média”. Os grupos escolhem verde/amarelo/vermelho e precisam declarar: impacto, evidência faltante, decisão e condição de saída. Fechamento: porcentagem não substitui análise de risco.

### Atividade B — Detetive do HTML (25 min)

Entregue um relatório do DEV CODE com uma falha real, uma de locator e três pulados em cascata. Cada equipe classifica, informa confiança e decide quais Issues abrir. Pontuar justificativa, não coincidência com um gabarito oculto.

### Atividade C — Tradução executiva (25 min)

Forneça log e screenshots. Limite de 600 caracteres: estado, impacto, risco, recomendação, ação/dono/prazo. Troca entre duplas: o leitor deve responder “o que aconteceu?”, “posso liberar?” e “o que falta?”.

### Atividade D — Auditoria de rastreabilidade (20 min)

Uma equipe sorteia um requisito da outra e percorre requisito → caso → execução → Issue/resultado → conclusão. Cada elo ausente gera uma ação, não apenas desconto.

---

## 11. Quiz — 15 questões

### 1. Qual é a principal finalidade do relatório de progresso?

A) Certificar que o software não tem defeitos  
B) Apoiar monitoramento e ajustes enquanto o teste ocorre  
C) Substituir as Issues  
D) Guardar apenas screenshots

### 2. Qual item é mais característico de um relatório de conclusão?

A) Próxima execução do dia  
B) Teclas usadas no gravador  
C) Avaliação contra critérios de saída e riscos não mitigados  
D) Senha do usuário de teste

### 3. O DEV CODE informa 24 passados, 3 falhos e 3 pulados. Qual é a taxa de aprovação entre os executados?

A) 80%  
B) 88,9%  
C) 90%  
D) 24%

### 4. O que fazer primeiro diante de “element not found”?

A) Abrir defeito crítico automaticamente  
B) Marcar o caso como passado  
C) Investigar produto, locator, timing, estado, ambiente e dados  
D) Excluir o caso

### 5. Um caso pulado deve ser tratado como:

A) Aprovado  
B) Falho do produto em todos os casos  
C) Não executado/bloqueado, com motivo e risco explícitos  
D) Irrelevante para cobertura

### 6. Qual fórmula representa cobertura executada de requisitos?

A) Issues fechadas / Issues abertas  
B) Requisitos com pelo menos um teste executado / requisitos no escopo  
C) Passos passados / screenshots  
D) Tempo previsto / tempo real

### 7. Severidade e prioridade são, respectivamente:

A) impacto e ordem/urgência de tratamento  
B) prazo e custo  
C) cor e responsável  
D) probabilidade e cobertura

### 8. Qual parte da ISO/IEC/IEEE 29119 trata de documentação de teste?

A) Parte 1  
B) Parte 2  
C) Parte 3  
D) Parte 5

### 9. Qual parte trata das técnicas de teste?

A) Parte 2  
B) Parte 3  
C) Parte 4  
D) Parte 5

### 10. Na ISO/IEC 25010:2023, quantas características de qualidade do produto existem?

A) 6  
B) 8  
C) 9  
D) 12

### 11. Sobre IEEE 829, a afirmação correta é:

A) É a única norma vigente de testes  
B) Foi superada pela série ISO/IEC/IEEE 29119, mas tem valor histórico  
C) É uma certificação individual  
D) Trata somente de desempenho

### 12. Quando é correto escrever “ABNT NBR ISO/IEC 25010:2023”?

A) Sempre que a ISO publicar uma edição  
B) Quando um blog usar esse nome  
C) Somente após confirmar no catálogo ABNT a adoção e o ano nacional  
D) Nunca existe adoção brasileira

### 13. Qual recomendação é melhor formulada?

A) “Parece ruim; não gostei”  
B) “QA proíbe a release”  
C) “No-go até corrigir #47 e passar reteste de notas/boletim; reavaliar amanhã às 14h”  
D) “29 casos passaram, então go”

### 14. Qual cadeia oferece melhor rastreabilidade?

A) Screenshot → opinião  
B) Requisito → caso → execução/evidência → Issue → conclusão  
C) Issue → cor  
D) Caso → senha → gestor

### 15. Ao comunicar um resultado ruim, a melhor postura é:

A) ocultar incertezas para transmitir segurança  
B) apontar quem errou  
C) apresentar fato, impacto, incerteza, recomendação e plano com dono/prazo  
D) enviar apenas o HTML

### Gabarito comentado

1. **B** — status existe para apoiar controle e adaptação.  
2. **C** — conclusão compara resultados a objetivos/saída e declara riscos.  
3. **B** — `24 / (24 + 3) = 88,9%`; pulados são mostrados separadamente.  
4. **C** — a mensagem é sintoma; a causa precisa ser investigada.  
5. **C** — não há evidência de aprovação; a lacuna gera risco.  
6. **B** — exige requisito no escopo e evidência de execução.  
7. **A** — severidade mede impacto; prioridade orienta tratamento.  
8. **C** — Parte 3: documentação.  
9. **C** — Parte 4: técnicas.  
10. **C** — nove na edição 2023.  
11. **B** — é referência histórica, formalmente superada.  
12. **C** — adoção brasileira não deve ser presumida.  
13. **C** — condição mensurável, escopo de reteste e momento de decisão.  
14. **B** — conecta necessidade, verificação, evidência, defeito e decisão.  
15. **C** — transparência e ação preservam confiança sem esconder risco.

---

## 12. Fontes verificadas e leituras recomendadas

Fontes consultadas em 03/12/2026. Links institucionais foram priorizados; páginas de catálogo podem exigir compra para acesso ao texto integral.

1. ISO. [ISO/IEC/IEEE 29119 series — visão geral oficial](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html).
2. ISO. [ISO/IEC/IEEE 29119-1:2022 — General concepts](https://www.iso.org/standard/81291.html).
3. ISO. [ISO/IEC/IEEE 29119-2:2021 — Test processes](https://www.iso.org/standard/79428.html).
4. ISO. [ISO/IEC/IEEE 29119-3:2021 — Test documentation](https://www.iso.org/standard/79429.html).
5. ISO. [ISO/IEC/IEEE 29119-4:2021 — Test techniques](https://www.iso.org/standard/79430.html).
6. ISO. [ISO/IEC/IEEE 29119-5:2024 — Keyword-driven testing](https://www.iso.org/standard/87233.html).
7. ISO. [ISO/IEC 25010:2023 — Product quality model](https://www.iso.org/standard/78176.html).
8. IEEE Standards Association. [IEEE 829-2008 — status superseded e histórico](https://standards.ieee.org/ieee/1187/3787/).
9. ISTQB. [Certified Tester Foundation Level Syllabus v4.0.1](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf).
10. BSTQB. [CTFL — material e ficha do exame em português](https://bstqb.online/index.php/ctfl).
11. ISTQB. [Portfólio de certificações](https://istqb.org/help/certifications-2/).
12. GitHub Docs. [About Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues).
13. Governo Federal. [CBO 2002 — lista com Analista de testes de TI, código 2124-30](https://www.gov.br/cultura/pt-br/assuntos/noticias/minc-lanca-consulta-publica-para-atualizar-regulamentacao-das-profissoes-do-setor-cultural/cbo2002_lista.pdf/@@download/file#page=23).
14. DIN Media. [Registro da ABNT NBR ISO/IEC/IEEE 29119-1:2014](https://www.dinmedia.de/en/standard/abnt-nbr-iso-iec-ieee-29119-1/215178688).
15. ABNT. [Catálogo de normas](https://www.abntcatalogo.com.br/) — confirmar edição, situação e adoção brasileira antes de citação formal.

### Síntese para o professor

O ponto central da última aula é mudar a pergunta de **“o robô ficou verde?”** para **“que decisão as evidências sustentam, com qual confiança e qual risco restante?”**. O HTML do DEV CODE é uma fonte técnica; o relatório de teste é a interpretação rastreável; a norma organiza a prática; e a comunicação transforma qualidade em decisão responsável.
