# claude-skills

Skills personalizadas do Claude Code para o ciclo de desenvolvimento de software: **feature**, **review**, **bug** e **segurança**. Funcionam em qualquer projeto e qualquer stack.

## Skills

| Skill | Comando | Quando usar |
| --- | --- | --- |
| Feature | `/dev:feature <descrição>` | Criar uma funcionalidade nova, do pedido ao PR: entender, explorar, planejar, implementar, testar e entregar. |
| Review | `/dev:review [PR, branch ou caminho]` | Revisar um diff ou PR com achados priorizados (🔴 bloqueante → 🟡 sugestão) e correções sugeridas. |
| Bug | `/dev:bug <erro ou descrição>` | Investigar e corrigir um bug pela causa raiz: reproduzir, isolar, teste que falha, correção. |
| Segurança | `/dev:seguranca [vazio, 'projeto' ou caminho]` | Auditoria defensiva: segredos, injeção, auth, autorização, LGPD, dependências e infra. |

Você não precisa digitar o comando: o Claude também ativa a skill sozinho quando o pedido combina com a descrição dela (ex.: "tem um erro 500 no checkout" ativa `bug`).

## Instalação

### Como plugin (recomendado)

Dentro do Claude Code:

```
/plugin marketplace add DaksonC/claude-skills
/plugin install dev@daksonc-skills
```

Ou no terminal:

```bash
claude plugin marketplace add DaksonC/claude-skills
claude plugin install dev@daksonc-skills
```

Para receber atualizações: `claude plugin marketplace update daksonc-skills`.

### Copiando as skills

Para usar sem o plugin (os comandos ficam sem o prefixo `dev:`):

```bash
git clone https://github.com/DaksonC/claude-skills
cp -r claude-skills/plugins/dev/skills/* ~/.claude/skills/        # para todos os projetos
# ou
cp -r claude-skills/plugins/dev/skills/* .claude/skills/           # só para um projeto
```

### No claude.ai

Compacte a pasta de uma skill (ex.: `plugins/dev/skills/bug`) em `.zip` e envie na área de Skills das configurações do claude.ai.

## Estrutura

```
.claude-plugin/marketplace.json     # catálogo do marketplace
plugins/dev/
  .claude-plugin/plugin.json        # manifesto do plugin
  skills/
    feature/SKILL.md
    review/SKILL.md
    bug/SKILL.md
    seguranca/SKILL.md
    seguranca/checklist.md          # checklist completo (OWASP)
```

## Como evoluir

- Edite o `SKILL.md` da skill e suba a `version` em `plugins/dev/.claude-plugin/plugin.json`.
- Valide antes de publicar: `claude plugin validate .`
- Para uma skill nova, crie `plugins/dev/skills/<nome>/SKILL.md` com `name` e `description` no cabeçalho. A `description` é o que faz o Claude decidir quando usar a skill, então diga **o que** ela faz e **quando** usar.
