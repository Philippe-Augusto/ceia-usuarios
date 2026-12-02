# ceia-usuarios

Solicitação de acesso aos clusters HPC do CEIA/Akcit.

## Como pedir acesso

1. Peça ao coordenador do projeto que envie um email para **infra@ceia.ufg.br** autorizando o seu acesso.
   Sem esse email a solicitação não é atendida.
2. Abra uma [nova issue](../../issues/new/choose) e escolha o formulário:
   - **Solicitação de Acesso a Cluster HPC**: primeiro acesso. Anexe o Termo de Responsabilidade assinado (PDF).
   - **Solicitação de Acesso Adicional**: você já tem usuário e precisa de outro cluster.
3. Se faltar algum dado, um comentário automático indica o que corrigir. Edite a issue (`...` → **Edit**).
4. Depois da aprovação, você recebe por email o usuário, a senha temporária, o arquivo da VPN e o link do manual.
   No primeiro login a senha temporária precisa ser trocada.

Não coloque senhas nem dados sensíveis além do que o formulário pede: **as issues são públicas**.

## Para administradores

| Workflow | Quando roda | O que faz |
|---|---|---|
| `validar-issue.yml` | issue aberta/editada | confere os campos e o anexo; fecha issues sem formulário |
| `atualizar-titulo-issue.yml` | issue aberta/editada | padroniza o título e comenta os dados para cadastro (usuário, email, grupo) e o checklist ("Email enviado") |

Labels: `novo-acesso` / `acesso-cluster-adicional` (tipo), `pendente`, `dados-pendentes`.

Grupo por plataforma: DGX H100 → `group_u_dgx-h100-<numero>`, DGX B200 → `group_u_dgx-b200-<numero>`,
Spark Slurm → `group_u_hpc-spark-45`, Spark Notebook → `group_u_jupyter-sparks`. DGX-1 → usuário local
na máquina, no grupo `docker` (sem grupo no FreeIPA). Se a issue for editada, os dados do comentário
são atualizados.

Ao marcar "Email enviado" no checklist, o workflow registra a data e quem marcou.

O usuário é criado por um administrador, fora do GitHub. Nenhuma senha fica neste repositório, e os logs
das Actions são públicos. O passo a passo está no repositório interno de infraestrutura.
