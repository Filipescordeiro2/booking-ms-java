# Especificações

Uma pasta por feature, como `001-nome-da-feature/`, criada com o Spec Kit:

| Arquivo | Conteúdo |
|---|---|
| `spec.md` | O que a feature faz e por quê |
| `plan.md`, `research.md`, `data-model.md` | Plano técnico, pesquisa e dados |
| `contracts/` | Proposta de contrato de API e eventos |
| `quickstart.md` | Como validar a feature |
| `tasks.md` | Tarefas de implementação |

Quando a feature envolve mais de um repositório, a spec completa fica só no serviço dono, para não haver duas versões. Depois do merge, vale o contrato em `contracts/`, na raiz do repositório dono.
