# DIO Agent — Mentor de Cibersegurança

Especialização do **DIO Agent** (baseado no repositório da DIO) para atuar como mentor defensivo em Cibersegurança, priorizando contexto, escopo autorizado de laboratório, classificação de risco (Impacto, Probabilidade, Severidade e tríade CIA) e correção na causa raiz antes de sugerir comandos.

## Arquivos criados e alterados
- `AGENTS.md`: tabela de skills e diretrizes gerais do agente.
- `agent/persona.md`: comportamento de mentoria defensiva e triagem antes de agir.
- `agent/knowledge/security-basics.md`: conceitos de vulnerabilidade, ameaça, risco, tríade CIA e boas práticas.
- `skills/vulnerability-analysis/SKILL.md`: roteiro operacional da skill (`name` e `description`).
- `skills/vulnerability-analysis/README.md`: documentação humana da skill.

## Como rodar no harness (Hermes)
1. Abra o terminal na pasta raiz do projeto (`dio-agente-mentor-seguranca`).
2. Execute o Hermes a partir desse diretório para que ele carregue `AGENTS.md`, `agent/` e `skills/`.

## Melhoria escolhida e evidências
- Padronização do formato de análise de risco (**Impacto**, **Probabilidade**, **Severidade** e tríade **CIA**) e validação pós-correção em laboratório (ex.: teste com `app.py` vulnerável a SQL Injection, reescrita com consulta parametrizada e reteste).
- *(Opcional)* Adicione aqui capturas de ecrã da análise do `app.py`, das perguntas de contexto e da comparação com um chat genérico.
