# Axio Skills

Skills para Claude usadas nas entregas de consultoria financeira da Axio Aceleradora.

## Skills

| Skill | O que faz |
|---|---|
| [`dre-dfc-base-lancamentos`](dre-dfc-base-lancamentos/SKILL.md) | Recebe todos os extratos e as vendas de um cliente e monta base de lançamentos, DRE, DFC e análises (antecipação, capital de giro, repasses, serviços, leads). |

## Como instalar

**Claude.ai / app:** compacte a pasta da skill (com o `SKILL.md` dentro) em `.zip` e envie em *Configurações → Capacidades → Skills*.

**Claude Code:** copie a pasta para `~/.claude/skills/` (uso pessoal) ou para `.claude/skills/` dentro do projeto.

```bash
git clone https://github.com/pabloaadriel/axio-skills.git
cp -r axio-skills/dre-dfc-base-lancamentos ~/.claude/skills/
```
