# Teste de Software — Plano de 10 aulas (45 h → 4h30 por aula)

**Unidade curricular:** Teste de Software — Módulo Específico II (SENAI · Desenvolvimento de Sistemas)
**Objetivo:** desenvolver capacidades técnicas e socioemocionais para aplicar testes que assegurem o atendimento dos requisitos funcionais e não funcionais da aplicação.

## Mapa de cobertura

| Aula | Tema | Conhecimentos | Capacidades técnicas | Socioemocional | Entrega/prática |
|---|---|---|---|---|---|
| 01 | Por que testar? Definição e tipos | 1.1, 1.2 (1.2.1, 1.2.2) | CT1 | Pensamento analítico | Explorar o site-alvo com bugs + 1º projeto de teste no DEV CODE (gravar) |
| 02 | Níveis de teste I — unitário | 1.3.1 | CT1, CT4 | Autogestão | Casos pequenos e isolados no DEV CODE (componente da média, valores-limite) |
| 03 | Níveis de teste II — integração, sistema, aceitação | 1.3.2–1.3.4 | CT1, CT2 | Pensamento analítico | Fluxo login → cadastro → lista; critérios Gherkin viram casos no DEV CODE |
| 04 | Técnicas I — regressão e paralelo | 1.4.1, 1.4.6 | CT1, CT4 | Autonomia | Suítes Smoke/Regressão; mesma suíte no sistema antigo × novo (URL base) |
| 05 | Técnicas II — performance, estresse, recuperação | 1.4.2–1.4.4 | CT1, CT3, CT4 | Inteligência emocional | Medir tempos com o DEV CODE (Aguardar elemento, duração no relatório) + conceitos de carga |
| 06 | Técnicas III — segurança | 1.4.5 | CT1, CT4 | Pensamento analítico | Casos de segurança no DEV CODE (login inválido, campos, acesso sem login) |
| 07 | Planejamento — análise de risco e plano de teste | 2.1, 2.2 | CT1, CT2 | Autogestão | Plano de teste do site-alvo (o que entra em cada suíte) |
| 08 | Execução I — ambiente, equipe e casos de teste | 3.1–3.3 | CT2, CT3 | Autonomia | Ambiente e casos de teste completos no DEV CODE |
| 09 | Execução II — ferramentas de gestão de teste e defeitos | 3.4 (3.4.1, 3.4.2) | CT4, CT5 | Inteligência emocional | DEV CODE como gestão de teste + registro de defeitos (GitHub Issues) |
| 10 | Relatório e normalização + projeto final | 3.5, 3.6 | CT5, CT6 | Todas | Relatório do DEV CODE + relatório de teste final e apresentação |

> **Ferramenta do curso:** só o **teste visual do DEV CODE** (estilo Selenium IDE). Ver `01-devcode-teste-de-software.md`.
> **Site-alvo:** repositório `tsf-site-pratica` (Escola Nota10), com versões e bugs plantados para as práticas.

CT = capacidade técnica (1 definir técnicas · 2 elaborar cenários · 3 configurar ambiente · 4 executar · 5 validar · 6 relatório).

## Estrutura padrão de cada aula (4h30)
1. **Gancho** (15 min) — slide impacto / caso real de falha.
2. **Conteúdo em blocos** (3 × 30 min) — cada bloco termina com **quiz interativo** no slide.
3. **Intervalo** (20 min).
4. **Prática guiada** (90 min).
5. **Desafio / quiz final + retrospectiva** (25 min).

## Artefatos por aula (convenção)
- `aula-NN/pesquisa/*.md` — pesquisa bruta (agy/codex) e síntese.
- `aula-NN/roteiro.md` — roteiro dos slides.
- Repositório de slides: `teste-software-aula-NN/` (index.html + img/ + deck/).
