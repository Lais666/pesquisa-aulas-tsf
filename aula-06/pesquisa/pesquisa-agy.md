# Teste de Segurança em Aplicações Web: Guia Técnico e Didático para Desenvolvimento de Sistemas (SENAI)

> **Público-alvo:** Alunos do curso técnico em Desenvolvimento de Sistemas (SENAI)  
> **Disciplina / Contexto:** Teste de Software e Qualidade de Sistemas (Testes Não Funcionais — Segurança)  
> **Aviso Ético Fundamental:** Todas as técnicas, *payloads* e ferramentas descritos neste material destinam-se **exclusivamente** ao aprendizado em ambientes de laboratório autorizados (como o OWASP Juice Shop ou aplicações escolares locais). Realizar testes de intrusão ou exploração de falhas em sistemas de terceiros sem autorização formal e expressa por escrito é antiético e constitui crime previsto no Art. 154-A do Código Penal brasileiro.

---

## Sumário

1. [O que é Teste de Segurança e por que é um Teste Não Funcional](#1-o-que-é-teste-de-segurança-e-por-que-é-um-teste-não-funcional)
2. [Pilares da Segurança: Tríade CIA, Autenticidade, Não Repúdio e ISO/IEC 25010:2023](#2-pilares-da-segurança-tríade-cia-autenticidade-não-repúdio-e-isoiec-250102023)
3. [Ética, Autorização e Legislação Brasileira (Código Penal, LGPD e ANPD)](#3-ética-autorização-e-legislação-brasileira-código-penal-lgpd-e-anpd)
4. [Padrões e Referências Internacionais: OWASP Top 10 (2025 e 2021), CWE Top 25 e WSTG](#4-padrões-e-referências-internacionais-owasp-top-10-2025-e-2021-cwe-top-25-e-wstg)
5. [Principais Vulnerabilidades Web Explicadas de Forma Didática](#5-principais-vulnerabilidades-web-explicadas-de-forma-didática)
6. [Por que Validação Só no Navegador (Front-end) Não é Segurança](#6-por-que-validação-só-no-navegador-front-end-não-é-segurança)
7. [Transformando Vulnerabilidades em Casos de Teste Automatizados de Interface (Estilo Selenium IDE)](#7-transformando-vulnerabilidades-em-casos-de-teste-automatizados-de-interface-estilo-selenium-ide)
8. [Ferramentas Práticas para Aprender e Testar Segurança](#8-ferramentas-práticas-para-aprender-e-testar-segurança)
9. [Como Relatar uma Vulnerabilidade de Forma Responsável](#9-como-relatar-uma-vulnerabilidade-de-forma-responsável)
10. [Casos Reais Documentados de Incidentes de Segurança](#10-casos-reais-documentados-de-incidentes-de-segurança)
11. [Roteiro de Prática Guiada de 90 Minutos em Site Escolar de Laboratório](#11-roteiro-de-prática-guiada-de-90-minutos-em-site-escolar-de-laboratório)
12. [Quiz de Verificação (15 Questões de Múltipla Escolha com Gabarito Comentado)](#12-quiz-de-verificação-15-questões-de-múltipla-escolha-com-gabarito-comentado)
13. [Referências e Fontes Consultadas](#13-referências-e-fontes-consultadas)

---

## 1. O que é Teste de Segurança e por que é um Teste Não Funcional

Quando desenvolvemos um sistema web — por exemplo, um portal de notas escolares ou uma loja virtual — costumamos primeiro testar **o que** ele faz: "se o usuário preencher e-mail e senha corretos, entra no sistema?", "se clicar em comprar, gera o pedido?". Esses são **testes funcionais**.

O **teste de segurança** faz perguntas diferentes: **"quão bem o sistema protege seus dados, suas funções e seus usuários contra usos indevidos, acessos não autorizados e ataques intencionais?"**. Em vez de verificar apenas se uma funcionalidade entrega o resultado esperado para um usuário bem-intencionado, o teste de segurança verifica se o sistema resiste quando alguém tenta quebrá-lo, burlar regras ou roubar informações.

### Enquadramento no ISTQB (CTFL 4.0.1 e Security Tester)

Segundo o syllabus **ISTQB Certified Tester Foundation Level (CTFL) v4.0.1** (revisão de setembro de 2024 do CTFL v4.0), os tipos de teste dividem-se em testes funcionais, testes não funcionais, testes caixa-preta e testes caixa-branca (além de testes relacionados a mudanças):

* **Por que é um teste não funcional:** O CTFL 4.0.1 classifica o **teste de segurança** como um **teste não funcional**, pois ele avalia *atributos de qualidade* de como o sistema se comporta (proteção de dados, resistência a ameaças, controle de acesso, rastreabilidade), e não apenas o cumprimento de uma regra de negócio isolada. Na prática, testes funcionais e de segurança se complementam: a função de "login" precisa funcionar (teste funcional) **e** impedir que alguém entre com SQL Injection ou descubra usuários válidos pela mensagem de erro (teste não funcional de segurança).
* **Shift-Left Testing:** O CTFL v4.0/4.0.1 reforça a abordagem *shift-left* (testar cedo no ciclo de vida), incentivando que requisitos de segurança sejam verificados desde o planejamento e o código inicial, e não apenas às vésperas da entrega em produção.
* **Especialização ISTQB Security Tester (CT-SEC e sucessores):** Para quem deseja se aprofundar além do nível fundamental, o ISTQB desenvolveu a certificação **CT-SEC (Certified Tester Security Tester)** — cujo foco inclui avaliar mecanismos de autenticação, autorização, criptografia, análise de riscos e postura de atacante em ambientes controlados. No portfólio atualizado do ISTQB, o CT-SEC está em transição planejada (com encerramento previsto para 2027/2028) para duas trilhas especializadas: **Certified Tester Security Test Analyst (CT-STA)** e **Certified Tester Security Test Engineer (CT-STE)**.

### Enquadramento na norma ISO/IEC 25010:2023

A norma internacional **ISO/IEC 25010:2023** (*Systems and software Quality Requirements and Evaluation — SQuaRE — Product quality model*), publicada em novembro de 2023 em substituição à edição de 2011, organiza a qualidade de produto de software em **9 características** e **40 subcaracterísticas**. Nessa revisão:

* **Segurança (*Security*)** é uma das 9 características de qualidade do produto (portanto, um requisito/teste não funcional de qualidade), definida como o grau em que um produto ou sistema defende-se contra padrões de ataque de agentes maliciosos e protege informações e dados para que pessoas, outros produtos ou sistemas tenham o grau de acesso apropriado aos seus tipos e níveis de autorização.
* **Segurança (*Security*) vs. Segurança Operacional (*Safety*):** A ISO/IEC 25010:2023 separou **Safety** em uma característica própria, diferenciando claramente:
  * **Security:** proteção contra **ataques intencionais**, acessos não autorizados e vazamentos de dados.
  * **Safety:** proteção da vida humana, da propriedade e do meio ambiente contra **falhas acidentais ou riscos operacionais** (como um software médico ou automotivo falhar e causar dano físico).

---

## 2. Pilares da Segurança: Tríade CIA, Autenticidade, Não Repúdio e ISO/IEC 25010:2023

Para planejar testes de segurança com clareza, todo desenvolvedor e testador precisa saber **o que** está tentando proteger. A base clássica da Segurança da Informação é a **tríade CIA** (do inglês *Confidentiality, Integrity, Availability*), complementada por propriedades essenciais como **autenticidade**, **não repúdio** e, na ISO/IEC 25010:2023, **rastreabilidade (accountability)** e **resistência**.

### A Tríade CIA (CID)

| Pilar | Significado | Exemplo de violação em um sistema escolar |
| :--- | :--- | :--- |
| **Confidencialidade** (*Confidentiality*) | Garantir que os dados sejam acessíveis **apenas** por pessoas ou sistemas autorizados. | Um aluno altera o ID na URL (`/boletim?id=12`) e consegue visualizar o CPF, endereço e notas de outro estudante. |
| **Integridade** (*Integrity*) | Garantir que os dados e o sistema **não sejam alterados, corrompidos ou apagados** sem autorização. | Um atacante explora SQL Injection e modifica sua própria nota no banco de dados ou injeta um script malicioso (XSS) na página inicial. |
| **Disponibilidade** (*Availability*) | Garantir que o sistema e os dados estejam **acessíveis e utilizáveis** quando usuários autorizados precisarem. | Um ataque de negação de serviço (DoS) ou um ransomware derruba o portal acadêmico na semana de matrículas (como ocorreu no apagão do ConecteSUS em 2021). |

> **Nota normativa:** Na norma **ISO/IEC 25010:2023**, a *Disponibilidade* (*Availability*) é classificada como subcaracterística de **Confiabilidade (*Reliability*)**, enquanto a característica **Segurança (*Security*)** agrupa **6 subcaracterísticas** específicas.

### As 6 Subcaracterísticas de Segurança na ISO/IEC 25010:2023

1. **Confidencialidade (*Confidentiality*):** Grau em que o sistema garante que dados sejam acessados somente por quem tem autorização.
2. **Integridade (*Integrity*):** Grau em que o sistema ou seus componentes previnem acesso não autorizado ou modificação de programas e dados.
3. **Não Repúdio (*Non-repudiation*):** Grau em que ações ou eventos podem ser comprovados de modo que o autor **não possa negar** tê-los realizado posteriormente (ex.: assinatura digital ou registro íntegro de quem aprovou uma nota ou transferência bancária).
4. **Responsabilização / Rastreabilidade (*Accountability*):** Grau em que as ações de uma entidade (usuário, processo ou sistema) podem ser **rastreadas de forma única** até ela (ex.: logs de auditoria confiáveis associando cada operação a um ID de usuário autenticado, data e hora).
5. **Autenticidade (*Authenticity*):** Grau em que a identidade de um sujeito ou recurso pode ser **comprovada** como sendo realmente aquela alegada (ex.: login com senha forte, MFA/2FA, certificados digitais).
6. **Resistência (*Resistance* — novidade de 2023):** Grau em que um produto ou sistema consegue **suportar padrões de ataque** de agentes maliciosos sem comprometer seu estado de segurança ou suas funções (ex.: bloqueio contra força bruta, proteção contra injeção, tratamento seguro de exceções).

---

## 3. Ética, Autorização e Legislação Brasileira (Código Penal, LGPD e ANPD)

Aprender testes de segurança exige responsabilidade profissional e conhecimento jurídico. A linha que separa um **testador de segurança / hacker ético** de um **criminoso cibernético** é a **autorização prévia e formal**.

### Regras Éticas Inegociáveis para Alunos e Profissionais

Antes de executar qualquer ferramenta de varredura (como OWASP ZAP), interceptador (como Burp Suite) ou *payload* manual:

1. **Autorização escrita obrigatória:** Nunca teste sites de empresas, prefeituras, escolas reais, colegas ou plataformas na internet por conta própria ("só para testar" ou "para ajudar"). Sem autorização formal por escrito do proprietário legal do ativo, o teste é ilícito.
2. **Escopo bem definido (Regras de Engajamento — *Rules of Engagement*):** Em projetos reais de *pentest* ou QA de segurança, um documento define exatamente quais domínios/IPs podem ser testados, em quais horários, quais técnicas estão proibidas (ex.: ataques DoS em produção) e como dados sensíveis encontrados devem ser tratados.
3. **Uso exclusivo de ambientes de laboratório:** Durante o curso técnico no SENAI, os exercícios devem ocorrer **apenas** em:
   * Máquinas virtuais ou containers locais (ex.: OWASP Juice Shop rodando em `localhost` ou rede isolada da sala).
   * Aplicações escolares construídas especificamente para fins didáticos no laboratório da turma.

### Legislação Brasileira Aplicável

#### 1. Lei nº 12.737/2012 (Lei Carolina Dieckmann) e Lei nº 14.155/2021 — Código Penal, Art. 154-A

A **Lei nº 12.737/2012** inseriu no Código Penal brasileiro (Decreto-Lei nº 2.848/1940) o **Art. 154-A**, tipificando o crime de **invasão de dispositivo informático**. Em maio de 2021, a **Lei nº 14.155/2021** endureceu as penas e mudou a pena base de *detenção* (que era de 3 meses a 1 ano) para *reclusão*:

> *"Art. 154-A. Invadir dispositivo informático de uso alheio, conectado ou não à rede de computadores, com o fim de obter, adulterar ou destruir dados ou informações sem autorização expressa ou tácita do usuário do dispositivo ou de instalar vulnerabilidades para obter vantagem ilícita:*  
> *Pena – reclusão, de 1 (um) a 4 (quatro) anos, e multa."*

O mesmo artigo prevê ainda:
* **§ 1º:** Incorre na mesma pena quem produz, oferece, distribui, vende ou difunde dispositivo ou programa com intuito de permitir a invasão.
* **§ 2º:** Aumento de pena de **1/3 a 2/3** se da invasão resultar prejuízo econômico.
* **§ 3º (Forma qualificada):** Pena de **reclusão de 2 a 5 anos e multa** se resultar na obtenção de comunicações eletrônicas privadas, segredos comerciais/industriais, informações sigilosas ou controle remoto não autorizado do dispositivo.
* **§ 4º:** Aumento de **1 a 2 terços** se houver divulgação, comercialização ou transmissão dos dados obtidos.
* **§ 5º:** Aumento de **1/3 à metade** se praticado contra autoridades específicas dos Poderes da República, administração pública, entre outros.

> **Resumo prático para o aluno:** "Só dei uma olhadinha", "só rodei um scanner automático" ou "não apaguei nada" **não** exime de responsabilidade caso haja acesso sem autorização.

#### 2. LGPD — Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018)

Enquanto o Código Penal pune o invasor, a **LGPD** responsabiliza as organizações (controladores e operadores) que tratam dados pessoais sem os devidos cuidados de segurança:

* **Art. 46:** Obriga os agentes de tratamento a adotar **medidas de segurança, técnicas e administrativas** aptas a proteger os dados pessoais de acessos não autorizados e de situações acidentais ou ilícitas de destruição, perda, alteração, comunicação ou difusão. (Testar segurança antes de colocar o sistema no ar é parte direta desse dever!)
* **Art. 47:** Estabelece que os agentes de tratamento ou qualquer interveniente devem garantir a segurança da informação prevista na lei **mesmo após o término do tratamento**.
* **Art. 48:** Determina que o controlador deve comunicar à **ANPD** (Autoridade Nacional de Proteção de Dados) e ao **titular** a ocorrência de **incidente de segurança** que possa acarretar risco ou dano relevante aos titulares.
* **Art. 49:** Exige que os sistemas utilizados para tratamento de dados pessoais sejam estruturados de forma a atender aos requisitos de segurança, padrões de boas práticas e governança (fundamento jurídico para *Security by Design* e testes de segurança no desenvolvimento).
* **Art. 52:** Prevê **sanções administrativas** aplicadas pela ANPD em caso de infrações, incluindo advertência, multa simples (de até 2% do faturamento no Brasil, limitada a R$ 50 milhões por infração), publicização da infração, bloqueio e eliminação de dados.

#### 3. ANPD e Resolução CD/ANPD nº 15/2024 (Regulamento de Comunicação de Incidente de Segurança)

Em **24 de abril de 2024**, a **ANPD** publicou a **Resolução CD/ANPD nº 15/2024**, regulamentando o Art. 48 da LGPD:

* **Prazo geral de notificação:** O controlador deve comunicar o incidente de segurança à ANPD e aos titulares afetados em **3 (três) dias úteis**, contados a partir do momento em que tiver **ciência** de que o incidente afetou dados pessoais (e **em dobro** para agentes de pequeno porte, como microempresas e startups).
* **Comunicação complementar:** Se nem todas as informações estiverem disponíveis inicialmente, é possível complementar a notificação de forma fundamentada em até **20 dias úteis**.
* **Critérios de risco ou dano relevante:** Envolve casos que possam afetar significativamente direitos fundamentais dos titulares e atinjam dados sensíveis, dados de crianças/adolescentes/idosos, dados financeiros, dados de autenticação em sistemas, dados protegidos por sigilo ou dados em larga escala.
* **Registro interno obrigatório:** Mesmo incidentes que não gerem notificação externa devem ser registrados internamente pelo controlador por no mínimo **5 anos**.

---

## 4. Padrões e Referências Internacionais: OWASP Top 10 (2025 e 2021), CWE Top 25 e WSTG

Para não "inventar" critérios do zero, profissionais de segurança e QA usam referências abertas e gratuitas mantidas por comunidades globais.

### OWASP Top 10: Versão 2025 (Mais Recente) vs. Versão 2021

A **OWASP** (*Open Worldwide Application Security Project*) publica periodicamente o **OWASP Top 10**, o documento de conscientização mais citado do mundo sobre os riscos mais críticos em aplicações web. A **8ª edição**, o **OWASP Top 10:2025** (`top10.owasp.org/2025/`), atualizou o ranking anterior de 2021 (`top10.owasp.org/2021/`):

| Posição | OWASP Top 10:2025 (Versão Mais Recente) | OWASP Top 10:2021 (Referência Anterior) | Principais Mudanças e Observações |
| :--- | :--- | :--- | :--- |
| **A01** | **Broken Access Control** | **Broken Access Control** | Permanece em 1º lugar; em 2025 incorporou *SSRF* (antes A10:2021). |
| **A02** | **Security Misconfiguration** | **Cryptographic Failures** | Configurações inseguras subiram da 5ª para a 2ª posição diante da complexidade de nuvem/APIs. |
| **A03** | **Software Supply Chain Failures** | **Injection** | Evoluiu de *Vulnerable and Outdated Components* (A06:2021) para cobrir toda a cadeia de suprimentos de software. |
| **A04** | **Cryptographic Failures** | **Insecure Design** | Falhas criptográficas e exposição de dados em trânsito/repouso seguem críticas. |
| **A05** | **Injection** | **Security Misconfiguration** | Inclui SQL Injection, XSS, Command Injection etc. |
| **A06** | **Insecure Design** | **Vulnerable and Outdated Components** | Falhas arquiteturais e de modelagem de ameaças antes mesmo do código. |
| **A07** | **Authentication Failures** | **Identification and Authentication Failures** | Renomeada de volta para *Authentication Failures*. |
| **A08** | **Software or Data Integrity Failures** | **Software and Data Integrity Failures** | Atualizações sem assinatura, desserialização insegura, pipelines CI/CD comprometidos. |
| **A09** | **Security Logging and Alerting Failures** | **Security Logging and Monitoring Failures** | Ênfase na capacidade de gerar alertas acionáveis, não apenas gravar logs. |
| **A10** | **Mishandling of Exceptional Conditions** | **Server-Side Request Forgery (SSRF)** | Nova categoria em 2025 focada em tratamento inadequado de erros, exceções e casos extremos. |

### CWE Top 25 Most Dangerous Software Weaknesses (Edição 2025)

Enquanto o OWASP Top 10 agrupa **riscos amplos**, o catálogo **CWE** (*Common Weakness Enumeration*), mantido pela **MITRE** (em colaboração com a CISA), identifica **fraquezas específicas no código e no projeto**. O **2025 CWE Top 25** analisou **39.080 registros de vulnerabilidades (CVEs)** combinando **prevalência** (quantas vezes aparece) e **gravidade** (pontuação CVSS).

Veja os itens do **2025 CWE Top 25** diretamente ligados ao desenvolvimento web estudado neste curso:

| Rank 2025 | CWE ID | Nome Oficial da Fraqueza | Ligação com Testes Web no SENAI |
| :---: | :--- | :--- | :--- |
| **#1** | **CWE-79** | *Cross-site Scripting (XSS)* | Neutralização incorreta de entrada na geração de páginas HTML. |
| **#2** | **CWE-89** | *SQL Injection* | Concatenação de entrada do usuário em comandos SQL. |
| **#3** | **CWE-352** | *Cross-Site Request Forgery (CSRF)* | Ações sensíveis executadas sem token anti-CSRF. |
| **#4** | **CWE-862** | *Missing Authorization* | Rota ou função sensível acessível sem checagem de permissão. |
| **#6** | **CWE-22** | *Path Traversal* | Manipulação de caminhos de arquivo (`../../etc/passwd`). |
| **#12** | **CWE-434** | *Unrestricted Upload of File with Dangerous Type* | Upload de arquivos executáveis/maliciosos sem validação no servidor. |
| **#17** | **CWE-863** | *Incorrect Authorization* | Verificação de permissão implementada de forma falha ou incompleta. |
| **#18** | **CWE-20** | *Improper Input Validation* | Falta de validação sintática/semântica no servidor. |
| **#19** | **CWE-284** | *Improper Access Control* | Categoria ampla de falhas de controle de acesso. |
| **#20** | **CWE-200** | *Exposure of Sensitive Information to an Unauthorized Actor* | Vazamento de dados, stack traces ou segredos em respostas HTTP. |
| **#21** | **CWE-306** | *Missing Authentication for Critical Function* | Páginas administrativas abertas sem exigir login. |
| **#24** | **CWE-639** | *Authorization Bypass Through User-Controlled Key* | Base técnica do **IDOR** (trocar `?id=10` por `?id=11`). |
| **#25** | **CWE-770** | *Allocation of Resources Without Limits or Throttling* | Ausência de limite de requisições/tentativas (permite força bruta). |

### OWASP Web Security Testing Guide (WSTG)

O **OWASP WSTG** (`wstg.owasp.org`, versão estável v4.2 e evolução contínua) é o **manual prático de como testar** cada risco. Ele organiza centenas de casos de teste padronizados por códigos, como:
* **`WSTG-CONF`** (*Configuration and Deployment Management Testing*): configurações de servidor, cabeçalhos, permissões, debug.
* **`WSTG-ATHN`** (*Authentication Testing*): transporte criptografado (`ATHN-01`), credenciais padrão (`ATHN-02`), bloqueio de tentativas (`ATHN-03`), bypass (`ATHN-04`), política de senhas fracas (`ATHN-07`).
* **`WSTG-ATHZ`** (*Authorization Testing*): bypass de autorização, escalação de privilégios e **IDOR (`WSTG-ATHZ-04`)**.
* **`WSTG-INPV`** (*Input Validation Testing*): **XSS Refletido (`WSTG-INPV-01`)**, **XSS Armazenado (`WSTG-INPV-02`)**, **SQL Injection (`WSTG-INPV-05`)**.
* **`WSTG-ERRH`** (*Error Handling Testing*): vazamento de detalhes internos e *stack traces* em mensagens de erro (`WSTG-ERRH-01`).

---

## 5. Principais Vulnerabilidades Web Explicadas de Forma Didática

A seguir, cada vulnerabilidade essencial para um aluno de Desenvolvimento de Sistemas é explicada com **o que é**, **exemplo testável em laboratório**, **referências oficiais** e **como corrigir**.

---

### 5.1 Cross-Site Scripting (XSS) — Refletido e Armazenado

* **Mapeamento:** OWASP Top 10:2025 **A05** (A03:2021) | **CWE-79** (#1 no CWE Top 25 2025) | **WSTG-INPV-01 / WSTG-INPV-02**.
* **O que é:** Acontece quando a aplicação pega dados enviados pelo usuário e os exibe de volta no navegador **sem neutralizar/codificar caracteres especiais HTML** (`<`, `>`, `"`, `'`, `&`). O navegador não consegue distinguir o que era "texto digitado pelo usuário" do que é "código HTML/JavaScript da página" e **executa o script** no computador da vítima.

#### Tipo 1: XSS Refletido (*Reflected XSS*)
O código malicioso é enviado na própria requisição (geralmente na URL ou formulário de busca) e "refletido" imediatamente na resposta da página.
* **Exemplo de laboratório:** Imagine uma página de busca `buscar.php?q=caderno` que exibe:
  ```html
  <p>Resultados para: caderno</p>
  ```
  Se o aluno digitar na busca o payload:
  ```html
  <script>alert('XSS-Refletido')</script>
  ```
  ou (quando `<script>` é filtrado de forma ingênua):
  ```html
  <img src="x" onerror="alert('XSS-Refletido')">
  ```
  e o servidor imprimir sem codificação, o navegador abre um alerta JavaScript. Em um ataque real, em vez de `alert()`, o atacante envia um link malicioso à vítima para roubar *cookies* de sessão, tokens ou redirecionar para página falsa.

#### Tipo 2: XSS Armazenado (*Stored XSS*)
É ainda mais grave porque o payload fica **salvo no banco de dados** (por exemplo, em um comentário de fórum, nome de usuário, descrição de produto ou avaliação). Toda vez que **qualquer usuário ou administrador** abrir aquela página, o script é executado automaticamente.
* **Exemplo de laboratório:** Em uma tela de comentários de um blog escolar de laboratório, o aluno publica:
  ```html
  Ótima aula! <img src=x onerror="alert('XSS-Armazenado')">
  ```
  Ao recarregar a página (ou acessá-la com outro usuário na sala), o pop-up dispara para todos que visualizam o comentário.

* **Como prevenir (OWASP XSS Prevention Cheat Sheet):**
  1. **Codificação de saída sensível ao contexto (*Context-Aware Output Encoding*):** Converter `<` em `&lt;`, `>` em `&gt;` etc. antes de renderizar no HTML (motores de template modernos como React, Angular, Jinja2/Twig com *autoescape* já fazem isso por padrão — o perigo volta ao usar `innerHTML`, `dangerouslySetInnerHTML` ou concatenação manual).
  2. No JavaScript puro, usar `element.textContent` em vez de `element.innerHTML`.
  3. Configurar cabeçalho **`Content-Security-Policy` (CSP)** e marcar cookies de sessão com a flag **`HttpOnly`** (impede acesso via `document.cookie`).

---

### 5.2 Injeção de SQL (*SQL Injection* — SQLi)

* **Mapeamento:** OWASP Top 10:2025 **A05** (A03:2021) | **CWE-89** (#2 no CWE Top 25 2025) | **WSTG-INPV-05**.
* **O que é:** Ocorre quando a aplicação constrói uma consulta ao banco de dados **concatenando texto digitado pelo usuário diretamente dentro do comando SQL**. Assim, a entrada deixa de ser apenas um "dado" e passa a alterar a **lógica do comando SQL**.

* **Exemplo didático de código vulnerável (PHP/Node/Python/Java por concatenação):**
  ```sql
  SELECT id, nome FROM usuarios WHERE email = '$email' AND senha = '$senha';
  ```
* **Exemplo testável em laboratório (Bypass de Login):**
  No campo **E-mail**, o aluno digita:
  ```text
  admin@escola.lab' OR '1'='1' -- 
  ```
  *(Nota: em SQLite/PostgreSQL/SQL Server usa-se `-- `; em MySQL usa-se `-- ` com espaço após os dois hífens ou `#`).*
  A consulta resultante no servidor vira:
  ```sql
  SELECT id, nome FROM usuarios WHERE email = 'admin@escola.lab' OR '1'='1' -- ' AND senha = '123';
  ```
  Como `'1'='1'` é **sempre verdadeiro** e o restante da linha foi comentado (`-- `), o banco retorna o primeiro usuário (geralmente o administrador) e o sistema autentica o invasor **sem saber a senha**.
* **Outro teste clássico de laboratório:** Em uma busca de produtos, digitar `'` (apenas uma aspa simples). Se a página quebrar exibindo um erro como `You have an error in your SQL syntax...`, há forte indício de SQL Injection (e também de falha no tratamento de erros).

* **Como prevenir:**
  * Usar sempre **Consultas Parametrizadas (*Prepared Statements*)** ou ORMs de forma segura (sem interpolar strings). Com parâmetros (`WHERE email = ? AND senha = ?`), o banco trata toda a entrada estritamente como valor literal, nunca como instrução SQL.

---

### 5.3 Controle de Acesso Quebrado (*Broken Access Control*)

* **Mapeamento:** OWASP Top 10:2025 **A01** (e A01:2021 — risco #1 em ambos!) | **CWE-862**, **CWE-863**, **CWE-284**, **CWE-306**, **CWE-639** | **WSTG-ATHZ**.
* **O que é:** Autenticação responde **"quem é você?"**; autorização/controle de acesso responde **"o que você tem permissão para fazer ou ver?"**. Quando o controle de acesso falha, um visitante não logado ou um usuário comum consegue acessar páginas, ações ou registros que não lhe pertencem.

#### Subcaso A: Abrir página protegida sem login (*Forced Browsing* / Ausência de Autenticação)
* **Exemplo de laboratório:** O botão "Painel Administrativo" só aparece no menu depois do login. Porém, se alguém digitar diretamente na barra de endereços do navegador `http://localhost:3000/admin/usuarios` ou `http://localhost:3000/relatorio-notas.php` **sem ter feito login**, a página abre normalmente porque o desenvolvedor apenas "escondeu o botão" no menu em vez de validar a sessão no servidor.

#### Subcaso B: IDOR (*Insecure Direct Object Reference* — Referência Direta Insegura a Objeto)
* **Mapeamento específico:** **CWE-639** (*Authorization Bypass Through User-Controlled Key*) | **WSTG-ATHZ-04**. (Em APIs modernas, também chamado pela OWASP API Security de **BOLA — *Broken Object Level Authorization***).
* **Exemplo de laboratório:** O aluno João faz login (seu ID é `105`) e clica em "Meu Boletim". O navegador abre:
  `http://localhost:3000/boletim?aluno_id=105`  
  João altera manualmente o número na URL para:  
  `http://localhost:3000/boletim?aluno_id=106`  
  Se o back-end apenas executar `SELECT * FROM boletins WHERE aluno_id = $_GET['aluno_id']` **sem conferir** se `aluno_id` pertence ao usuário logado na sessão (ou se ele é professor/admin), João verá os dados e notas da colega Maria!

* **Como prevenir (OWASP Authorization Cheat Sheet):**
  * Aplicar o princípio de **negar por padrão (*Deny by Default*)**.
  * Validar permissões **no servidor a cada requisição**, verificando tanto o papel do usuário (ex.: `role === 'ADMIN'`) quanto a posse do recurso (`registro.usuarioId === sessao.usuarioId`).

---

### 5.4 Falhas de Autenticação (*Authentication Failures*)

* **Mapeamento:** OWASP Top 10:2025 **A07** (A07:2021) | **CWE-287**, **CWE-306**, **CWE-770** | **WSTG-ATHN** | **OWASP Authentication Cheat Sheet**.

Essa categoria reúne diversos erros comuns em telas de login, cadastro e recuperação de senha:

1. **Força Bruta e Ausência de Limite de Tentativas (*Rate Limiting / Lockout*):**
   * **O que é:** O sistema permite tentar milhares de senhas por segundo para a mesma conta sem bloquear temporariamente, atrasar respostas (*throttling*) ou exigir verificação adicional (**WSTG-ATHN-03**, **CWE-770**).
   * **Teste em laboratório:** Enviar 10, 20 ou 50 requisições erradas seguidas para o login de um usuário de teste e observar se o sistema continua respondendo normalmente sem bloqueio ou limite.

2. **Enumeração de Usuários por Mensagem de Erro Diferente:**
   * **O que é:** A tela de login ou de "Esqueci minha senha" revela se um e-mail/usuário existe no banco de dados ao retornar mensagens distintas. Isso permite que um atacante monte uma lista de contas válidas para atacar depois.
   * **Exemplos diretos do OWASP Authentication Cheat Sheet:**
     * *Vulnerável:* `"Usuário não encontrado"` / `"This email address doesn't exist in our database"` quando o usuário não existe, versus `"Senha incorreta"` ou `"Login failed; account disabled"` quando existe.
     * *Seguro (mensagem genérica e uniforme):* **`"Falha no login; usuário ou senha inválidos."`** (*"Login failed; Invalid user ID or password."*) — com o mesmo código HTTP e tempo de resposta equivalente. E na recuperação de senha: **`"Se esse e-mail estiver em nossa base de dados, enviaremos um link de redefinição de senha."`**

3. **Política de Senha Fraca (`WSTG-ATHN-07`):**
   * **O que é:** Aceitar senhas curtas ou triviais como `123456`, `admin`, `senha`, `qwerty` ou iguais ao nome do usuário, além de armazenar senhas em texto puro ou com hash fraco sem sal (ex.: MD5/SHA-1 simples em vez de Argon2id ou bcrypt).
   * **Teste em laboratório:** Tentar cadastrar um usuário novo com senha `123` ou `123456` e verificar se o sistema aceita.

4. **Senha Exibida / Exposta:**
   * **O que é:** O campo de senha usa `<input type="text">` em vez de `<input type="password">` (permitindo que alguém atrás da tela leia — *shoulder surfing*), ou o formulário envia a senha via método HTTP **`GET`** expondo-a na URL (`/login?user=ana&pass=Segredo123`, que fica salva no histórico do navegador e nos logs do servidor/proxy), ou ainda a API devolve o campo `senha` no JSON de resposta de `/api/usuarios`.

---

### 5.5 Exposição de Dados (*Data Exposure*)

* **Mapeamento:** OWASP Top 10:2025 **A04 (Cryptographic Failures)**, **A02 (Security Misconfiguration)** e **A10 (Mishandling of Exceptional Conditions)** | **CWE-200** (#20 no CWE Top 25 2025) | **WSTG-ERRH-01**.
* **O que é:** O sistema revela informações confidenciais de usuários ou detalhes internos da infraestrutura para quem não deveria vê-los.
* **Exemplos testáveis em laboratório:**
  * **Mensagens de erro detalhadas / *Stack Traces*:** Forçar um erro inesperado (ex.: enviar texto onde se espera número em `/produto?id=abc`) e o sistema exibir na tela o caminho das pastas do servidor (`/var/www/app/controllers/ProdutoController.php linha 42`), a versão do banco de dados ou a consulta SQL completa (*OWASP Error Handling Cheat Sheet*).
  * **Comentários HTML e código-fonte no cliente:** Inspecionar o código-fonte da página (`Ctrl+U`) e encontrar comentários deixados por desenvolvedores com senhas de teste, chaves de API ou rotas ocultas (`<!-- usuário de teste: suporte@escola.lab / Senha@2024 -->`).
  * **Dados trafegando sem criptografia (HTTP em vez de HTTPS):** Interceptar o tráfego de login em ambiente de laboratório e ver usuário e senha viajando em texto legível (`WSTG-ATHN-01`).
  * **Over-posting / Exposição em API JSON:** A interface mostra apenas nome e turma, mas ao abrir a aba *Network* do navegador percebe-se que a API retorna `cpf`, `hash_senha` e `telefone` no JSON.

---

### 5.6 Configurações Inseguras (*Security Misconfiguration*)

* **Mapeamento:** OWASP Top 10:2025 **A02** (A05:2021) | **WSTG-CONF**.
* **O que é:** O código da aplicação pode até estar razoável, mas o servidor, o banco de dados, o framework ou os cabeçalhos HTTP foram deixados com configurações padrão, permissivas ou de desenvolvimento em um ambiente exposto.
* **Exemplos testáveis em laboratório:**
  * **Credenciais padrão (`WSTG-ATHN-02`):** Painel administrativo ou banco acessível com `admin/admin`, `root/root` ou `admin/1234`.
  * **Modo Debug ativo em produção:** Frameworks (Django `DEBUG=True`, Laravel `APP_DEBUG=true`, Express exibindo stack trace) mostrando variáveis de ambiente e segredos quando ocorre erro.
  * **Listagem de diretórios (*Directory Listing*):** Acessar `http://localhost:3000/uploads/` ou `/backup/` e o servidor listar todos os arquivos da pasta para download.
  * **Ausência de cabeçalhos de segurança HTTP:** Falta de `X-Content-Type-Options: nosniff`, `X-Frame-Options` / `CSP frame-ancestors` (contra *clickjacking*), `Content-Security-Policy` e `Strict-Transport-Security` (HSTS).

---

## 6. Por que Validação Só no Navegador (Front-end) Não é Segurança

Um erro muito comum de quem está começando em Desenvolvimento de Sistemas é acreditar que colocar atributos HTML5 ou `if` em JavaScript protege a aplicação.

Por exemplo, um aluno cria um formulário de cadastro de nota ou usuário:
```html
<form action="/atualizar-perfil" method="POST">
  <input type="text" name="nome" required maxlength="50" pattern="[A-Za-z ]+">
  <input type="hidden" name="perfil" value="aluno">
  <button type="submit">Salvar</button>
</form>
```

### A Regra Fundamental: O Cliente é Controlado pelo Usuário (e pelo Atacante)

Tudo o que roda no navegador (HTML, CSS, JavaScript, cookies locais, campos ocultos) está na máquina de quem acessa o site. Validação no front-end é excelente para **usabilidade (UX)** — dá resposta rápida se o usuário esqueceu o `@` do e-mail sem precisar recarregar a página —, mas oferece **zero garantia de segurança**.

### 3 Formas Simples de Contornar Validações de Front-end em Segundos

1. **Pelo DevTools do próprio navegador (`F12`):**
   * Qualquer pessoa clica com o botão direito no campo, escolhe *Inspecionar*, apaga `maxlength="50"`, remove `required` ou `pattern`, muda `<input type="hidden" name="perfil" value="aluno">` para `value="admin"`, ou desabilita o JavaScript e envia o formulário normalmente.
2. **Enviando a requisição direto pelo terminal (`curl`) ou Postman:**
   * Um atacante nem precisa abrir o navegador! Ele envia um `POST` diretamente para o endereço do servidor com qualquer payload:
     ```bash
     curl -X POST http://localhost:3000/atualizar-perfil \
       -d "nome=<script>alert(1)</script>&perfil=admin"
     ```
     O HTML5 e o JavaScript do front-end sequer foram executados.
3. **Usando um Proxy Interceptador (OWASP ZAP ou Burp Suite):**
   * O usuário digita um valor aparentemente válido no navegador (ex.: `nome=Joao`), passa por todas as validações JavaScript, e o proxy intercepta a requisição HTTP **no meio do caminho** antes de chegar ao servidor, alterando `nome=Joao` para `nome=' OR '1'='1` ou `preco=0.01`.

> **Conclusão:** Validação no front-end = **conforto para o usuário**. Validação, sanitização, autenticação e autorização no back-end (servidor) = **segurança real**.

---

## 7. Transformando Vulnerabilidades em Casos de Teste Automatizados de Interface (Estilo Selenium IDE)

Testadores e desenvolvedores podem transformar verificações manuais de segurança em **testes de regressão automatizados de interface** usando o **Selenium IDE** (`selenium.dev/selenium-ide`). Assim, toda vez que o código for alterado, a equipe garante que uma falha já corrigida não voltou (*regressão*).

### Como funcionam os comandos do Selenium IDE (*Selenese*)

No Selenium IDE, cada passo possui três colunas: **`Command` | `Target` | `Value`**. Os principais comandos usados nos exemplos abaixo são:
* `open`: abre uma URL (relativa ou absoluta).
* `type`: limpa e digita um texto no elemento localizado por `Target` (ex.: `id=email`, `css=input[name="q"]`).
* `click`: clica em um botão ou link.
* `assertText`: verifica se o texto visível do elemento é igual ao esperado; **se falhar, aborta o teste imediatamente**.
* `assertNotText`: verifica que o elemento **não** contém determinado texto (útil para garantir que erros de banco não aparecem).
* `assertTitle`: verifica o título (`<title>`) da página atual; aborta se falhar.
* `verifyText`: parecido com `assertText`, mas em caso de falha **registra o erro e continua** executando os próximos passos.
* `assertElementPresent` / `assertElementNotPresent`: verifica se um seletor CSS/XPath existe ou não na página.
* `executeScript`: executa um trecho JavaScript na página para checar propriedades do DOM (ex.: verificar se um alerta XSS foi disparado ou se uma variável global foi alterada).

> **Importante sobre escopo de ferramenta:** O Selenium IDE testa **a camada de interface no navegador**. Ele é excelente para automatizar testes regressivos de mensagens de erro, bloqueio de acesso na UI, evasão de tags XSS renderizadas e atributos de formulário (`type="password"`). Porém, ele **não** inspeciona cabeçalhos HTTP de resposta nem testa requisições puras de API sem navegador — para isso, combina-se com **OWASP ZAP**, **Burp Suite** ou testes automatizados de API.

### Casos de Teste Prontos (Estilo Selenium IDE) para Cada Vulnerabilidade

#### Caso de Teste 1: XSS Refletido na Busca (`CT-SEC-01`)
* **Objetivo:** Garantir que payloads HTML/JS na busca sejam exibidos como texto literal (escapados) e não executados.
* **Passos no Selenium IDE:**

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/busca` | | Abre a página de pesquisa do laboratório. |
| 2 | `type` | `id=campo-busca` | `<img src=x onerror="window.__xss=true">` | Insere payload XSS controlado (sem usar `alert()`, pois `alert` trava o driver). |
| 3 | `click` | `id=btn-buscar` | | Submete a busca. |
| 4 | `assertElementNotPresent` | `css=#resultado img[onerror]` | | Garante que a tag `<img>` maliciosa não foi inserida como HTML ativo no DOM. |
| 5 | `executeScript` | `return window.__xss === undefined` | `xssNaoExecutou` | Verifica que nenhum script alterou a variável global. |
| 6 | `assert` | `xssNaoExecutou` | `true` | Falha o teste se o payload tiver sido executado. |

*(Para **XSS Armazenado**, o fluxo inclui abrir a página de comentários, enviar o payload no formulário, recarregar a página com `open` novamente e executar os mesmos `assertElementNotPresent` e `executeScript`.)*

---

#### Caso de Teste 2: SQL Injection na Tela de Login (`CT-SEC-02`)
* **Objetivo:** Garantir que o payload clássico `' OR '1'='1' -- ` não autentique o usuário nem exiba erros de SQL.

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/login` | | Abre a tela de login. |
| 2 | `type` | `id=email` | `admin@escola.lab' OR '1'='1' -- ` | Injeta payload SQLi no campo de e-mail. |
| 3 | `type` | `id=senha` | `qualquercoisa` | Preenche senha aleatória. |
| 4 | `click` | `id=btn-entrar` | | Tenta autenticar. |
| 5 | `assertTitle` | `Login - Sistema Escolar` | | Garante que continuou na tela de login (não redirecionou ao Painel). |
| 6 | `assertText` | `id=msg-erro` | `Falha no login; usuário ou senha inválidos.` | Confirma mensagem genérica segura. |
| 7 | `assertNotText` | `css=body` | `SQL syntax` | Confirma que não vazou erro de banco de dados. |

---

#### Caso de Teste 3: Controle de Acesso Quebrado — Página Protegida Sem Login (`CT-SEC-03`)
* **Objetivo:** Garantir que um usuário anônimo não consiga abrir `/admin/usuarios` diretamente pela URL (*Forced Browsing*).

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/logout` | | Garante que não há sessão ativa. |
| 2 | `open` | `/admin/usuarios` | | Tenta acessar rota administrativa diretamente. |
| 3 | `assertTitle` | `Login - Sistema Escolar` | | Verifica se o sistema redirecionou para o login (ou exibe tela de 401/403). |
| 4 | `assertElementNotPresent` | `id=tabela-usuarios-admin` | | Confirma que a tabela administrativa não foi renderizada. |

---

#### Caso de Teste 4: Controle de Acesso Quebrado — IDOR no Boletim (`CT-SEC-04`)
* **Objetivo:** Garantir que o aluno A (`id=105`) não visualize dados do aluno B (`id=106`) ao manipular a URL.

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/login` | | Abre tela de login. |
| 2 | `type` | `id=email` | `aluno105@escola.lab` | Usuário de teste 105. |
| 3 | `type` | `id=senha` | `SenhaForte!2026` | Senha válida do aluno 105. |
| 4 | `click` | `id=btn-entrar` | | Realiza login. |
| 5 | `open` | `/boletim?aluno_id=106` | | Tenta acessar diretamente o boletim do aluno 106. |
| 6 | `assertText` | `id=msg-erro` | `Acesso negado.` | Verifica bloqueio explícito de autorização. |
| 7 | `assertNotText` | `css=body` | `Maria Oliveira` | Garante que dados do aluno 106 não aparecem na página. |

---

#### Caso de Teste 5: Enumeração de Usuários por Mensagem de Erro (`CT-SEC-05`)
* **Objetivo:** Verificar que usuário inexistente e usuário existente com senha errada produzem **exatamente a mesma mensagem**.

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/login` | | Abre login. |
| 2 | `type` | `id=email` | `naoexiste999@escola.lab` | E-mail inexistente. |
| 3 | `type` | `id=senha` | `Errada123!` | Senha qualquer. |
| 4 | `click` | `id=btn-entrar` | | Submete. |
| 5 | `assertText` | `id=msg-erro` | `Falha no login; usuário ou senha inválidos.` | Valida mensagem para usuário inexistente. |
| 6 | `type` | `id=email` | `aluno105@escola.lab` | E-mail válido existente. |
| 7 | `type` | `id=senha` | `Errada123!` | Senha errada. |
| 8 | `click` | `id=btn-entrar` | | Submete. |
| 9 | `assertText` | `id=msg-erro` | `Falha no login; usuário ou senha inválidos.` | Confirma mensagem idêntica, impedindo enumeração. |

---

#### Caso de Teste 6: Ausência de Limite de Tentativas / Força Bruta (`CT-SEC-06`)
* **Objetivo:** Verificar que após `N` tentativas inválidas (ex.: 5), o sistema aplica bloqueio temporário ou limite de taxa.

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/login` | | Abre login. |
| 2 | `times` | `6` | | Repete 6 vezes o bloco de tentativa errada (laço nativo do Selenium IDE). |
| 3 | `type` | `id=email` | `teste-bloqueio@escola.lab` | E-mail de teste. |
| 4 | `type` | `id=senha` | `SenhaErrada1!` | Senha incorreta. |
| 5 | `click` | `id=btn-entrar` | | Tenta logar. |
| 6 | `end` | | | Fim do laço `times`. |
| 7 | `assertText` | `id=msg-erro` | `Muitas tentativas inválidas. Aguarde antes de tentar novamente.` | Verifica ativação da proteção contra força bruta. |

---

#### Caso de Teste 7: Senha Fraca e Senha Exibida na UI (`CT-SEC-07`)
* **Objetivo:** Garantir que o campo de senha mascara os dígitos (`type="password"`) e que o cadastro rejeita senhas triviais (`123456`).

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/cadastro` | | Abre tela de cadastro. |
| 2 | `assertElementPresent` | `css=input#senha[type="password"]` | | Verifica que o input não está exposto como `type="text"`. |
| 3 | `type` | `id=nome` | `Aluno Teste` | Preenche nome. |
| 4 | `type` | `id=email` | `novo@escola.lab` | Preenche e-mail. |
| 5 | `type` | `id=senha` | `123456` | Tenta senha fraca proibida. |
| 6 | `click` | `id=btn-cadastrar` | | Tenta cadastrar. |
| 7 | `assertText` | `id=msg-erro` | `A senha deve atender aos requisitos mínimos de segurança.` | Confirma rejeição da senha fraca. |

---

#### Caso de Teste 8: Exposição de Dados em Erros e Configurações Inseguras (`CT-SEC-08`)
* **Objetivo:** Garantir que entradas inválidas não exponham *stack traces* e que pastas internas não listem arquivos.

| # | Command | Target | Value | Objetivo do Passo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `open` | `/produto?id=texto_invalido` | | Força erro de tipo no parâmetro. |
| 2 | `verifyNotText` | `css=body` | `Exception` | Registra erro caso apareça stack trace com `Exception`. |
| 3 | `verifyNotText` | `css=body` | `Traceback` | Garante ausência de stack trace Python. |
| 4 | `open` | `/uploads/` | | Acessa diretório de uploads. |
| 5 | `assertNotText` | `css=title` | `Index of /uploads` | Confirma que a listagem de diretório está desativada. |

---

## 8. Ferramentas Práticas para Aprender e Testar Segurança

No mercado e no ensino técnico, três ferramentas gratuitas formam o conjunto ideal para aprender teste de segurança web:

### 1. OWASP Juice Shop (`owasp.org/www-project-juice-shop/`)
* **O que é:** Uma aplicação web moderna e **intencionalmente insegura**, construída com **Node.js, Express e Angular**, que simula uma loja virtual real de sucos.
* **Por que usar no SENAI:** Possui mais de 100 desafios graduados (de 1 a 6 estrelas) cobrindo todas as categorias do OWASP Top 10, com um **Placar (*Score Board*)** interativo que reconhece automaticamente quando o aluno resolve uma falha (XSS, SQLi, IDOR, exposição de dados, manipulação de preços no carrinho etc.). Pode ser executada localmente via Docker ou Node.js, sem risco jurídico.

### 2. OWASP ZAP — Zed Attack Proxy (`zaproxy.org`)
* **O que é:** O scanner de vulnerabilidades web *open-source* mais utilizado no mundo (atualmente mantido com suporte e patrocínio da **Checkmarx** como *ZAP by Checkmarx*).
* **Principais recursos para QA e desenvolvedores:**
  * **Proxy Interceptador:** Fica entre o navegador e o servidor, permitindo inspecionar e modificar requisições HTTP/HTTPS.
  * **Spider / AJAX Spider:** Mapeia automaticamente todas as rotas e links da aplicação (inclusive SPAs em Angular/React).
  * **Passive Scan (Varredura Passiva):** Analisa o tráfego enquanto você navega normalmente pela aplicação, **sem enviar ataques**, apontando cabeçalhos ausentes, cookies sem `HttpOnly`/`Secure` e informações expostas. Excelente para começar com segurança em testes de QA!
  * **Active Scan (Varredura Ativa):** Envia payloads automatizados (SQLi, XSS etc.) — **só deve ser usado em ambiente de laboratório ou com autorização explícita**.
  * **HUD (*Heads Up Display*):** Exibe alertas e controles do ZAP diretamente sobre a página no navegador.

### 3. Burp Suite Community Edition (`portswigger.net/burp/communitydownload`)
* **O que é:** A versão gratuita da ferramenta da PortSwigger, amplamente usada por analistas de segurança e *pentesters* para testes **manuais**.
* **Principais recursos incluídos na edição Community:**
  * **Proxy:** Intercepta, pausa e edita requisições HTTP/HTTPS e WebSockets em tempo real (ideal para demonstrar o bypass da validação de front-end!).
  * **Repeater:** Permite pegar qualquer requisição capturada, modificar parâmetros (como `aluno_id=105` para `106` ou testar payloads SQLi) e reenviá-la quantas vezes quiser comparando as respostas.
  * **Intruder (limitado / *throttled*):** Permite automatizar testes com listas de payloads (ex.: testar força bruta ou enumeração), mas na edição Community possui limitação intencional de velocidade (*throttling*), enquanto a versão paga (Professional) não tem limitação e inclui scanner automatizado.

### Comparativo Rápido

| Ferramenta | Papel Principal na Aula/Projeto | Melhor Uso |
| :--- | :--- | :--- |
| **OWASP Juice Shop** | **Alvo de laboratório** | Praticar identificação e exploração de falhas em ambiente seguro. |
| **OWASP ZAP** | **Proxy + Scanner automático** | Descoberta de falhas passivas/ativas, mapeamento e integração em pipelines CI/CD. |
| **Burp Suite Community** | **Proxy + Teste manual cirúrgico** | Interceptar requisições, testar IDOR/SQLi no *Repeater* e provar falhas de front-end. |
| **Selenium IDE** | **Automação de regressão de UI** | Garantir em suítes de QA que correções de interface não regridam. |

---

## 9. Como Relatar uma Vulnerabilidade de Forma Responsável

Encontrar uma falha de segurança não basta: o profissional precisa saber **comunicar o problema sem agravar o risco**. Esse processo é chamado de **Divulgação Coordenada (ou Responsável) de Vulnerabilidades** (*Coordinated Vulnerability Disclosure* — CVD), documentado no **OWASP Vulnerability Disclosure Cheat Sheet** e praticado no Brasil por entidades como o **CERT.br** (para a internet brasileira) e o **CTIR Gov** (para a Administração Pública Federal).

### Boas Práticas ao Reportar
1. **Pare no mínimo necessário (Prova de Conceito segura):** Se você descobriu um IDOR ou SQL Injection, **não baixe** a base inteira de clientes nem altere dados reais. Mostre apenas a evidência mínima (ex.: resposta parcial com dados mascarados ou `SELECT version()`).
2. **Comunique em canal privado e direto:** Use o canal de segurança da organização (`security.txt`, e-mail de segurança ou sistema interno de chamados/issues privado). Nunca publique em redes sociais ou GitHub público antes que a correção seja aplicada.
3. **Dê tempo razoável para correção** antes de qualquer divulgação pública (quando autorizada).

### Modelo Profissional de Relatório de Vulnerabilidade (Para Alunos de QA/Dev)

| Campo do Relatório | O que preencher (Exemplo Didático) |
| :--- | :--- |
| **Título** | Quebra de Controle de Acesso (IDOR) na consulta de boletim escolar |
| **Severidade Estimada** | Alta (exposição de dados pessoais e acadêmicos de outros alunos) |
| **Classificação** | OWASP Top 10:2025 **A01** / **CWE-639** / **WSTG-ATHZ-04** |
| **Ativo / Endpoint Afetado** | `GET http://lab-senai.local/boletim?aluno_id=106` |
| **Pré-condições** | Estar autenticado com qualquer conta de perfil `aluno` (ex.: `aluno105`). |
| **Passos para Reproduzir** | 1. Fazer login como `aluno105@escola.lab`.<br>2. Acessar `/boletim?aluno_id=105`.<br>3. Alterar o parâmetro da URL para `aluno_id=106` e enviar a requisição. |
| **Resultado Atual (Evidência)** | O servidor retorna HTTP 200 OK exibindo o nome completo, CPF e notas da aluna 106. |
| **Resultado Esperado** | O servidor deve retornar HTTP 403 Forbidden (ou redirecionar com mensagem de acesso negado). |
| **Impacto (CIA e LGPD)** | Violação de **Confidencialidade** e descumprimento do Art. 46 da **LGPD**, com risco de exposição de dados pessoais de menores/estudantes. |
| **Recomendação de Correção** | Validar no back-end se `req.session.userId === Number(req.query.aluno_id)` ou se o usuário autenticado possui perfil `professor`/`admin`, preferindo obter o ID diretamente da sessão para consultas do próprio aluno. |

---

## 10. Casos Reais Documentados de Incidentes de Segurança

Estes casos reais comprovam por que vulnerabilidades aparentemente "simples" (falha de atualização, SQL Injection, XSS, controle de acesso quebrado e exposição de credenciais) causam prejuízos bilionários e afetam milhões de pessoas:

### 1. Equifax (2017) — Falha Conhecida Não Corrigida e Exposição Massiva
* **O que aconteceu:** Atacantes invadiram os sistemas da agência de crédito Equifax explorando uma vulnerabilidade crítica conhecida (**CVE-2017-5638**) no framework web **Apache Struts**, usada em seu portal de disputas online, que já possuía correção disponível meses antes do ataque.
* **Números verificados:** Dados pessoais e financeiros de aproximadamente **147 milhões de consumidores** foram expostos.
* **Consequência:** A Equifax firmou um acordo global com a **FTC** (*Federal Trade Commission*), o CFPB e 50 estados/territórios dos EUA comprometendo-se a pagar no mínimo **US$ 575 milhões** (podendo chegar a **US$ 700 milhões**).
* **Fontes:** [FTC — Equifax Data Breach Settlement](https://www.ftc.gov/enforcement/refunds/equifax-data-breach-settlement) | [NIST NVD — CVE-2017-5638](https://nvd.nist.gov/vuln/detail/CVE-2017-5638).

### 2. British Airways (2018) — Injeção de JavaScript Malicioso (Magecart / XSS de Cadeia de Suprimentos)
* **O que aconteceu:** Entre junho e setembro de 2018, invasores comprometeram o site e aplicativo da companhia aérea injetando um script JavaScript malicioso (ataque estilo *Magecart* / *web-skimming*) que capturava em tempo real nomes, endereços, números de cartão de crédito e códigos CVV digitados no checkout.
* **Números verificados:** Cerca de **429 mil** clientes e funcionários foram afetados.
* **Consequência:** Em outubro de 2020, a autoridade britânica de proteção de dados (**ICO**) aplicou uma multa definitiva de **£20 milhões** (após intenção inicial de £183,39 milhões) por falhas de segurança sob o Artigo 32 do GDPR.
* **Fontes:** Cobertura regulatória do ICO (GDPR / HSF Kramer / análises do caso British Airways 2020).

### 3. Capital One (2019) — SSRF + Controle de Acesso Quebrado em Nuvem
* **O que aconteceu:** Uma invasora explorou uma falha de **SSRF (*Server-Side Request Forgery*)** em um WAF mal configurado na AWS para consultar o serviço de metadados da instância e obter credenciais temporárias de uma role IAM. Como essa role possuía **permissões excessivas** (quebra do princípio do menor privilégio / *Broken Access Control*), ela conseguiu acessar e baixar dados de mais de **700 buckets S3**.
* **Números verificados:** Mais de **106 milhões de pessoas** afetadas (cerca de 100 milhões nos EUA e 6 milhões no Canadá).
* **Consequência:** Multa civil de **US$ 80 milhões** aplicada pelo órgão regulador norte-americano (OCC), além de acordo coletivo e adoção massiva do IMDSv2 na indústria de nuvem.
* **Fontes:** Divulgação oficial Capital One / OCC e análises técnicas da arquitetura AWS.

### 4. Ministério da Saúde / e-SUS Notifica (2020) e Apagão do ConecteSUS (2021) — Brasil
* **O que aconteceu:** No final de 2020, reportagens revelaram que credenciais de acesso (login e senha) expostas indevidamente em repositórios de código (GitHub) e fragilidades de integração permitiram acesso a bases cadastrais ligadas ao sistema **e-SUS Notifica** do Ministério da Saúde. Em dezembro de 2021, um ataque cibernético de grande porte tirou o portal do Ministério da Saúde e o aplicativo **ConecteSUS** do ar por quase duas semanas, comprometendo a emissão do Certificado Nacional de Vacinação contra a Covid-19.
* **Números verificados:** Os incidentes de exposição cadastral de 2020 envolveram informações de **mais de 200 milhões a 243 milhões de brasileiros** (incluindo pessoas falecidas).
* **Fontes:** *O Estado de S. Paulo*, *G1*, *Tecnoblog*, *JOTA* e audiências no **Senado Federal**.

### 5. Megavazamento de 223 Milhões de Brasileiros (2021) — Brasil
* **O que aconteceu:** Em janeiro de 2021, o laboratório **Dfndr Lab (da empresa PSafe)** revelou a comercialização e distribuição na internet de enormes bases de dados contendo CPFs, nomes completos, endereços, scores de crédito, fotos de rosto e informações de veículos e benefícios.
* **Números verificados:** Cerca de **223 milhões de CPFs** expostos (número superior à população viva na época por incluir pessoas falecidas).
* **Consequência e Investigação:** Foi o primeiro grande caso acompanhado pela **ANPD** com a LGPD já em vigor e originou a **Operação Deepwater** da **Polícia Federal** (deflagrada em 19 de março de 2021), que prendeu suspeitos de extrair e comercializar os pacotes consolidados de dados e apreendeu terabytes de arquivos.
* **Fontes:** [Agência Brasil (EBC)](https://agenciabrasil.ebc.com.br), *G1*, *FGV*, *El País*.

### 6. MOVEit Transfer (2023) — SQL Injection em Escala Global
* **O que aconteceu:** A partir de maio de 2023, o grupo cibercriminoso **Cl0p** explorou uma vulnerabilidade crítica de **SQL Injection** (*zero-day* **CVE-2023-34362**) no software corporativo de transferência de arquivos **MOVEit Transfer** (da Progress Software), obtendo acesso não autenticado ao banco de dados, implantando uma *web shell* (*LEMURLOOT*) e exfiltrando arquivos em massa.
* **Números verificados:** Segundo rastreamentos da **Emsisoft** e **KonBriefing**, **mais de 2.700 organizações** e entre **94 milhões e 96 milhões de indivíduos** foram impactados em governos, bancos, saúde e educação.
* **Fontes:** [CISA/FBI Advisory AA23-158A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a), MITRE CVE-2023-34362, KonBriefing / Emsisoft.

---

## 11. Roteiro de Prática Guiada de 90 Minutos em Site Escolar de Laboratório

Este roteiro foi planejado para uma aula presencial de laboratório (90 minutos) no curso técnico em Desenvolvimento de Sistemas do SENAI, usando uma aplicação escolar local controlada (ex.: **Portal Acadêmico Lab-SENAI** ou **OWASP Juice Shop** em `http://localhost:3000`).

### Pré-requisitos do Laboratório
* Rede isolada ou servidor local (`localhost` / container Docker em cada máquina da bancada).
* Navegador Chrome/Firefox com **DevTools (`F12`)** e extensão **Selenium IDE** instalados.
* **OWASP ZAP** (ou **Burp Suite Community**) instalado para demonstração de interceptação e varredura passiva.
* Ficha de **Termo de Compromisso Ético de Laboratório** lida pelo professor.

### Cronograma Minuto a Minuto (90 Minutos)

| Tempo | Etapa | Atividade Prática do Aluno e Mediação do Docente |
| :--- | :--- | :--- |
| **00–10 min** | **1. Pacto Ético e Contextualização** | Docente apresenta a tríade CIA, o Art. 154-A do Código Penal e a regra de ouro: *testes apenas no alvo `localhost:3000`*. Alunos verificam se o site de laboratório está no ar e criam um usuário de teste (`aluno1@escola.lab`). |
| **10–25 min** | **2. Quebrando o Mito da Validação Front-end** | No formulário de cadastro/perfil do laboratório, alunos tentam enviar nome vazio ou alterar um campo `<input type="hidden">` / `maxlength` usando o **DevTools (`F12`)** (e o docente demonstra a interceptação com Burp/ZAP Proxy). Reflexão: *se o servidor aceitou, a segurança falhou*. |
| **25–45 min** | **3. Caça a Injeções (SQLi e XSS)** | **Parte A (10 min):** Na tela de login do lab, testar aspa simples (`'`) e o payload `' OR '1'='1' -- ` para observar erro SQL ou bypass de login.<br>**Parte B (10 min):** Na barra de pesquisa (XSS Refletido) e nos comentários (XSS Armazenado), testar `<img src=x onerror="alert('XSS-Lab')">`. Observar a diferença entre dado escapado e script executado. |
| **45–65 min** | **4. Controle de Acesso e Autenticação** | 1. **Forced Browsing:** Sair da conta e tentar abrir `/admin` direto na URL.<br>2. **IDOR:** Logar como `aluno1` e trocar `?id=1` para `?id=2` na URL de perfil/boletim.<br>3. **Autenticação:** Testar usuário inexistente vs. usuário existente com senha errada (analisando enumeração), verificar se o campo senha usa `type="password"` e testar senha `123456`. |
| **65–80 min** | **5. Automação no Selenium IDE + Olhar no ZAP** | Em duplas, os alunos gravam/montam **2 casos de teste automatizados no Selenium IDE** (ex.: um para XSS/SQLi e outro para mensagem genérica de erro de login ou bloqueio de IDOR) usando `open`, `type`, `click`, `assertText` e `assertNotText`. Paralelamente, rodam o **Passive Scan do OWASP ZAP** no fluxo navegado para ver alertas de cabeçalhos ausentes. |
| **80–90 min** | **6. Relatório Responsável e Debriefing** | Cada dupla preenche um mini **Relatório de Vulnerabilidade** (1 falha encontrada: título, categoria OWASP/CWE, passos, evidência, impacto na LGPD e como corrigir no back-end). Encerramento com revisão ética e entrega da atividade. |

### Checklist de Avaliação Rápida da Prática
* [ ] O aluno respeitou o escopo exclusivo do ambiente de laboratório?
* [ ] Conseguiu demonstrar por que a validação no navegador não impede envio de dados alterados ao servidor?
* [ ] Identificou corretamente ao menos 1 falha de injeção/XSS e 1 falha de controle de acesso/autenticação?
* [ ] Criou caso de teste automatizado no estilo Selenium IDE com comando `assert*` verificando o comportamento seguro esperado?
* [ ] Redigiu o relato da falha propondo correção técnica real no servidor (ex.: *Prepared Statements*, checagem de sessão, *output encoding*)?

---

## 12. Quiz de Verificação (15 Questões de Múltipla Escolha com Gabarito Comentado)

### Questões

**1. De acordo com o syllabus ISTQB CTFL 4.0.1 e a norma ISO/IEC 25010:2023, por que o teste de segurança é classificado como um teste não funcional?**  
A) Porque não pode ser executado por seres humanos, apenas por ferramentas automáticas.  
B) Porque avalia atributos de qualidade sobre *quão bem* o sistema protege dados e resiste a ataques, em vez de validar apenas se uma regra de negócio entrega um resultado funcional.  
C) Porque só deve ser executado após o sistema entrar em produção para clientes reais.  
D) Porque substitui completamente todos os testes funcionais de uma aplicação web.

**2. Na atualização da norma ISO/IEC 25010:2023, qual nova subcaracterística foi formalmente adicionada à característica Segurança (*Security*)?**  
A) Usabilidade (*Usability*)  
B) Portabilidade (*Portability*)  
C) Resistência (*Resistance*)  
D) Manutenibilidade (*Maintainability*)

**3. Um aluno descobre que pode alterar seu próprio boletim no banco de dados através de uma falha no portal escolar. Qual pilar da tríade CIA foi diretamente violado?**  
A) Disponibilidade  
B) Integridade  
C) Não Repúdio  
D) Portabilidade

**4. Sobre o crime de invasão de dispositivo informático (Art. 154-A do Código Penal, criado pela Lei 12.737/2012 e alterado pela Lei 14.155/2021), assinale a alternativa CORRETA:**  
A) Testar vulnerabilidades em um site comercial sem autorização não é crime se o testador não apagar nenhum arquivo.  
B) A Lei 14.155/2021 reduziu a pena para advertência verbal quando o ataque parte de estudantes.  
C) Invadir dispositivo informático alheio sem autorização expressa ou tácita, para obter, adulterar ou destruir dados ou instalar vulnerabilidades para vantagem ilícita, prevê pena base de reclusão de 1 a 4 anos e multa.  
D) O Art. 154-A aplica-se apenas a bancos, não abrangendo sites escolares ou empresas privadas.

**5. De acordo com a LGPD (Lei 13.709/2018) e a Resolução CD/ANPD nº 15/2024, qual é o prazo geral para o controlador comunicar à ANPD e aos titulares um incidente de segurança que possa acarretar risco ou dano relevante?**  
A) 3 dias úteis, contados a partir da ciência de que o incidente afetou dados pessoais (em dobro para agentes de pequeno porte).  
B) 24 horas corridas após a compra do servidor.  
C) 90 dias após o fim do contrato do desenvolvedor.  
D) Não há obrigação legal de comunicar incidentes no Brasil.

**6. Qual categoria ocupa o 1º lugar (A01) tanto no OWASP Top 10:2021 quanto na versão mais recente publicada, o OWASP Top 10:2025?**  
A) *Injection*  
B) *Broken Access Control*  
C) *Cryptographic Failures*  
D) *Security Misconfiguration*

**7. No ranking oficial *2025 CWE Top 25 Most Dangerous Software Weaknesses*, quais ocupam respectivamente a 1ª e a 2ª posições?**  
A) CWE-79 (Cross-site Scripting / XSS) e CWE-89 (SQL Injection)  
B) CWE-200 (Exposição de Dados) e CWE-770 (Falta de Limite de Recursos)  
C) CWE-639 (IDOR) e CWE-306 (Falta de Autenticação)  
D) CWE-434 (Upload Irrestrito) e CWE-22 (Path Traversal)

**8. Qual é a principal diferença entre XSS Refletido e XSS Armazenado?**  
A) O XSS Refletido ataca apenas bancos MySQL; o Armazenado ataca apenas bancos PostgreSQL.  
B) No XSS Refletido, o script vem na requisição e retorna imediatamente na resposta; no XSS Armazenado, o payload fica gravado no banco de dados e executa para todos que visualizarem aquele conteúdo depois.  
C) O XSS Armazenado só funciona sem navegador; o Refletido exige acesso físico ao servidor.  
D) Não há diferença técnica: ambos só funcionam se o usuário desativar o HTTPS.

**9. Um usuário logado como `aluno_id=105` troca manualmente a URL para `/boletim?aluno_id=106` e consegue ler os dados do colega. Qual é o nome dessa vulnerabilidade e seu código na CWE/WSTG?**  
A) XSS Armazenado (CWE-79 / WSTG-INPV-02)  
B) SQL Injection (CWE-89 / WSTG-INPV-05)  
C) IDOR — *Insecure Direct Object Reference* (CWE-639 / WSTG-ATHZ-04)  
D) Listagem de Diretórios (WSTG-CONF)

**10. Segundo o *OWASP Authentication Cheat Sheet*, qual mensagem de erro deve ser exibida em uma falha de login para evitar enumeração de usuários?**  
A) `"Este e-mail não existe em nossa base de dados."`  
B) `"Usuário válido, porém a senha digitada está incorreta."`  
C) `"Falha no login; usuário ou senha inválidos."` (mensagem genérica e uniforme)  
D) `"Erro de SQL na linha 14: conta bloqueada ou inexistente."`

**11. Por que colocar `required`, `maxlength="30"` e validação em JavaScript no formulário HTML não garante a segurança do sistema?**  
A) Porque o navegador apaga os atributos HTML após 5 minutos de navegação.  
B) Porque o código front-end roda no dispositivo do usuário e pode ser facilmente contornado pelo DevTools (F12), por requisições diretas via `curl`/Postman ou por um proxy como Burp Suite/OWASP ZAP.  
C) Porque HTML5 não funciona em redes Wi-Fi.  
D) Porque apenas arquivos CSS conseguem validar dados com segurança no servidor.

**12. Ao criar um caso de teste automatizado no estilo Selenium IDE para verificar que uma tentativa de SQL Injection no login foi bloqueada com segurança, qual combinação de comandos representa a verificação correta?**  
A) Usar `assertText` na mensagem genérica de erro esperada, `assertTitle` confirmando permanência na página de login e `assertNotText` garantindo ausência de mensagens de erro SQL.  
B) Usar apenas `open` e encerrar o teste sem nenhuma asserção.  
C) Digitar `' OR '1'='1` e esperar que o título mude para `"Painel do Administrador"`.  
D) Desativar o banco de dados antes de rodar o Selenium IDE.

**13. Qual ferramenta gratuita é recomendada especificamente para realizar varredura passiva (*Passive Scan*) e mapeamento (*Spider*) de aplicações web, podendo ser integrada a testes de QA, além de funcionar como proxy interceptador?**  
A) Selenium IDE  
B) OWASP ZAP (Zed Attack Proxy)  
C) Bloco de Notas  
D) SQLite Browser

**14. O ataque global ao software **MOVEit Transfer** em 2023 (CVE-2023-34362), que afetou mais de 2.700 organizações e cerca de 94 a 96 milhões de pessoas, explorou qual tipo de vulnerabilidade?**  
A) Senha padrão `admin/admin` no roteador Wi-Fi  
B) SQL Injection  
C) Erro de CSS no rodapé da página  
D) Ausência de atributo `maxlength` no HTML

**15. Ao identificar uma vulnerabilidade real durante um projeto autorizado (ou em um programa de divulgação coordenada), qual deve ser a conduta correta do profissional?**  
A) Baixar todos os dados dos clientes para provar que a falha é grave e postar nas redes sociais imediatamente.  
B) Explorar apenas o mínimo necessário para comprovar o risco de forma segura, reportar em canal privado ao responsável com passos de reprodução e recomendação de correção, sem divulgar publicamente antes do reparo.  
C) Vender a vulnerabilidade em um fórum para cobrir custos do teste.  
D) Apagar a tabela de usuários para forçar a empresa a atualizar o sistema.

---

### Gabarito Comentado

1. **Resposta: B.**  
   *Comentário:* Tanto o **ISTQB CTFL 4.0.1** quanto a **ISO/IEC 25010:2023** classificam a segurança como atributo de qualidade não funcional ("quão bem" o sistema protege dados e resiste a ataques). As alternativas A, C e D estão incorretas porque testes de segurança incluem técnicas manuais e automatizadas, devem começar cedo (*shift-left*) e complementam (não substituem) os testes funcionais.

2. **Resposta: C.**  
   *Comentário:* A **ISO/IEC 25010:2023** manteve Confidencialidade, Integridade, Não Repúdio, Rastreabilidade (*Accountability*) e Autenticidade, e acrescentou formalmente **Resistência (*Resistance*)** como 6ª subcaracterística de Segurança. Usabilidade, Portabilidade e Manutenibilidade são características próprias de nível superior (não subcaracterísticas de Segurança).

3. **Resposta: B.**  
   *Comentário:* **Integridade** refere-se à proteção dos dados contra alteração, adulteração ou destruição não autorizada. Disponibilidade trata de o sistema permanecer acessível; Não Repúdio trata de comprovar autoria; Portabilidade é outra característica da ISO 25010.

4. **Resposta: C.**  
   *Comentário:* O **Art. 154-A do Código Penal** (com redação da **Lei 14.155/2021**) estabelece pena base de reclusão de 1 a 4 anos e multa para invasão sem autorização, independentemente de apagar arquivos (A) ou de ser estudante (B), aplicando-se a qualquer dispositivo informático alheio (D).

5. **Resposta: A.**  
   *Comentário:* A **Resolução CD/ANPD nº 15/2024** (regulamentando o Art. 48 da LGPD) define o prazo geral de **3 dias úteis** a partir da ciência de que o incidente afetou dados pessoais (contado em dobro para agentes de pequeno porte).

6. **Resposta: B.**  
   *Comentário:* **Broken Access Control** ocupa o 1º lugar (A01) tanto no OWASP Top 10:2021 quanto no OWASP Top 10:2025 (que ainda incorporou SSRF dentro de A01).

7. **Resposta: A.**  
   *Comentário:* No **2025 CWE Top 25** da MITRE, **CWE-79 (Cross-site Scripting)** ficou em #1 e **CWE-89 (SQL Injection)** ficou em #2.

8. **Resposta: B.**  
   *Comentário:* No XSS Refletido o payload é devolvido imediatamente na resposta de uma requisição; no XSS Armazenado ele é persistido no servidor/banco e afeta todos os usuários que carregarem a página posteriormente.

9. **Resposta: C.**  
   *Comentário:* Manipular um identificador direto de objeto (como `aluno_id=106`) para acessar registros de terceiros sem validação de autorização no servidor caracteriza **IDOR** (*Insecure Direct Object Reference*), mapeado em **CWE-639** e **WSTG-ATHZ-04**.

10. **Resposta: C.**  
    *Comentário:* Conforme o **OWASP Authentication Cheat Sheet**, mensagens específicas como "usuário não existe" vs. "senha errada" permitem **enumeração de usuários**. Deve-se usar uma mensagem genérica e uniforme, como `"Falha no login; usuário ou senha inválidos."`.

11. **Resposta: B.**  
    *Comentário:* O cliente (navegador) está sob controle do usuário; validações em HTML5/JS podem ser burladas pelo DevTools, por ferramentas como `curl`/Postman ou por proxies interceptadores (ZAP/Burp). Segurança exige validação e autorização no back-end.

12. **Resposta: A.**  
    *Comentário:* Um teste automatizado de segurança no Selenium IDE deve afirmar (`assert*`) que o comportamento seguro ocorreu: a página permaneceu no login (`assertTitle`), exibiu a mensagem genérica esperada (`assertText`) e não vazou erros de banco (`assertNotText`).

13. **Resposta: B.**  
    *Comentário:* O **OWASP ZAP** oferece proxy interceptador, Spider/AJAX Spider e Passive/Active Scan gratuitos, sendo amplamente usado em testes de segurança e QA.

14. **Resposta: B.**  
    *Comentário:* A vulnerabilidade **CVE-2023-34362** no MOVEit Transfer era uma falha crítica de **SQL Injection** não autenticada, conforme documentado pelo alerta conjunto CISA/FBI AA23-158A.

15. **Resposta: B.**  
    *Comentário:* A **divulgação coordenada/responsável** exige conter os testes na prova mínima de conceito, comunicar de forma privada ao responsável com detalhes técnicos para correção e não expor dados reais ou a falha antes do reparo.

---

## 13. Referências e Fontes Consultadas

Todas as fontes abaixo foram consultadas diretamente para elaboração técnica e jurídica deste guia:

1. **OWASP Top 10:2025 (8ª Edição — Versão Mais Recente):** https://top10.owasp.org/2025/  
2. **OWASP Top 10:2021 (Edição Anterior Oficial):** https://top10.owasp.org/2021/  
3. **Projeto Oficial OWASP Top Ten:** https://owasp.org/www-project-top-ten/  
4. **OWASP Web Security Testing Guide (WSTG):** https://wstg.owasp.org/  
5. **OWASP Cheat Sheet — Cross-Site Scripting Prevention:** https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html  
6. **OWASP Cheat Sheet — Authentication:** https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html  
7. **OWASP Cheat Sheet — Authorization:** https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html  
8. **OWASP Cheat Sheet — Error Handling:** https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html  
9. **OWASP Cheat Sheet — Input Validation:** https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html  
10. **OWASP Cheat Sheet — Vulnerability Disclosure:** https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html  
11. **OWASP Juice Shop (Aplicação de Laboratório):** https://owasp.org/www-project-juice-shop/  
12. **OWASP ZAP — Zed Attack Proxy (by Checkmarx):** https://www.zaproxy.org/  
13. **PortSwigger — Burp Suite Community Edition:** https://portswigger.net/burp/communitydownload  
14. **Selenium IDE (Documentação Oficial):** https://www.selenium.dev/selenium-ide/  
15. **MITRE — CWE Top 25 Most Dangerous Software Weaknesses (2025):** https://cwe.mitre.org/top25/  
16. **ISTQB — Certified Tester Foundation Level (CTFL v4.0.1):** https://istqb.org/certifications/certified-tester-foundation-level  
17. **ISO/IEC 25010:2023 — Product Quality Model (SQuaRE):** https://www.iso.org/standard/78176.html  
18. **Brasil — Lei nº 12.737/2012 (Lei Carolina Dieckmann / Art. 154-A CP):** https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12737.htm  
19. **Brasil — Lei nº 14.155/2021 (Alteração das penas de crimes cibernéticos no Código Penal):** https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14155.htm  
20. **Brasil — Lei nº 13.709/2018 (LGPD — Lei Geral de Proteção de Dados Pessoais):** https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm  
21. **ANPD — Regulamentações e Resolução CD/ANPD nº 15/2024 (Comunicação de Incidentes):** https://www.gov.br/anpd/pt-br/assuntos/regulamentacao/resolucoes-1  
22. **CERT.br — Cartilha de Segurança para a Internet:** https://cartilha.cert.br/  
23. **FTC (EUA) — Equifax Data Breach Settlement:** https://www.ftc.gov/enforcement/refunds/equifax-data-breach-settlement  
24. **NIST NVD — CVE-2017-5638 (Apache Struts / Equifax):** https://nvd.nist.gov/vuln/detail/CVE-2017-5638  
25. **CISA / FBI — Cybersecurity Advisory AA23-158A (CL0P / MOVEit Transfer CVE-2023-34362):** https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a  
