# DEV CODE — Projeto de Teste de Software (referência para as aulas)

Fonte: código-fonte do DEV CODE (github.com/igorcacerez/devcode), arquivos
`extensions/devcode-quiz/src/testRunner.js`, `src/testEditor.js` e `media/test/test.js`, lidos em 2026-12-02.
**Todas as aulas usam só o teste visual do DEV CODE** (decisão da professora em 2026-12-02): nada de pytest, Jest, Playwright ou Selenium em código.

## A IDE
- Baseada no VS Code, **sem IA**, **sem copiar/colar** (colar só é liberado no Cliente de API e no Teste de Sites, para URLs e tokens), sem extensões.
- Git só pelos botões **Enviar** e **Atualizar**.
- Tela Inicial → **🧪 Teste de Software** → cria a pasta com `testes.devtest` e `relatorios/`.

## Tela do projeto de teste
- Barra superior: **URL base** · **● Gravar** · **Executar caso** · **Executar suíte** · **Executar tudo** · (Abrir relatório).
- Lateral: **Suítes** (＋ suíte) → casos (**＋ Caso de teste**). Tudo reordenável arrastando (⠿); um caso pode ir para outra suíte.
- Tabela de etapas: **Comando** · **Alvo / locator** · **Valor** · **Pular** (pula a etapa).
- Gravação: abre o Edge; clique, digitação (inclusive senha), seleção e Enter viram etapas. Uma barrinha na página adiciona **Verificar texto**, **Verificar visível** e **Verificar título** clicando no elemento.

## Comandos (rótulo na tela → interno)
| Rótulo | Interno | O que faz |
|---|---|---|
| Abrir página | open | Abre a URL (relativa à URL base). Se o caso não começar com ele, a URL base é aberta sozinha. |
| Clicar | click | Clica no elemento visível |
| Digitar | type | Preenche o campo (substitui o conteúdo) |
| Selecionar opção | select | Escolhe opção de `<select>` |
| Marcar / Desmarcar | check / uncheck | Checkbox |
| Pressionar tecla | pressKey | Ex.: Enter |
| Aguardar elemento | waitForElement | Espera ficar visível |
| Verificar texto | assertText | Texto **exatamente** igual |
| Verificar se contém texto | assertTextContains | Contém o trecho |
| Verificar valor | assertValue | Valor de um campo |
| Verificar visível / não visível | assertVisible / assertNotVisible | |
| Verificar título | assertTitle | Título da página |
| Verificar URL | assertUrlContains | A URL contém o valor |
| Verificar quantidade | assertElementCount | Nº de elementos do locator |
| Pausar | pause | Espera N ms (máx. 60.000) — usar só em último caso |

## Localizadores
`id=`, `name=`, `css=`, `xpath=`, `text=` (texto exato). Sem prefixo = CSS.
Na gravação o DEV CODE escolhe o mais estável: id → `data-testid` → name → texto do botão/link → CSS curto.

## Execução
- Cada etapa espera o elemento por até **10 s** (`STEP_TIMEOUT`). Passou disso: `O locator não ficou pronto em até 10 segundos.`
- **Verificar texto / contém / valor** esperam só o elemento ficar **visível** e leem **uma vez** (não esperam o texto mudar). Em telas lentas, use **Aguardar elemento** num elemento que só aparece no fim. **Verificar quantidade** tenta de novo por até 10 s.
- No editor, cada etapa mostra `ok · N ms` (ou `falhou · N ms`); no relatório, a duração de cada caso e a total.
- **Um caso por vez, em ordem**. Cada caso abre uma **aba nova**, mas todos os casos de uma execução compartilham o **mesmo contexto do navegador** (cookies/localStorage) → um caso pode depender, sem querer, do login feito por outro.
- Falha em uma etapa **não interrompe** as próximas nem os outros casos; status por etapa: passou / falhou / pulado.
- Na falha: mensagem em português + **captura de tela**.
- Mensagens reais: `Texto diferente. Esperado: "X"; encontrado: "Y".` · `O texto esperado "X" não foi encontrado em "Y".` · `Título diferente…` · `A URL "…" não contém "…".` · `Quantidade diferente. Esperado: N; encontrado: M.`
- Navegador: Microsoft Edge (ou Chrome) já instalado, via Playwright (`playwright-core`, canal msedge/chrome, com janela).

## Relatório
`relatorios/relatorio-AAAA-MM-DD_HH-mm-ss.html`: resumo (etapas, passou, falhou, pulou, duração em ms, barra), e por suíte → caso → etapa (comando, alvo, valor, resultado, erro e captura).

## Mapeamento dos conteúdos do curso
| Conteúdo | Como fica no DEV CODE |
|---|---|
| Caso de teste (3.3) | Um **caso** com etapas e verificações |
| AAA | Abrir/Digitar = Arrange · Clicar = Act · Verificar = Assert |
| Valores-limite | Um caso por valor (5,9 · 6 · 0 · 10 · -1 · 10,1) |
| Unitário (conceito) | Testar **um componente isolado** numa página própria do site-alvo |
| Integração | Caso que passa por várias telas (login → cadastro → lista) |
| Sistema / E2E | Suíte completa no sistema inteiro |
| Aceitação / Gherkin | Dado → Abrir/Digitar · Quando → Clicar · Então → Verificar |
| Regressão | Suíte "Regressão" + **Executar tudo** a cada versão |
| Smoke | Suíte curta "Smoke", roda primeiro |
| Paralelo de sistemas | Mesma suíte, trocando a **URL base** entre o sistema antigo e o novo, comparando relatórios |
| Execução paralela | Conceito: Selenium Grid; o DEV CODE executa um caso por vez |
| Flaky | Localizador frágil, Pausar fixa, dependência entre casos (sessão compartilhada) |
| Relatório de teste (3.5) | Relatório HTML do DEV CODE |
