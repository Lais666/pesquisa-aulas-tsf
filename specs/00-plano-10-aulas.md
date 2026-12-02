# Teste de Software — Plano de 10 aulas (45 h → 4h30 por aula)

**Unidade curricular:** Teste de Software — Módulo Específico II (SENAI · Desenvolvimento de Sistemas)
**Objetivo:** desenvolver capacidades técnicas e socioemocionais para aplicar testes que assegurem o atendimento dos requisitos funcionais e não funcionais da aplicação.

## Mapa de cobertura

| Aula | Tema | Conhecimentos | Capacidades técnicas | Socioemocional | Entrega/prática |
|---|---|---|---|---|---|
| 01 | Por que testar? Definição e tipos | 1.1, 1.2 (1.2.1, 1.2.2) | CT1 | Pensamento analítico | Caça-bugs em app "quebrado" + quiz |
| 02 | Níveis de teste I — unitário | 1.3.1 | CT1, CT4 | Autogestão | Primeiros testes unitários (pytest/Jest) |
| 03 | Níveis de teste II — integração, sistema, aceitação | 1.3.2–1.3.4 | CT1, CT2 | Pensamento analítico | Pirâmide de testes do projeto da turma |
| 04 | Técnicas I — regressão e paralelo | 1.4.1, 1.4.6 | CT1, CT4 | Autonomia | Suíte de regressão automatizada |
| 05 | Técnicas II — performance, estresse, recuperação | 1.4.2–1.4.4 | CT1, CT3, CT4 | Inteligência emocional | Teste de carga com k6/JMeter |
| 06 | Técnicas III — segurança | 1.4.5 | CT1, CT4 | Pensamento analítico | OWASP Top 10 em app de laboratório |
| 07 | Planejamento — análise de risco e plano de teste | 2.1, 2.2 | CT1, CT2 | Autogestão | Plano de teste (IEEE 829 / ISO 29119-3) |
| 08 | Execução I — ambiente, equipe e casos de teste | 3.1–3.3 | CT2, CT3 | Autonomia | Cenários + casos de teste + ambiente configurado |
| 09 | Execução II — ferramentas de gestão de teste e defeitos | 3.4 (3.4.1, 3.4.2) | CT4, CT5 | Inteligência emocional | Execução registrada + bugs no Jira/GitHub Issues |
| 10 | Relatório e normalização + projeto final | 3.5, 3.6 | CT5, CT6 | Todas | Relatório de teste e apresentação |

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
