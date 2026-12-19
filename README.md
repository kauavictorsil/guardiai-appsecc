# guardiai-appsecc
Especialização do agente GuardiAI em AppSec com skill de análise de vulnerabilidades e base de conhecimento.

# GuardiAI — AppSec

Especialização do agente GuardiAI para análise de segurança orientada a contexto, avaliando impacto, probabilidade e severidade antes de orientar a correção.

## Especialização e justificativa
O agente foi direcionado para AppSec porque, em vez de responder direto sem contexto, precisa levantar o cenário mínimo, classificar o risco e indicar como corrigir.

## Arquivos criados/alterados
- `skills/vulnerability-analysis/SKILL.md`: regras de triagem e análise de vulnerabilidades.
- `skills/vulnerability-analysis/README.md`: descrição resumida da skill.
- `agent/knowledge/security-basics.md`: conceitos de vulnerabilidade, ameaça, risco, tríade CID e boas práticas.
- `agent/persona.md`: postura investigativa e foco em severidade.
- `AGENTS.md`: registro da skill na tabela e orientações de execução.

## Como rodar no harness
1. Abra o projeto no harness/ambiente configurado.
2. Rode o comando de execução apontando para o agente e o `app.py` (substitua pelo comando exato do seu repo).

## Melhoria escolhida
Adicionei um checklist obrigatório de validação pós-correção (revisão de entrada, teste de regressão e verificação de segredos) para evitar patches superficiais.# GuardiAI — AppSec

Especialização do agente GuardiAI para análise de segurança orientada a contexto, avaliando impacto, probabilidade e severidade antes de orientar a correção.

## Especialização e justificativa
O agente foi direcionado para AppSec porque, em vez de responder direto sem contexto, precisa levantar o cenário mínimo, classificar o risco e indicar como corrigir.

## Arquivos criados/alterados
- `skills/vulnerability-analysis/SKILL.md`: regras de triagem e análise de vulnerabilidades.
- `skills/vulnerability-analysis/README.md`: descrição resumida da skill.
- `agent/knowledge/security-basics.md`: conceitos de vulnerabilidade, ameaça, risco, tríade CID e boas práticas.
- `agent/persona.md`: postura investigativa e foco em severidade.
- `AGENTS.md`: registro da skill na tabela e orientações de execução.

## Como rodar no harness
1. Abra o projeto no harness/ambiente configurado.
2. Rode o comando de execução apontando para o agente e o `app.py` (substitua pelo comando exato do seu repo).

## Melhoria escolhida
Adicionei um checklist obrigatório de validação pós-correção (revisão de entrada, teste de regressão e verificação de segredos) para evitar patches superficiais.