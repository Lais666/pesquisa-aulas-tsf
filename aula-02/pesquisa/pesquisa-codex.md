# Teste unitário: fundamentos, técnicas e prática com pytest e Jest

## Visão geral

Teste unitário é a verificação automatizada de uma pequena unidade de comportamento do software, executada com entradas conhecidas e um resultado esperado explícito. Em geral, a unidade é uma função, método, classe ou pequeno conjunto coeso de objetos. O ponto decisivo não é contar linhas ou classes: é obter feedback rápido, localizado e confiável sobre um comportamento.

O [ISTQB CTFL 4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf) usa o termo **teste de componente** (também chamado teste de unidade) para o nível que se concentra em componentes testáveis isoladamente. Entre seus objetivos típicos estão reduzir riscos, verificar comportamentos funcionais e não funcionais, aumentar a confiança na qualidade e encontrar defeitos no componente. Pode exigir um *test harness* (arcabouço de teste) e costuma ser responsabilidade de quem desenvolve. O syllabus também situa testes de componente e de integração de componentes no quadrante Q1, orientado à tecnologia e ao apoio à equipe.

Martin Fowler alerta que “unidade” não tem uma fronteira universal. Há testes **solitários**, que substituem colaboradores por dublês, e testes **sociáveis**, que permitem a colaboração com objetos reais próximos. Ambos podem ser unitários se o foco continuar sendo o comportamento de uma unidade; dependências difíceis, lentas ou não determinísticas (rede, relógio, banco externo) são fortes candidatas a substituição. Veja [Unit Test](https://martinfowler.com/bliki/UnitTest.html).

### O que normalmente está dentro e fora do escopo

| Em geral, teste unitário | Em geral, outro nível |
|---|---|
| Função de cálculo, validação, regra de negócio | Fluxo completo pela interface gráfica |
| Classe ou pequeno agregado em memória | Comunicação real entre serviço e banco |
| Execução rápida, determinística e automatizada | Teste de contrato, integração ou ponta a ponta |
| Dependências externas ausentes ou controladas | Rede, sistema de arquivos e serviços reais |

A classificação depende do contexto. Um teste que usa duas classes de domínio em memória pode ser unitário sociável; um teste que atravessa HTTP e banco real é de integração, ainda que tenha sido escrito com Jest ou pytest.

## Por que testar unitariamente

1. **Feedback rápido:** defeitos aparecem segundos após uma alteração.
2. **Localização do problema:** um teste pequeno reduz a área de investigação.
3. **Regressão automatizada:** comportamentos antigos são reconferidos a cada execução.
4. **Documentação executável:** nomes, exemplos e asserts mostram como a API deve se comportar.
5. **Refatoração segura:** é possível mudar a estrutura interna preservando o comportamento observável.
6. **Melhor design:** código difícil de testar frequentemente revela excesso de responsabilidades, acoplamento global ou dependências ocultas.
7. **Economia de depuração:** prevenir e localizar regressões cedo costuma ser mais barato do que investigar falhas integradas.

Testes unitários não provam ausência de defeitos, não substituem revisão, análise estática, testes de integração, sistema, segurança, desempenho ou aceitação. A [pirâmide de testes](https://martinfowler.com/articles/practical-test-pyramid.html) recomenda muitos testes pequenos e rápidos na base e menos testes amplos e lentos no topo. O [Google Testing Blog](https://testing.googleblog.com/2010/12/test-sizes.html) classifica por tamanho: testes *Small* não usam rede, banco, sistema de arquivos, processos externos ou sleeps; *Medium* e *Large* permitem progressivamente mais recursos. Isso é mais objetivo do que julgar apenas pelo nome “unitário”.

## Anatomia de um teste: Arrange–Act–Assert

O padrão **AAA** separa o teste em três fases, conforme a estrutura apresentada em [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html):

- **Arrange (organizar):** preparar dados, objeto sob teste e dependências.
- **Act (agir):** executar uma única ação relevante.
- **Assert (verificar):** comparar o comportamento observado com o esperado.

Em BDD, a formulação equivalente é **Given–When–Then**: dado um contexto, quando ocorre uma ação, então deve surgir um resultado. Em testes com recursos externos pode existir ainda uma quarta fase, *teardown*, para limpeza.

```python
def test_desconto_de_cliente_fidelidade():
    # Arrange / Given
    preco = 200.00
    percentual = 10

    # Act / When
    total = preco * (1 - percentual / 100)

    # Assert / Then
    assert total == 180.00
```

Um teste deve contar uma história curta. Vários atos ou comportamentos desconexos no mesmo teste dificultam entender qual regra falhou.

## Asserts: o oráculo do teste

O **assert** torna a expectativa executável. Sem ele, o programa pode rodar sem realmente verificar nada. Compare o resultado observável, não detalhes internos sem valor para o requisito.

Exemplos de verificações úteis:

- igualdade e aproximação numérica;
- presença ou conteúdo de coleções;
- propriedades de um objeto;
- exceção/erro e, quando relevante, sua mensagem;
- mudança de estado observável;
- interação indispensável com uma fronteira externa.

Prefira asserts específicos, pois produzem diagnósticos melhores. No pytest, o `assert` comum recebe reescrita de expressão e mostra diferenças detalhadas. No Jest, *matchers* como `toBe`, `toEqual`, `toContain` e `toThrow` expressam a intenção; consulte [Expect](https://jestjs.io/docs/expect).

Evite:

- `assert True`, que não testa o resultado;
- verificar apenas que “não lançou erro” quando existe resultado relevante;
- capturar uma exceção ampla e esquecer de falhar se ela não ocorrer;
- comparar texto ou objeto inteiro quando apenas uma propriedade importa;
- muitos asserts sobre comportamentos independentes no mesmo teste.

## Princípios FIRST

FIRST é uma heurística para avaliar a saúde dos testes. A formulação aparece no artigo [Unit Tests Are FIRST](https://www.langrsoft.com/ftp/pragpub-2012-01.pdf) e é resumida também pela [Cornell University](https://www.cs.cornell.edu/courses/cs3110/2014fa/recitations/2/rec02.html).

| Letra | Princípio | Aplicação prática |
|---|---|---|
| F | **Fast** (rápido) | Rode em milissegundos; evite I/O e `sleep`. |
| I | **Independent/Isolated** (independente/isolado) | Não dependa da ordem nem do estado deixado por outro teste. |
| R | **Repeatable** (repetível) | Mesmo código e entradas produzem o mesmo resultado, em qualquer ambiente controlado. |
| S | **Self-validating** (autoverificável) | O teste decide sozinho entre passar e falhar, sem inspeção humana de logs. |
| T | **Timely** (oportuno) | Escreva junto do código — ou antes, no TDD — enquanto a decisão de design está fresca. |

Datas, aleatoriedade, locale, fuso horário e rede são causas comuns de testes instáveis (*flaky*). Injete relógio/gerador, fixe sementes quando apropriado e controle dependências.

## Escolha de casos: partições, bordas e valores-limite

Não é preciso testar todos os valores possíveis. Divida o domínio em **partições de equivalência** e escolha representantes; depois examine as fronteiras, onde erros de `<` versus `<=`, índices e arredondamentos são frequentes. O CTFL 4.0.1 apresenta essas técnicas nas seções de particionamento e análise de valor-limite.

Para uma regra “idade permitida de 18 a 65, inclusive”:

- partição inválida inferior: `17`;
- limite inferior: `18` e vizinhança `17, 18, 19`;
- valor nominal: `40`;
- limite superior: `65` e vizinhança `64, 65, 66`;
- partição inválida superior: `66`;
- entradas de tipo/formato inválido: `None`, texto, decimal, conforme o contrato.

Checklist de bordas:

- zero, negativo, mínimo e máximo;
- coleção vazia, um elemento e muitos;
- texto vazio, espaços, Unicode e tamanho máximo;
- valores imediatamente abaixo, no e acima do limite;
- `None`/`null` quando permitido ou proibido;
- divisão por zero, duplicatas, datas de virada, arredondamento e overflow quando aplicáveis.

## Test doubles: dummy, stub, spy, mock e fake

**Test double** é o termo guarda-chuva para um substituto de uma dependência de produção. A taxonomia vem de Gerard Meszaros, em [xUnit Test Patterns](http://xunitpatterns.com/Test%20Double.html), e é explicada por Fowler em [Test Double](https://martinfowler.com/bliki/TestDouble.html) e [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html).

| Tipo | Papel | Exemplo |
|---|---|---|
| **Dummy** | Preenche um parâmetro, mas não é usado no cenário | objeto de logger passado a uma rota que retorna antes de logar |
| **Stub** | Fornece respostas programadas para controlar entradas indiretas | gateway de câmbio que sempre retorna cotação 5,00 |
| **Spy** | Registra chamadas para verificação posterior | remetente que guarda os e-mails enviados |
| **Mock** | É configurado com expectativas de interação e verifica comportamento | exige `cobrar(100)` exatamente uma vez |
| **Fake** | Implementação funcional simplificada, inadequada à produção | repositório em memória no lugar de banco SQL |

Uma mesma ferramenta (`Mock` do Python ou `jest.fn`) pode desempenhar papéis diferentes. O papel no teste, e não a classe da biblioteca, determina o nome.

### Exemplo conceitual completo em Python

```python
class RepositorioEmMemoria:                 # Fake
    def __init__(self):
        self.clientes = {}

    def salvar(self, cliente):
        self.clientes[cliente["id"]] = cliente


class EmailSpy:                             # Spy
    def __init__(self):
        self.mensagens = []

    def enviar(self, destino, assunto):
        self.mensagens.append((destino, assunto))


class PlanoStub:                            # Stub
    def limite(self, cliente_id):
        return 1000


class Cadastro:
    def __init__(self, repositorio, email, plano, logger):
        self.repositorio = repositorio
        self.email = email
        self.plano = plano
        self.logger = logger

    def cadastrar(self, cliente):
        if self.plano.limite(cliente["id"]) <= 0:
            raise ValueError("sem limite")
        self.repositorio.salvar(cliente)
        self.email.enviar(cliente["email"], "Bem-vindo")


def test_cadastrar_salva_e_envia_boas_vindas():
    repo = RepositorioEmMemoria()
    email = EmailSpy()
    logger_dummy = object()                   # Dummy: não usado neste caminho
    cadastro = Cadastro(repo, email, PlanoStub(), logger_dummy)
    cliente = {"id": 1, "email": "ana@exemplo.com"}

    cadastro.cadastrar(cliente)

    assert repo.clientes[1] == cliente
    assert email.mensagens == [("ana@exemplo.com", "Bem-vindo")]
```

### Mock: quando a interação é o comportamento

```python
from unittest.mock import Mock

def test_cadastrar_chama_gateway_de_email_uma_vez():
    repo = RepositorioEmMemoria()
    email_mock = Mock()
    cadastro = Cadastro(repo, email_mock, PlanoStub(), object())

    cadastro.cadastrar({"id": 1, "email": "ana@exemplo.com"})

    email_mock.enviar.assert_called_once_with("ana@exemplo.com", "Bem-vindo")
```

Mocks verificam **interação**; stubs normalmente dão suporte à verificação de **estado**. Fowler observa que mocks excessivos acoplam o teste à implementação: uma refatoração pode quebrar testes mesmo sem mudar o comportamento. Use-os sobretudo em fronteiras onde a chamada é relevante (enviar pagamento, publicar evento) e não para toda classe interna.

## TDD: Red–Green–Refactor

Em *Test-Driven Development*, o teste participa do design. Kent Beck descreve o ciclo em [Test-Driven Development: By Example](https://www.pearson.com/en-us/subject-catalog/p/test-driven-development-by-example/P200000009421/9780321146533):

1. **Red:** escreva um pequeno teste para o próximo comportamento e confirme que falha pelo motivo esperado.
2. **Green:** escreva o mínimo de código para fazê-lo passar.
3. **Refactor:** melhore nomes, estrutura e duplicações mantendo todos os testes verdes.

Depois, repita em passos curtos. Ver o vermelho é importante: um teste que já nasce verde pode estar exercitando código errado ou não ter poder de detecção. TDD não significa “escrever todos os testes antes de todo o sistema”, nem dispensa testes em outros níveis.

Exemplo de evolução:

```python
# RED: ainda não existe a implementação correta
def test_frete_gratis_a_partir_de_200():
    assert calcular_frete(200) == 0

# GREEN: implementação mínima
def calcular_frete(total):
    return 0 if total >= 200 else 20

# Próximo RED: explicita outra regra
def test_frete_padrao_abaixo_de_200():
    assert calcular_frete(199.99) == 20
```

Na refatoração, removem-se duplicações e melhoram-se nomes sem adicionar comportamento novo.

## Cobertura de código: statement versus branch

Cobertura mede quais estruturas foram executadas pelos testes; não mede diretamente a qualidade das verificações.

- **Statement/linha:** proporção de instruções executadas.
- **Branch/decisão:** proporção de destinos possíveis de decisões executados, como os caminhos verdadeiro e falso de um `if`.

Considere:

```python
def pode_comprar(idade, autorizado):
    return idade >= 18 or autorizado
```

Um teste com `(20, False)` pode executar a única linha e atingir 100% de statements, mas não explora todas as combinações relevantes da decisão nem o efeito de curto-circuito. Cobertura de branch revela caminhos ausentes com mais precisão. A documentação oficial do [coverage.py sobre branch coverage](https://coverage.readthedocs.io/en/latest/branch.html) explica que a ferramenta compara os destinos possíveis identificados estaticamente com os destinos observados em execução.

Com pytest e coverage.py:

```bash
python -m pip install pytest coverage
coverage run --branch -m pytest
coverage report -m
coverage html
```

Armadilhas:

- 100% de cobertura pode conter asserts fracos ou nenhum assert útil;
- dados de teste podem executar uma linha sem verificar o resultado correto;
- cobertura não revela requisitos ausentes;
- perseguir uma meta numérica pode gerar testes sem valor;
- código impossível ou defensivo pode distorcer a métrica;
- excluir linhas para “melhorar o número” esconde risco;
- cobertura alta de unidade não substitui integração e ponta a ponta.

Use cobertura como **mapa de lacunas** e início de investigação: “por que este ramo não foi testado?”. Combine-a com análise de bordas, revisão, mutação e risco. O próprio CTFL distingue statement coverage e branch coverage e observa que 100% de branch implica 100% de statements, mas o inverso não.

## Exemplo completo em Python com pytest

### Código de produção: `pedido.py`

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Item:
    preco: float
    quantidade: int = 1


def calcular_total(itens, cupom=None):
    if not itens:
        raise ValueError("o pedido deve ter ao menos um item")
    if any(i.preco < 0 or i.quantidade <= 0 for i in itens):
        raise ValueError("item inválido")

    subtotal = sum(i.preco * i.quantidade for i in itens)
    descontos = {None: 0, "ALUNO10": 0.10, "VIP20": 0.20}
    if cupom not in descontos:
        raise ValueError("cupom inválido")
    return round(subtotal * (1 - descontos[cupom]), 2)
```

### Testes: `test_pedido.py`

```python
import pytest
from pedido import Item, calcular_total


def test_soma_preco_vezes_quantidade():
    # Arrange
    itens = [Item(10.00, 2), Item(5.50)]

    # Act
    total = calcular_total(itens)

    # Assert
    assert total == 25.50


@pytest.mark.parametrize(
    "cupom,esperado",
    [
        (None, 100.00),
        ("ALUNO10", 90.00),
        ("VIP20", 80.00),
    ],
)
def test_aplica_cupons(cupom, esperado):
    assert calcular_total([Item(100.00)], cupom) == esperado


@pytest.mark.parametrize(
    "itens,mensagem",
    [
        ([], "ao menos um item"),
        ([Item(-0.01)], "item inválido"),
        ([Item(10, 0)], "item inválido"),
    ],
)
def test_rejeita_pedidos_invalidos(itens, mensagem):
    with pytest.raises(ValueError, match=mensagem):
        calcular_total(itens)


def test_rejeita_cupom_desconhecido():
    with pytest.raises(ValueError, match="cupom inválido"):
        calcular_total([Item(10)], "NAOEXISTE")


def test_arredonda_total_para_duas_casas():
    assert calcular_total([Item(0.10), Item(0.20)]) == pytest.approx(0.30)
```

Instalação e execução:

```bash
python -m pip install pytest
pytest -q
```

`@pytest.mark.parametrize` executa o mesmo corpo com diferentes dados, reduzindo duplicação e deixando a tabela de exemplos visível. `pytest.raises` verifica que o bloco lança a exceção esperada; `match` valida a mensagem por expressão regular. Consulte a documentação oficial de [parametrização](https://docs.pytest.org/en/stable/how-to/parametrize.html) e a [referência de pytest.raises](https://docs.pytest.org/en/stable/reference/reference.html#pytest-raises).

## Exemplo completo em JavaScript com Jest

### Código de produção: `pedido.js`

```javascript
function calcularTotal(itens, cupom = null) {
  if (!Array.isArray(itens) || itens.length === 0) {
    throw new Error('o pedido deve ter ao menos um item');
  }
  if (itens.some((i) => i.preco < 0 || i.quantidade <= 0)) {
    throw new Error('item inválido');
  }

  const descontos = new Map([[null, 0], ['ALUNO10', 0.10], ['VIP20', 0.20]]);
  if (!descontos.has(cupom)) throw new Error('cupom inválido');

  const subtotal = itens.reduce(
    (soma, item) => soma + item.preco * item.quantidade,
    0,
  );
  return Number((subtotal * (1 - descontos.get(cupom))).toFixed(2));
}

module.exports = { calcularTotal };
```

### Testes: `pedido.test.js`

```javascript
const { calcularTotal } = require('./pedido');

test('soma preço vezes quantidade', () => {
  // Arrange
  const itens = [
    { preco: 10, quantidade: 2 },
    { preco: 5.5, quantidade: 1 },
  ];

  // Act
  const total = calcularTotal(itens);

  // Assert
  expect(total).toBe(25.5);
});

test.each([
  [null, 100],
  ['ALUNO10', 90],
  ['VIP20', 80],
])('cupom %s produz total %s', (cupom, esperado) => {
  expect(calcularTotal([{ preco: 100, quantidade: 1 }], cupom)).toBe(esperado);
});

test.each([
  [[], /ao menos um item/],
  [[{ preco: -0.01, quantidade: 1 }], /item inválido/],
  [[{ preco: 10, quantidade: 0 }], /item inválido/],
])('rejeita itens inválidos %#', (itens, mensagem) => {
  expect(() => calcularTotal(itens)).toThrow(mensagem);
});

test('rejeita cupom desconhecido', () => {
  expect(() =>
    calcularTotal([{ preco: 10, quantidade: 1 }], 'NAOEXISTE'),
  ).toThrow('cupom inválido');
});

test('arredonda para duas casas', () => {
  expect(calcularTotal([
    { preco: 0.1, quantidade: 1 },
    { preco: 0.2, quantidade: 1 },
  ])).toBeCloseTo(0.3, 2);
});
```

`package.json` mínimo:

```json
{
  "scripts": { "test": "jest", "test:coverage": "jest --coverage" },
  "devDependencies": { "jest": "^30.0.0" }
}
```

Execução:

```bash
npm install
npm test
npm run test:coverage
```

A documentação oficial mostra a [instalação do Jest](https://jestjs.io/docs/getting-started), os [matchers](https://jestjs.io/docs/expect), o teste tabular [`test.each`](https://jestjs.io/docs/api#testeachtablename-fn-timeout) e [funções mock](https://jestjs.io/docs/mock-functions). Em `toThrow`, passe uma função ao `expect`; chamar a função antes faria o erro escapar do matcher.

### Exemplo de spy/mock no Jest

```javascript
function notificarPedido(email, remetente) {
  remetente.enviar(email, 'Pedido confirmado');
}

test('envia confirmação uma vez', () => {
  const remetente = { enviar: jest.fn() };

  notificarPedido('ana@exemplo.com', remetente);

  expect(remetente.enviar).toHaveBeenCalledTimes(1);
  expect(remetente.enviar).toHaveBeenCalledWith(
    'ana@exemplo.com',
    'Pedido confirmado',
  );
});
```

## Boas práticas

- Dê nomes orientados ao comportamento: `rejeita_quantidade_zero`, não `teste2`.
- Teste pela interface pública e pelo resultado observável.
- Mantenha um comportamento principal por teste.
- Faça cada teste montar seu próprio estado; compartilhe apenas helpers claros e imutáveis.
- Use dados mínimos que evidenciem a regra.
- Cubra caminho feliz, erros, bordas e regras de negócio de maior risco.
- Confirme que o teste falha ao introduzir deliberadamente o defeito que ele deveria detectar.
- Evite lógica complexa dentro do teste; tabelas parametrizadas são preferíveis a loops obscuros.
- Controle relógio, aleatoriedade e dependências externas.
- Mantenha testes no mesmo repositório, execute-os localmente e na integração contínua.
- Trate testes como código de produção: revisão, refatoração, legibilidade e remoção de duplicação.
- Use dublês nas fronteiras difíceis, mas prefira objetos reais simples em memória quando isso torna o teste mais fiel e legível.

## Anti-padrões e correções

| Anti-padrão | Problema | Correção |
|---|---|---|
| Teste frágil de implementação | Quebra ao renomear método interno sem mudar comportamento | Asserte saída/estado público; mocke apenas interação essencial |
| *Mystery guest* | Dados ocultos em arquivo, banco ou fixture distante | Torne os dados relevantes visíveis no teste |
| Testes dependentes da ordem | Passam em conjunto e falham isoladamente | Estado novo por teste e limpeza confiável |
| Teste lento | Equipe deixa de executar frequentemente | Remova I/O, use fake/stub e separe integração |
| Teste intermitente (*flaky*) | Corrói confiança na suíte | Controle tempo, concorrência, rede e aleatoriedade; não apenas repita |
| Assert insuficiente | Executa código sem provar a regra | Especifique o resultado relevante |
| Muitos comportamentos por teste | Falha ambígua e preparação enorme | Divida por cenário/regra |
| Mock de tudo | Testa um roteiro artificial e acopla à estrutura | Use mocks seletivamente; considere teste sociável/fake |
| Cobertura como meta absoluta | Incentiva testes vazios | Use risco, qualidade dos asserts e mutação além da porcentagem |
| `sleep` para sincronizar | Teste lento e instável | Aguarde condição/evento controlável ou use relógio falso |
| Excesso de setup | Sinal de objeto com responsabilidades demais | Builder/helper claro ou refatoração do design |

Meszaros cataloga vários desses “test smells” e padrões de fixture no site [xUnit Test Patterns](http://xunitpatterns.com/), referência para diagnosticar suites difíceis de manter.

## Roteiro de prática guiada — 90 minutos

### Objetivo

Ao final, estudantes deverão identificar uma unidade, escrever testes AAA, escolher bordas, usar parametrização e exceções, aplicar um dublê simples, percorrer Red–Green–Refactor e interpretar cobertura sem confundi-la com qualidade.

### Preparação do professor

- Computadores com Python 3, `pytest` e `coverage`, ou Node.js e Jest.
- Repositório inicial com a função `calcular_total`/`calcularTotal` incompleta.
- Projetor com terminal visível.
- Duplas; uma pessoa pilota e outra revisa, trocando após 30 minutos.

### Sequência

| Tempo | Atividade | Evidência esperada |
|---:|---|---|
| 0–10 min | **Aquecimento:** apresentar a regra do pedido; alunos listam unidade, entradas, saídas e dependências. | Contrato curto no quadro. |
| 10–20 min | **Demonstração AAA:** professor escreve um teste de soma e executa primeiro verde, depois altera o esperado para mostrar uma falha legível. | Identificação de Arrange, Act e Assert. |
| 20–35 min | **TDD em dupla — ciclo 1:** escrever teste para pedido vazio; ver vermelho; implementar `ValueError`/`Error`; refatorar nome/mensagem. | Um commit ou checkpoint Red–Green–Refactor. |
| 35–50 min | **Tabela de casos:** parametrizar cupons e testar `None/null`, 10% e 20%. | `parametrize` ou `test.each` com três linhas. |
| 50–62 min | **Bordas:** criar casos de preço negativo, quantidade 0 e 1, coleção vazia e arredondamento 0,10 + 0,20. | Tabela de limites com justificativa. |
| 62–72 min | **Dublê:** injetar remetente de confirmação; usar spy/mock para verificar uma chamada com destinatário e assunto corretos. | Teste sem envio real de e-mail. |
| 72–82 min | **Cobertura:** rodar statement e branch; localizar um ramo ausente; adicionar teste relevante, não apenas “para subir o número”. | Comparação antes/depois e explicação do ramo. |
| 82–88 min | **Revisão cruzada FIRST:** duplas trocam testes e marcam F, I, R, S e T; apontam um smell e uma melhoria. | Checklist preenchido. |
| 88–90 min | **Exit ticket:** responder: “100% de cobertura prova correção? Por quê?” | Resposta: não; execução não garante requisito nem assert adequado. |

### Critérios de avaliação formativa

- teste falha pelo motivo certo antes da implementação;
- nome comunica regra e cenário;
- fases AAA são distinguíveis;
- casos incluem pelo menos uma borda inferior e superior relevante;
- exceção é verificada explicitamente;
- parametrização reduz duplicação sem esconder intenção;
- dublê impede efeito externo e verifica apenas interação necessária;
- estudante interpreta linha/branch coverage com cautela.

### Extensão opcional

Introduza uma mutação (`>=` para `>`, ou desconto `0.10` para `0.01`) e peça que a turma preveja qual teste deve falhar. Se nenhum falhar, há uma lacuna mais significativa que uma simples linha não coberta.

## Síntese para estudantes

Um bom teste unitário é um exemplo executável de uma regra. Ele prepara um cenário pequeno, realiza uma ação, verifica um resultado observável e roda rápido e de forma repetível. Bordas expõem erros que o caminho feliz esconde; dublês controlam dependências difíceis; TDD encurta o ciclo de feedback; cobertura aponta onde os testes passaram, não se verificaram tudo corretamente. O objetivo não é maximizar quantidade de testes nem percentuais, mas obter confiança proporcional ao risco.

## Quiz — 15 questões de múltipla escolha

### 1. O que melhor define uma unidade de teste?

A. Exatamente uma linha de código  
B. Um pequeno comportamento testável, como função, método ou classe coesa  
C. Sempre uma classe sem dependências  
D. O sistema completo em produção

### 2. Na fase Arrange, deve-se:

A. Verificar o resultado  
B. Executar a ação principal  
C. Preparar dados, objeto e dependências  
D. Publicar o sistema

### 3. Given–When–Then corresponde mais diretamente a:

A. Compile–Run–Deploy  
B. Arrange–Act–Assert  
C. Red–Blue–Green  
D. Input–Loop–Output

### 4. Qual prática viola o “I” de FIRST?

A. Cada teste cria seus dados  
B. Um teste depende do estado deixado pelo anterior  
C. A suíte roda em milissegundos  
D. O teste possui assert

### 5. Para a faixa válida de 18 a 65 anos, qual conjunto explora melhor o limite inferior?

A. 30, 40, 50  
B. 0, 100  
C. 17, 18, 19  
D. 18, 65

### 6. Qual dublê apenas fornece respostas pré-programadas?

A. Stub  
B. Spy  
C. Dummy  
D. Fake

### 7. Qual dublê registra chamadas para inspeção posterior?

A. Dummy  
B. Spy  
C. Stub  
D. Driver

### 8. Um repositório em memória que implementa salvar e buscar é normalmente:

A. Dummy  
B. Assert  
C. Fake  
D. Matcher

### 9. Qual sequência representa TDD?

A. Refactor–Red–Deploy  
B. Green–Deploy–Red  
C. Red–Green–Refactor  
D. Arrange–Deploy–Assert

### 10. Por que confirmar o estado Red?

A. Para tornar a suíte lenta  
B. Para mostrar que o teste detecta a ausência do comportamento e falha pelo motivo esperado  
C. Para evitar escrever produção  
D. Para alcançar 100% de cobertura automaticamente

### 11. Em pytest, qual construção verifica uma exceção?

A. `pytest.error()`  
B. `pytest.raises()`  
C. `assert.exception()`  
D. `pytest.throw()`

### 12. Qual recurso executa um teste pytest com várias entradas?

A. `@pytest.mark.parametrize`  
B. `pytest.repeat_all`  
C. `@pytest.loop`  
D. `pytest.dataset`

### 13. No Jest, para testar uma exceção síncrona corretamente, usa-se:

A. `expect(funcao()).toThrow()`  
B. `expect(() => funcao()).toThrow()`  
C. `assertRaises(funcao)`  
D. `test.throw(funcao())`

### 14. O que 100% de statement coverage garante?

A. Ausência de defeitos  
B. Todos os requisitos implementados  
C. Todas as instruções contabilizadas foram executadas, não que foram bem verificadas  
D. Todos os ramos e combinações foram testados

### 15. Qual é o uso mais saudável da cobertura?

A. Punir quem ficar abaixo de 100%  
B. Substituir revisão e testes de integração  
C. Identificar lacunas e orientar perguntas baseadas em risco  
D. Gerar asserts automaticamente

### Gabarito

1. B  
2. C  
3. B  
4. B  
5. C  
6. A  
7. B  
8. C  
9. C  
10. B  
11. B  
12. A  
13. B  
14. C  
15. C

## Fontes e URLs consultadas

### Normas, livros e referências conceituais

- ISTQB. **Certified Tester Foundation Level Syllabus v4.0.1**: https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf
- ISTQB. **CTFL v4.0 — página oficial e materiais**: https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/
- Fowler, Martin. **Unit Test**: https://martinfowler.com/bliki/UnitTest.html
- Fowler, Martin. **The Practical Test Pyramid**: https://martinfowler.com/articles/practical-test-pyramid.html
- Fowler, Martin. **Mocks Aren't Stubs**: https://martinfowler.com/articles/mocksArentStubs.html
- Fowler, Martin. **Test Double**: https://martinfowler.com/bliki/TestDouble.html
- Beck, Kent. **Test-Driven Development: By Example** (página da editora): https://www.pearson.com/en-us/subject-catalog/p/test-driven-development-by-example/P200000009421/9780321146533
- Meszaros, Gerard. **xUnit Test Patterns**: http://xunitpatterns.com/
- Meszaros, Gerard. **Test Double pattern**: http://xunitpatterns.com/Test%20Double.html
- Ottinger, Tim; Langr, Jeff. **Unit Tests Are FIRST**: https://www.langrsoft.com/ftp/pragpub-2012-01.pdf
- Cornell University. **Testing and debugging — FIRST**: https://www.cs.cornell.edu/courses/cs3110/2014fa/recitations/2/rec02.html
- Google Testing Blog. **Test Sizes**: https://testing.googleblog.com/2010/12/test-sizes.html

### Documentação de ferramentas

- pytest. **Documentação completa**: https://docs.pytest.org/en/stable/
- pytest. **How to parametrize fixtures and test functions**: https://docs.pytest.org/en/stable/how-to/parametrize.html
- pytest. **API reference — pytest.raises**: https://docs.pytest.org/en/stable/reference/reference.html#pytest-raises
- Jest. **Getting Started**: https://jestjs.io/docs/getting-started
- Jest. **Expect / matchers**: https://jestjs.io/docs/expect
- Jest. **Globals / test.each**: https://jestjs.io/docs/api#testeachtablename-fn-timeout
- Jest. **Mock Functions**: https://jestjs.io/docs/mock-functions
- coverage.py. **Documentação**: https://coverage.readthedocs.io/en/latest/
- coverage.py. **Branch coverage measurement**: https://coverage.readthedocs.io/en/latest/branch.html

> Nota de leitura: terminologias variam entre autores e ferramentas. Este relatório usa a taxonomia de Meszaros para dublês, explicita a distinção de Fowler entre testes solitários e sociáveis e toma o CTFL 4.0.1 como referência para níveis e técnicas de cobertura.
