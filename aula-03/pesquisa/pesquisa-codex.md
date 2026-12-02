# Testes de integração, de sistema e de aceitação

**Público-alvo:** estudantes de curso técnico em Desenvolvimento de Sistemas  
**Objetivo:** compreender como verificar conexões entre partes, o produto completo e sua adequação às necessidades reais do usuário.  
**Data da pesquisa:** 2 de dezembro de 2026

---

## 1. Visão geral: níveis, não “tipos” de teste

Um **nível de teste** indica o tamanho e o foco do objeto testado. Um **tipo de teste** indica a característica avaliada: funcionalidade, desempenho, segurança, usabilidade etc. Assim, é possível fazer teste funcional e teste de segurança tanto em uma API integrada quanto no sistema completo.

A norma [ISO/IEC/IEEE 29119-1:2022](https://www.iso.org/obp/ui#iso:std:iso-iec-ieee:29119:-1:ed-2:v1:en) apresenta, entre os níveis comuns, componente, integração, sistema, integração de sistemas e aceitação. A série 29119 pretende oferecer conceitos, processos, documentação e técnicas de teste aplicáveis a diferentes organizações, domínios e ciclos de vida. Suas partes centrais são: conceitos e vocabulário (Parte 1), processos (Parte 2), documentação (Parte 3) e técnicas (Parte 4), conforme a [página oficial da série](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html).

O [ISTQB CTFL 4.0.1, seção 2.2.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=28), separa cinco níveis: componente, integração de componentes, sistema, integração de sistemas e aceitação. Neste relatório, o teste de componente aparece apenas como referência; o foco está nos quatro últimos.

Uma frase para memorizar:

- **Integração de componentes:** “as partes conversam corretamente dentro da aplicação?”
- **Integração de sistemas:** “nosso sistema conversa corretamente com outros sistemas e serviços?”
- **Sistema:** “o produto completo cumpre requisitos funcionais e não funcionais?”
- **Aceitação:** “o produto resolve a necessidade do negócio e está pronto para uso/implantação?”

> O mesmo cenário pode atravessar níveis. Cadastrar um pedido pode ser verificado na integração entre rota e banco, no sistema completo pelo navegador e, na aceitação, como evidência de que uma regra de negócio foi satisfeita. O que muda é o objetivo, a base de teste, o ambiente e quem julga o resultado.

---

## 2. Teste de integração

### 2.1 Definição e objetivos

Martin Fowler define testes de integração como aqueles que determinam se unidades de software desenvolvidas separadamente funcionam corretamente quando conectadas. Ele distingue testes de integração **estreitos**, focados somente no código de comunicação e frequentemente usando dublês, de testes **amplos**, que ativam serviços reais e mais infraestrutura ([IntegrationTest](https://martinfowler.com/bliki/IntegrationTest.html)).

No CTFL 4.0.1 há duas escalas:

1. **Integração de componentes:** interfaces e interações entre componentes internos, módulos, classes, camadas ou subsistemas.
2. **Integração de sistemas:** interfaces entre o sistema sob teste e outros sistemas ou serviços externos, preferencialmente em ambiente semelhante ao operacional.

Objetivos típicos:

- detectar incompatibilidades de formato, protocolo, esquema, versão e unidade de medida;
- verificar fluxo de dados, chamadas, retornos, exceções e efeitos colaterais;
- confirmar persistência e transações entre aplicação e banco;
- avaliar tratamento de indisponibilidade, atraso, repetição e respostas inválidas;
- verificar contratos entre consumidor e provedor;
- localizar defeitos nas fronteiras, onde pressupostos de equipes diferentes se encontram.

### 2.2 Quem executa, ambiente e base de teste

**Quem executa:** normalmente desenvolvedores realizam integração de componentes; desenvolvedores, profissionais de QA/teste e equipes responsáveis por integrações realizam integração de sistemas. O CTFL recomenda combinar níveis de independência: desenvolvedores em componente/integração de componentes, equipe de teste em sistema/integração de sistemas e representantes do negócio em aceitação.

**Ambiente:** pode variar de um processo local com banco em memória a um ambiente dedicado com APIs, filas, banco, autenticação e rede. Para integração de sistemas, deve representar versões, protocolos, configuração e segurança do ambiente operacional. Serviços caros, instáveis ou de terceiros podem ser substituídos por stubs ou simuladores, desde que sua fidelidade seja verificada.

**Base de teste:** arquitetura, design técnico, contratos de interface, esquema OpenAPI/JSON Schema, modelo de dados, diagramas de sequência, mensagens de fila, documentação de protocolo, requisitos de integração e regras de erro/repetição.

### 2.3 Estratégias de integração

#### Big bang

Todos ou quase todos os componentes são conectados de uma vez e testados como conjunto.

- **Vantagem:** pouca preparação de stubs e drivers quando tudo já está pronto.
- **Risco:** defeitos aparecem juntos, a causa é difícil de isolar e o feedback chega tarde.
- **Uso razoável:** sistemas pequenos e simples; não é boa escolha para arquitetura grande ou crítica.

#### Incremental top-down (de cima para baixo)

Começa pelos componentes de alto nível, como interface/controladores/orquestradores, e incorpora progressivamente camadas inferiores.

- Componentes inferiores ainda ausentes são substituídos por **stubs**.
- Valida cedo o fluxo de negócio e a arquitetura de controle.
- Pode exigir muitos stubs; detalhes de infraestrutura real entram mais tarde.

Exemplo: testar `POST /pedidos` com um repositório simulado; depois integrar o repositório e o SQLite; por fim, integrar pagamento e estoque.

#### Incremental bottom-up (de baixo para cima)

Começa por componentes de infraestrutura e serviços de baixo nível, depois sobe para os orquestradores e a interface.

- Componentes superiores ainda ausentes são substituídos por **drivers**.
- Valida cedo banco, acesso a dados e serviços utilitários.
- A experiência e o fluxo de negócio completo aparecem mais tarde.

Exemplo: testar primeiro o repositório SQLite por meio de um pequeno programa driver; depois integrar serviço de pedidos e, por último, a rota HTTP.

#### Sanduíche (híbrida)

Combina top-down e bottom-up em paralelo, encontrando-se em uma camada intermediária.

- Reduz o tempo total em equipes que trabalham em paralelo.
- Usa stubs nas fronteiras inferiores do ramo top-down e drivers nas superiores do ramo bottom-up.
- Exige planejamento claro para que a camada de encontro e os contratos permaneçam compatíveis.

### 2.4 Stubs, drivers e outros dublês

- **Stub:** implementação simplificada de um componente chamado pelo objeto sob teste. Devolve respostas programadas. Ex.: serviço de pagamento retorna “aprovado”.
- **Driver:** programa/componente que chama o objeto sob teste quando o chamador real ainda não existe. Ex.: script que invoca diretamente o repositório.
- **Mock:** dublê que também verifica interações esperadas, como “foi chamado uma vez com este valor”.
- **Fake:** implementação funcional simplificada, como banco em memória ou repositório em dicionário.

Stubs e drivers permitem avançar incrementalmente, mas não provam que o componente real terá o mesmo comportamento. Fowler recomenda testes de contrato para verificar a fidelidade dos dublês ([ContractTest](https://martinfowler.com/bliki/ContractTest.html)).

### 2.5 Teste de API

Um teste de API chama a interface programática sem passar pela interface gráfica. Para uma API HTTP, verifique pelo menos:

- método e rota (`GET`, `POST`, `PUT`, `DELETE`);
- código de status (`200`, `201`, `400`, `401`, `404`, `409`, `500`);
- cabeçalhos e tipo de conteúdo;
- corpo e esquema da resposta;
- validações de entrada e mensagens de erro;
- autenticação e autorização;
- idempotência quando aplicável;
- persistência, transações e efeitos colaterais;
- tempo limite, repetição e comportamento diante de dependência indisponível.

Teste de API não é automaticamente “teste de integração”: ele pode testar uma unidade isolada por trás de um endpoint ou atravessar várias camadas reais. Classifique pelo **escopo e objetivo**, não pela ferramenta.

### 2.6 Teste de contrato

Um contrato descreve o que um consumidor pode enviar e o que espera receber de um provedor: campos, tipos, códigos, cabeçalhos, regras e compatibilidade. O teste de contrato detecta mudanças como remover um campo obrigatório, trocar número por texto ou alterar um status esperado.

No **contrato dirigido pelo consumidor**, cada consumidor registra as interações de que realmente depende; o provedor verifica essas expectativas em seu pipeline. O [Pact](https://docs.pact.io/) implementa esse modelo. Sua documentação destaca que ele é valioso quando consumidor e provedor estão em desenvolvimento ativo e as equipes controlam ambos os lados; permite descobrir incompatibilidades antes da implantação sem depender de E2E lentos. Não substitui testes funcionais do provedor, desempenho, segurança ou uma pequena quantidade de E2E ([quando usar Pact](https://docs.pact.io/getting_started/what_is_pact_good_for)).

Exemplo conceitual de contrato:

```json
{
  "interacao": "consultar produto existente",
  "requisicao": { "metodo": "GET", "caminho": "/produtos/42" },
  "resposta_esperada": {
    "status": 200,
    "corpo": { "id": 42, "nome": "qualquer texto", "preco": "qualquer número" }
  }
}
```

Teste de contrato responde “a conversa permanece compatível?”. Teste funcional da API responde “o provedor executa corretamente sua regra?”. Teste E2E responde “a jornada funciona com o conjunto implantado?”. São complementares.

---

## 3. Teste de sistema

### 3.1 Definição e objetivos

Teste de sistema avalia o comportamento e as capacidades do sistema ou produto completo. Segundo o [CTFL 4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=29), ele frequentemente inclui tarefas funcionais ponta a ponta e características não funcionais; pode ser executado por equipe independente e tem as especificações do sistema como referência.

Objetivos:

- confirmar requisitos funcionais completos e jornadas críticas;
- avaliar desempenho, confiabilidade, segurança, usabilidade, compatibilidade e outras características de qualidade;
- descobrir comportamentos emergentes que não aparecem em partes isoladas;
- reduzir o risco de regressão antes de liberar o produto.

**Quem executa:** profissionais de teste/QA, desenvolvedores e especialistas de qualidade; uma equipe independente aumenta a chance de encontrar pressupostos não questionados.

**Ambiente:** representativo de produção quanto a versões, navegador, sistema operacional, banco, serviços, dados, rede e configuração. Não precisa ser idêntico, mas diferenças relevantes devem ser conhecidas.

**Base de teste:** requisitos e especificação do sistema, histórias e critérios, casos de uso, riscos, manual do usuário, arquitetura, requisitos legais e características de qualidade.

### 3.2 Ponta a ponta (E2E) e broad-stack

Um teste E2E percorre uma jornada observável por uma interface pública, muitas vezes desde o navegador até API e banco. Fowler usa **broad-stack test** para o teste que exercita a maior parte de uma aplicação; ele encontra defeitos de interação, mas tende a ser mais lento e difícil de manter ([BroadStackTest](https://martinfowler.com/bliki/BroadStackTest.html)).

Exemplo: aluno entra no portal, autentica-se, matricula-se em uma turma, vê confirmação e depois encontra a matrícula em “Minhas turmas”. O cenário atravessa interface, sessão, API, regra e banco.

E2E é valioso para:

- jornadas críticas (login, compra, matrícula, emissão de documento);
- smoke test após implantação;
- compatibilidade real entre as partes;
- riscos que só aparecem com a pilha conectada.

Porém, não deve carregar sozinho toda a cobertura. O [Google Testing Blog, “Just Say No to More End-to-End Tests”](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html), alerta que E2E tende a ser lento, instável e difícil de diagnosticar. A [pirâmide de testes de Fowler](https://martinfowler.com/bliki/TestPyramid.html) recomenda muitos testes pequenos e rápidos, uma camada intermediária de serviços/API e poucos testes amplos pela GUI. A proporção exata depende do contexto; o princípio é colocar cada regra no nível mais barato que ofereça confiança e reservar E2E para fluxos representativos.

### 3.3 Ferramentas de automação web

- **Playwright:** automação moderna para Chromium, Firefox e WebKit; oferece locators, espera automática, contextos isolados, traces e integração com pytest. A [documentação Python](https://playwright.dev/python/docs/writing-tests) recomenda ações e asserções com espera automática.
- **Selenium WebDriver:** padrão amplamente difundido para controlar navegadores; suporta os principais navegadores e várias linguagens. Veja a [documentação oficial](https://www.selenium.dev/documentation/webdriver/getting_started/).
- **Cypress:** executa testes E2E e de componente em navegador, com espera automática, snapshots e controle de rede. Sua [documentação de tipos de teste](https://docs.cypress.io/app/core-concepts/testing-types) define E2E como o fluxo do navegador ao backend e ressalta maior custo de preparação e manutenção.

Escolha não apenas pela sintaxe: considere navegadores, linguagem da equipe, execução paralela, depuração, CI, isolamento, suporte a múltiplas abas/domínios e custo de manutenção.

### 3.4 Boas práticas para E2E confiável

- cubra poucas jornadas críticas, não toda combinação de dados;
- prepare dados por fixture/API, sem depender da ordem de outros testes;
- isole cada teste e limpe o estado;
- use seletores semânticos (`role`, nome acessível, rótulo) ou IDs de teste estáveis;
- evite `sleep`; use esperas e asserções baseadas em condição;
- controle terceiros com dublês quando a integração real não for o objetivo;
- guarde trace, screenshot, vídeo e logs em falhas;
- repita no nível de API/unidade o defeito descoberto por E2E antes de corrigi-lo;
- não confunda “passou uma vez” com confiabilidade: monitore testes intermitentes.

---

## 4. Teste de aceitação

### 4.1 Definição e objetivo

Teste de aceitação é validação: demonstra prontidão para implantação e que o sistema satisfaz necessidades de negócio. Idealmente é executado pelos usuários pretendidos ou representantes autorizados, conforme o [CTFL 4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=29).

**Quem executa:** usuários, cliente, Product Owner, representante do negócio, operações, auditor/regulador ou grupo piloto, conforme a modalidade. QA e desenvolvimento apoiam ambiente, dados e evidências, mas não devem substituir quem tem autoridade para aceitar.

**Ambiente:** ambiente de aceitação/homologação semelhante ao real; alfa pode ocorrer no local do fornecedor; beta ocorre com usuários externos em contexto real ou próximo do real.

**Base de teste:** necessidades de negócio, histórias, critérios de aceitação, processos operacionais, contrato, leis/regulamentos, políticas, riscos, procedimentos e manual do usuário.

### 4.2 Modalidades de aceitação

- **UAT (User Acceptance Testing):** usuários/representantes confirmam que os fluxos apoiam o trabalho e entregam valor.
- **Aceitação operacional:** verifica prontidão para operar: instalação, backup/restauração, monitoramento, suporte, recuperação, migração, segurança operacional e continuidade.
- **Aceitação contratual:** demonstra cumprimento das cláusulas e entregáveis acordados, inclusive níveis de serviço e critérios formais.
- **Aceitação regulatória:** demonstra conformidade com leis, regulamentos e normas aplicáveis; pode envolver auditor ou órgão competente.
- **Alfa:** usuários ou representantes avaliam uma versão pré-lançamento em ambiente controlado do fornecedor/desenvolvedor, com observação próxima.
- **Beta:** grupo limitado de usuários reais utiliza a versão em seu próprio contexto antes do lançamento amplo e fornece feedback sobre falhas e adequação.

Aceitação não significa “testar tudo de novo”. Seu foco é decidir, com evidências e riscos conhecidos, se o produto é aceitável para uma finalidade.

### 4.3 Critérios de aceitação

Critérios de aceitação são condições testáveis que uma história ou entrega deve satisfazer. Bons critérios:

- usam linguagem do domínio;
- são específicos, observáveis e verificáveis;
- incluem cenários positivos, negativos e limites relevantes;
- evitam detalhes de implementação desnecessários;
- permitem decisão clara de aceito/não aceito;
- são acordados antes do desenvolvimento sempre que possível.

Exemplo de história:

> Como estudante, quero cancelar minha matrícula até 24 horas antes da aula para liberar a vaga e não receber falta.

Critérios:

1. Matrícula confirmada pode ser cancelada quando faltam pelo menos 24 horas.
2. A vaga retorna imediatamente à turma.
3. Com menos de 24 horas, o cancelamento é recusado e o motivo é exibido.
4. O estudante recebe confirmação quando o cancelamento é concluído.

### 4.4 BDD e Gherkin

BDD (Behavior-Driven Development) usa exemplos concretos para criar entendimento compartilhado entre negócio, desenvolvimento e teste. Gherkin é uma linguagem estruturada, legível, usada pelo Cucumber. Na [referência oficial do Gherkin](https://cucumber.io/docs/gherkin/reference/):

- **Dado (Given):** contexto inicial/precondição;
- **Quando (When):** evento ou ação;
- **Então (Then):** resultado observável esperado;
- **E/Mas:** melhoram a leitura de passos adicionais;
- **Esquema do Cenário:** executa o mesmo exemplo com linhas de dados.

Gherkin aceita palavras-chave localizadas com `# language: pt`. O texto deve expressar comportamento, não cliques e seletores. Automação é útil, mas a conversa e o acordo sobre exemplos vêm antes dela.

#### Exemplo completo 1 — cancelamento permitido e recusado

```gherkin
# language: pt
Funcionalidade: Cancelamento de matrícula
  Como estudante matriculado
  Quero cancelar uma matrícula dentro do prazo
  Para liberar a vaga e evitar uma falta

  Contexto:
    Dado que a turma "Introdução a APIs" possui 20 vagas
    E que Ana está autenticada
    E que Ana possui matrícula confirmada nessa turma

  Cenário: Cancelar com antecedência suficiente
    Dado que faltam 30 horas para o início da aula
    Quando Ana solicita o cancelamento da matrícula
    Então a matrícula de Ana deve ficar com status "cancelada"
    E a turma deve voltar a ter uma vaga disponível
    E Ana deve visualizar a mensagem "Matrícula cancelada com sucesso"

  Cenário: Recusar cancelamento fora do prazo
    Dado que faltam 12 horas para o início da aula
    Quando Ana solicita o cancelamento da matrícula
    Então a matrícula de Ana deve permanecer com status "confirmada"
    E a quantidade de vagas disponíveis não deve mudar
    E Ana deve visualizar a mensagem "O prazo para cancelamento terminou"
```

#### Exemplo completo 2 — cenário parametrizado de desconto

```gherkin
# language: pt
Funcionalidade: Desconto por quantidade de cursos
  Regra: O desconto depende da quantidade comprada na mesma inscrição

  Esquema do Cenário: Calcular desconto da inscrição
    Dado que cada curso custa R$ 100,00
    E que o estudante selecionou <quantidade> curso(s)
    Quando o sistema calcular o total da inscrição
    Então o desconto deve ser de <percentual>%
    E o total deve ser R$ <total>

    Exemplos:
      | quantidade | percentual | total  |
      | 1          | 0          | 100,00 |
      | 2          | 10         | 180,00 |
      | 3          | 15         | 255,00 |
```

---

## 5. Comparação dos quatro níveis

| Nível | Objeto e pergunta central | Objetivos principais | Quem costuma executar | Ambiente | Base de teste | Defeitos típicos |
|---|---|---|---|---|---|---|
| Integração de componentes | Componentes/camadas internos; “as partes internas conversam?” | Interfaces, fluxo de dados, persistência, exceções | Desenvolvedores; QA técnico | Local/CI, banco em memória, stubs/fakes | Design, arquitetura, interfaces, esquema de dados | Parâmetro errado, transação incompleta, mapeamento incompatível |
| Integração de sistemas | Sistema + sistemas/serviços externos; “os sistemas conversam?” | Protocolos, contratos, autenticação, mensagens, resiliência | Dev, QA, equipes de integração | Dedicado e semelhante ao operacional; simuladores quando necessário | Contratos de API, OpenAPI, mensagens, requisitos de integração | Versão/esquema/unidade incompatível, timeout, autenticação falha |
| Sistema | Produto completo; “o produto atende à especificação?” | Jornadas E2E e requisitos funcionais/não funcionais | QA/teste independente, dev, especialistas | Representativo de produção | Requisitos de sistema, casos de uso, riscos, qualidade | Jornada quebrada, regressão, desempenho, segurança, usabilidade |
| Aceitação | Produto em relação ao negócio/operação/contrato/regulação; “está apto e aceitável?” | Validar necessidade e prontidão; decisão de liberação | Usuários, cliente/PO, operações, auditor/regulador, grupo piloto | Homologação, operacional controlado, alfa ou beta | Necessidades, critérios, contrato, regulamentos, processos | Regra de negócio inadequada, operação inviável, descumprimento formal |

---

## 6. Estudo de caso: Mars Climate Orbiter

### 6.1 Fatos verificados

O Mars Climate Orbiter foi lançado em 11 de dezembro de 1998. Seu sinal foi visto pela última vez aproximadamente às **09:04:52 UTC de 23 de setembro de 1999**, durante a inserção em órbita de Marte. A nave passou por uma trajetória estimada cerca de **170 km abaixo do planejado** e foi provavelmente destruída na atmosfera ou voltou ao espaço heliocêntrico. Esses dados constam do [relatório oficial da Mishap Investigation Board, fase I, de 10 de novembro de 1999](https://discovery.larc.nasa.gov/pdf_files/MCO_report_2.pdf#page=6).

A causa-raiz foi a falha em usar unidades métricas no arquivo de software terrestre “Small Forces”. A documentação da interface exigia impulso em **newton-segundo (N·s)**, mas dados de desempenho dos propulsores foram produzidos em **libra-força-segundo (lbf·s)**. Como **1 lbf ≈ 4,44822 N**, tratar o mesmo número como N·s introduziu erro de fator aproximado 4,45. O erro acumulado afetou as estimativas da trajetória.

Sobre custo, é importante declarar o escopo para não repetir números ambíguos. O [press kit oficial da NASA para as missões de 1998](https://mars.nasa.gov/internal_resources/818/#page=9) informa **US$ 193,1 milhões em desenvolvimento das espaçonaves** e **US$ 42,8 milhões em operações**, totalizando **US$ 235,9 milhões para o conjunto Mars Climate Orbiter + Mars Polar Lander**, sem veículos lançadores nem Deep Space 2. Esse é o número oficial e comparável disponível na fonte; não deve ser apresentado como custo exclusivo do MCO. Valores populares maiores normalmente agregam lançamentos ou outros itens e exigem explicitação de escopo.

### 6.2 Por que é um caso de integração e sistema

Não foi apenas um “erro de conversão”. O relatório lista fatores contribuintes como comunicação inadequada entre elementos do projeto, verificação e validação insuficientes do software terrestre, treinamento e processos de engenharia de sistemas. A documentação especificava a unidade correta; o contrato de interface não foi efetivamente garantido.

Testes que poderiam revelar o problema:

- **contrato de interface:** validar unidade e dimensão física, não apenas tipo numérico;
- **integração consumidor-provedor:** dado um impulso conhecido em lbf·s, confirmar conversão e resultado em N·s;
- **teste metamórfico:** converter uma entrada para outra unidade e exigir resultado físico equivalente;
- **sistema/E2E:** executar a cadeia completa de telemetria, arquivo, modelo de trajetória e navegação com dados de referência;
- **monitoramento de anomalias:** investigar dessaturações 10 a 14 vezes mais frequentes e divergências de trajetória;
- **revisão independente:** rastrear cada campo do contrato até código, teste e evidência.

Lição: integração não é “ligar módulos e ver se executam”. É verificar pressupostos semânticos — unidade, escala, precisão, tempo, versão e significado — nas fronteiras.

---

## 7. Exemplo executável: integração Flask + SQLite em memória + pytest

Este exemplo testa, em um único processo, **rota HTTP + validação + camada de persistência + SQLite**. Não é teste unitário da função isolada e não é E2E de navegador; é integração de componentes. A [documentação de testes do Flask](https://flask.palletsprojects.com/en/stable/testing/) mostra fixtures pytest e `app.test_client()`, que envia requisições sem iniciar um servidor real.

### 7.1 Aplicação (`app.py`)

```python
import sqlite3
from flask import Flask, current_app, g, jsonify, request


def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(current_app.config["DATABASE"])
        g.db.row_factory = sqlite3.Row
    return g.db


def create_app(database=":memory:"):
    app = Flask(__name__)
    app.config.update(TESTING=False, DATABASE=database)

    @app.teardown_appcontext
    def close_db(_error=None):
        db = g.pop("db", None)
        if db is not None:
            db.close()

    @app.post("/produtos")
    def criar_produto():
        dados = request.get_json(silent=True) or {}
        nome = str(dados.get("nome", "")).strip()
        preco = dados.get("preco")
        if not nome or not isinstance(preco, (int, float)) or preco <= 0:
            return jsonify(erro="nome e preço positivo são obrigatórios"), 400

        cursor = get_db().execute(
            "INSERT INTO produto (nome, preco) VALUES (?, ?)",
            (nome, preco),
        )
        get_db().commit()
        return jsonify(id=cursor.lastrowid, nome=nome, preco=preco), 201

    @app.get("/produtos/<int:produto_id>")
    def consultar_produto(produto_id):
        produto = get_db().execute(
            "SELECT id, nome, preco FROM produto WHERE id = ?", (produto_id,)
        ).fetchone()
        if produto is None:
            return jsonify(erro="produto não encontrado"), 404
        return jsonify(dict(produto))

    return app
```

### 7.2 Teste (`test_integracao.py`)

O URI especial do SQLite permite compartilhar o mesmo banco em memória entre conexões enquanto uma conexão “âncora” permanece aberta.

```python
import sqlite3
import pytest

from app import create_app


@pytest.fixture()
def app():
    uri = "file:teste_produtos?mode=memory&cache=shared"
    ancora = sqlite3.connect(uri, uri=True)
    ancora.execute("""
        CREATE TABLE produto (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nome TEXT NOT NULL,
            preco REAL NOT NULL CHECK (preco > 0)
        )
    """)
    aplicacao = create_app(uri)
    aplicacao.config.update(TESTING=True)

    # Faz sqlite3 interpretar o caminho como URI em get_db().
    # Uma forma simples é substituir a fábrica de conexão no exemplo didático.
    original_connect = sqlite3.connect

    def connect_uri(database, *args, **kwargs):
        kwargs["uri"] = True
        return original_connect(database, *args, **kwargs)

    sqlite3.connect = connect_uri
    yield aplicacao
    sqlite3.connect = original_connect
    ancora.close()


@pytest.fixture()
def client(app):
    return app.test_client()


def test_cria_e_consulta_produto_persistido(client):
    criacao = client.post(
        "/produtos", json={"nome": "Teclado", "preco": 129.90}
    )
    assert criacao.status_code == 201
    produto_id = criacao.json["id"]

    consulta = client.get(f"/produtos/{produto_id}")
    assert consulta.status_code == 200
    assert consulta.json == {
        "id": produto_id,
        "nome": "Teclado",
        "preco": 129.90,
    }


def test_rejeita_preco_invalido_sem_persistir(client):
    resposta = client.post(
        "/produtos", json={"nome": "Teclado", "preco": 0}
    )
    assert resposta.status_code == 400
    assert "preço positivo" in resposta.json["erro"]
```

Instalação e execução:

```bash
python -m pip install Flask pytest
pytest -q
```

> Nota de projeto: em código real, injete uma fábrica de conexão em vez de substituir `sqlite3.connect`. A adaptação acima mantém o exemplo curto e evidencia por que ciclo de vida e compartilhamento da conexão importam em banco `:memory:`.

---

## 8. Exemplo E2E com Playwright em Python

O exemplo supõe uma aplicação de tarefas em `http://localhost:5000`, já iniciada em ambiente de teste. Ele atravessa navegador, frontend, API e persistência.

```python
# test_e2e_tarefas.py
from playwright.sync_api import Page, expect


def test_usuario_cria_e_conclui_uma_tarefa(page: Page):
    page.goto("http://localhost:5000")

    page.get_by_label("Nova tarefa").fill("Revisar testes de integração")
    page.get_by_role("button", name="Adicionar").click()

    tarefa = page.get_by_role("listitem").filter(
        has_text="Revisar testes de integração"
    )
    expect(tarefa).to_be_visible()

    tarefa.get_by_role("checkbox", name="Concluir").check()
    expect(tarefa).to_have_attribute("data-status", "concluida")

    # Recarregar comprova que a alteração não ficou apenas no DOM.
    page.reload()
    tarefa_recarregada = page.get_by_role("listitem").filter(
        has_text="Revisar testes de integração"
    )
    expect(
        tarefa_recarregada.get_by_role("checkbox", name="Concluir")
    ).to_be_checked()
```

Instalação e execução:

```bash
python -m pip install pytest-playwright
playwright install chromium
pytest test_e2e_tarefas.py --browser chromium
```

A documentação oficial informa que o plugin cria um `BrowserContext` isolado por teste e que locators e asserções esperam automaticamente as condições de ação/resultado ([Writing tests](https://playwright.dev/python/docs/writing-tests)). O teste ainda precisa controlar os dados: use um banco exclusivo, uma API de reset ou identificadores únicos para evitar interferência entre execuções.

---

## 9. Roteiro de prática guiada — 90 minutos

### Objetivo da aula

Ao final, cada dupla deverá distinguir níveis, executar um teste de integração Flask/SQLite, especificar aceitação em Gherkin e automatizar ou esboçar um E2E crítico.

### Preparação prévia do professor

- repositório com aplicação Flask simples de produtos ou tarefas;
- Python, Flask, pytest e Playwright instalados;
- Chromium instalado pelo Playwright;
- uma versão com defeito de integração (campo `preco` gravado como texto, commit ausente ou rota com nome incompatível);
- aplicação iniciável por `flask --app app run`;
- grupos de 2 ou 3 alunos.

### Cronograma

| Tempo | Atividade | Produto/evidência |
|---:|---|---|
| 0–10 min | **Situação-problema.** Apresente uma compra que funciona na tela, mas não persiste. Alunos classificam possíveis testes. | Hipóteses no quadro: integração, sistema, aceitação |
| 10–20 min | **Mapa de níveis.** Em grupos, preencher objeto, objetivo, executor, ambiente e base para os quatro níveis. | Mini tabela comparativa |
| 20–35 min | **Integração incremental.** Desenhar rota → serviço → repositório → SQLite. Identificar onde usar stub e driver em top-down/bottom-up. | Diagrama e estratégia escolhida |
| 35–55 min | **Codificação pytest.** Executar o exemplo Flask, observar falha introduzida, localizar fronteira defeituosa, corrigir e adicionar caso negativo. | Teste vermelho → verde; novo teste negativo |
| 55–65 min | **API/contrato.** Definir contrato mínimo de `POST /produtos`: entrada, `201`, campos e erro `400`; discutir mudança incompatível. | Contrato em JSON ou tabela |
| 65–75 min | **Aceitação/BDD.** Transformar uma história em critérios e dois cenários Gherkin (positivo e negativo). | Arquivo `.feature` em português |
| 75–85 min | **E2E crítico.** Executar ou adaptar Playwright: criar, verificar, recarregar e confirmar persistência. | Teste E2E ou pseudocódigo executável |
| 85–90 min | **Fechamento.** Cada grupo responde: “qual defeito cada nível encontra melhor?” e registra um risco de excesso de E2E. | Exit ticket individual |

### Critérios de avaliação da prática

- 2 pontos: classifica corretamente integração de componentes, integração de sistemas, sistema e aceitação;
- 2 pontos: teste Flask realmente atravessa HTTP e banco;
- 2 pontos: cenário negativo relevante e independente;
- 2 pontos: Gherkin descreve resultado de negócio observável;
- 1 ponto: E2E usa locator estável e não usa espera fixa;
- 1 ponto: grupo explica por que poucos E2E não substituem testes menores.

### Extensões para quem terminar antes

- adicionar restrição de nome único e testar resposta `409`;
- substituir API de pagamento por stub e desenhar um teste Pact;
- executar o E2E em Chromium e Firefox;
- incluir falha de unidade (centavos × reais) inspirada no Mars Climate Orbiter.

---

## 10. Síntese para revisão

1. Integração procura defeitos nas fronteiras; pode ser estreita e rápida.
2. CTFL 4.0.1 separa integração de componentes de integração de sistemas.
3. Big bang integra tudo de uma vez; estratégias incrementais facilitam diagnóstico.
4. Stub é chamado pelo objeto; driver chama o objeto.
5. API é uma interface de teste; o nível depende do escopo real.
6. Contrato protege compatibilidade, mas não prova toda a funcionalidade.
7. Sistema verifica o produto completo contra sua especificação.
8. E2E oferece confiança em jornadas, mas é mais caro, lento e frágil.
9. Aceitação valida valor e prontidão sob a autoridade de negócio/operação/regulação.
10. Gherkin transforma regras em exemplos Dado–Quando–Então observáveis.
11. O Mars Climate Orbiter mostra que tipo numérico igual não garante significado igual.

---

## 11. Quiz — 15 questões de múltipla escolha

### 1. Qual é o foco do teste de integração de componentes?

A. Aprovação formal do cliente  
B. Interfaces e interações entre componentes internos  
C. Somente desempenho em produção  
D. Requisitos legais

### 2. O que diferencia integração de sistemas de integração de componentes?

A. Sempre é manual  
B. Não usa APIs  
C. Foca interfaces com outros sistemas e serviços externos  
D. É executada somente por usuários finais

### 3. Na estratégia top-down, um componente inferior ainda indisponível costuma ser substituído por:

A. Driver  
B. Stub  
C. Navegador  
D. Auditor

### 4. Na estratégia bottom-up, quem chama um componente inferior quando seu chamador real ainda não existe?

A. Driver  
B. Stub  
C. Contrato  
D. Critério de aceitação

### 5. Qual é a maior desvantagem da integração big bang?

A. Exige sempre muitos stubs  
B. Não permite executar código  
C. Dificulta isolar a causa quando muitos defeitos aparecem juntos  
D. Só funciona com banco em memória

### 6. Um teste de contrato verifica principalmente:

A. Aparência visual da tela  
B. Compatibilidade das interações entre consumidor e provedor  
C. Carga máxima do servidor  
D. Satisfação subjetiva do usuário

### 7. Qual afirmação sobre teste de API é correta?

A. Todo teste de API é obrigatoriamente E2E  
B. Nunca pode ser teste de sistema  
C. Seu nível depende do escopo e das dependências reais ativadas  
D. Só verifica código de status 200

### 8. Por que uma suíte não deve depender principalmente de E2E?

A. E2E não encontra defeitos reais  
B. E2E tende a ser mais lento, frágil e difícil de diagnosticar  
C. Navegadores não podem ser automatizados  
D. E2E não permite asserções

### 9. Quem idealmente executa ou decide o resultado da UAT?

A. Apenas o compilador  
B. Usuários pretendidos ou representantes do negócio  
C. Somente o administrador do banco  
D. A ferramenta de CI sem participação humana

### 10. Qual modalidade verifica backup, restauração, monitoramento e recuperação?

A. Aceitação operacional  
B. Alfa  
C. Integração big bang  
D. Teste unitário

### 11. Em Gherkin, qual papel de “Então”?

A. Preparar o contexto inicial  
B. Descrever detalhe interno do banco  
C. Expressar resultado observável esperado  
D. Instalar a aplicação

### 12. Qual é um bom critério de aceitação?

A. “O sistema deve ser bom”  
B. “Usar exatamente três classes Java”  
C. “Com menos de 24 horas, o cancelamento é recusado e o motivo é exibido”  
D. “Testar tudo”

### 13. No Mars Climate Orbiter, qual incompatibilidade ocorreu?

A. Celsius e Fahrenheit na câmera  
B. Libra-força-segundo e newton-segundo em dados de impulso  
C. Quilômetros e milhas na interface gráfica  
D. Bytes e bits no rádio

### 14. O que o exemplo Flask + SQLite testa em conjunto?

A. Apenas uma função matemática  
B. Rota HTTP, validação, persistência e banco  
C. Navegador e CSS  
D. Aceitação regulatória

### 15. Qual combinação representa uma carteira equilibrada segundo a ideia da pirâmide?

A. Muitos E2E e nenhum teste menor  
B. Somente testes manuais  
C. Muitos testes pequenos, testes de integração/API suficientes e poucos E2E críticos  
D. Apenas testes de contrato

### Gabarito

| Questão | Resposta | Justificativa curta |
|---:|:---:|---|
| 1 | B | O objeto são interfaces/interações internas. |
| 2 | C | A fronteira passa a incluir outros sistemas/serviços. |
| 3 | B | Stub substitui uma dependência chamada. |
| 4 | A | Driver substitui o chamador. |
| 5 | C | Muitos elementos mudam juntos e dificultam diagnóstico. |
| 6 | B | Contrato protege formato e expectativas da conversa. |
| 7 | C | Ferramenta/interface não determina sozinha o nível. |
| 8 | B | É a principal advertência da pirâmide e do Google Testing Blog. |
| 9 | B | Aceitação depende da autoridade e necessidade do negócio. |
| 10 | A | São evidências de prontidão operacional. |
| 11 | C | “Então” descreve saída observável esperada. |
| 12 | C | É específico, observável e verificável. |
| 13 | B | A interface exigia N·s, mas recebeu lbf·s. |
| 14 | B | A requisição atravessa várias camadas reais. |
| 15 | C | Maximiza feedback rápido e reserva E2E para riscos críticos. |

---

## 12. Fontes consultadas e URLs reais

### Normas e certificação

1. ISTQB. **Certified Tester Foundation Level Syllabus v4.0.1** (2024). <https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf>
2. ISO. **ISO/IEC/IEEE 29119-1:2022 — General concepts**. <https://www.iso.org/standard/81291.html>
3. ISO/IEC JTC 1/SC 7. **ISO/IEC/IEEE 29119 series**. <https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html>

### Estratégia e arquitetura de testes

4. Fowler, Martin. **Integration Test**. <https://martinfowler.com/bliki/IntegrationTest.html>
5. Fowler, Martin. **Test Pyramid**. <https://martinfowler.com/bliki/TestPyramid.html>
6. Fowler, Martin. **Contract Test**. <https://martinfowler.com/bliki/ContractTest.html>
7. Fowler, Martin. **Broad Stack Test**. <https://martinfowler.com/bliki/BroadStackTest.html>
8. Google Testing Blog. **Just Say No to More End-to-End Tests** (2015). <https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html>

### BDD e Gherkin

9. Cucumber. **Gherkin Reference**. <https://cucumber.io/docs/gherkin/reference/>
10. Cucumber. **Cucumber Reference / Step definitions**. <https://cucumber.io/docs/cucumber/api/>

### Ferramentas e exemplos

11. Playwright. **Writing tests — Python**. <https://playwright.dev/python/docs/writing-tests>
12. Playwright. **Running and debugging tests — Python**. <https://playwright.dev/python/docs/running-tests>
13. Selenium. **WebDriver — Getting started**. <https://www.selenium.dev/documentation/webdriver/getting_started/>
14. Cypress. **Testing Types**. <https://docs.cypress.io/app/core-concepts/testing-types>
15. Cypress. **Why Cypress?** <https://docs.cypress.io/app/get-started/why-cypress>
16. Flask. **Testing Flask Applications**. <https://flask.palletsprojects.com/en/stable/testing/>
17. pytest. **How to use fixtures**. <https://docs.pytest.org/en/stable/how-to/fixtures.html>
18. pytest. **Temporary directories and files**. <https://docs.pytest.org/en/stable/how-to/tmp_path.html>
19. Pact. **When to use Pact**. <https://docs.pact.io/getting_started/what_is_pact_good_for>

### Mars Climate Orbiter

20. NASA, Mars Climate Orbiter Mishap Investigation Board. **Phase I Report** (10 nov. 1999). <https://discovery.larc.nasa.gov/pdf_files/MCO_report_2.pdf>
21. NASA/JPL. **Mars Climate Orbiter Team Finds Likely Cause of Loss** (30 set. 1999). <https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/>
22. NASA. **1998 Mars Missions Press Kit** (custos e dados das missões). <https://mars.nasa.gov/internal_resources/818/>
23. NASA/NSSDC. **Mars Climate Orbiter May Have Been Destroyed** (23 set. 1999). <https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html>

---

## 13. Conclusão

Qualidade surge de evidências complementares. Integração verifica as fronteiras; sistema verifica o produto conectado; aceitação verifica se ele é adequado ao propósito e pode ser liberado. A estratégia mais eficiente não é empurrar todas as verificações para o navegador, mas posicionar cada risco no nível mais rápido, claro e fiel capaz de detectá-lo. O caso Mars Climate Orbiter torna a lição concreta: uma interface pode transportar números perfeitamente válidos e ainda assim transportar o significado errado. Testar contratos, unidades, fluxos completos e critérios do usuário é parte essencial da engenharia de software.
