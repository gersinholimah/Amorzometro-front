# Decisões e pendências — Frontend

Atualização inicial: 21/12/2026. Registra decisões explicitamente confirmadas na conversa do projeto e diretrizes de engenharia. Decisão aprovada não equivale a implementação.

| ID | Decisão | Situação |
| --- | --- | --- |
| BD-01 | Opção 1 — Banco novo: Supabase PostgreSQL, sem migração de registros antigos | Aprovada; execução pendente |
| BD-02 | Opção 1 — Manter autenticação própria (ASP.NET Core/JWT), sem Supabase Auth | Aprovada; revisão técnica pendente |
| BD-03 | Opção 1 — Supabase Storage | Aprovada; execução pendente |
| ARQ-01 | Preservar arquitetura, organização de pastas, disposição e nomenclatura de código em todo o projeto; revisar código existente | Aprovada |
| ARQ-02 | Mudança arquitetural exige autorização prévia; reaproveitar código e padrões antes de criar alternativas | Diretriz registrada |
| GOV-01 | Instruções de IA versionadas nos dois repositórios, adaptadas ao Amorzômetro | Solicitada pelo responsável |
| CUSTO-01 | Considerar escalabilidade e custo de armazenamento e tráfego; escolha de Storage não autoriza contratação de plano pago | Diretriz registrada |

## Questões ainda não definidas / a verificar

| ID | Tema | Próxima ação |
| --- | --- | --- |
| P-FR-01 | Inventário de páginas, navegação, placeholders e fluxo real | Classificar funcionalidades por evidência |
| P-FR-02 | Contratos HTTP, códigos de erro, ambientes e sessão | Comparar com API atual e alvo PostgreSQL/Storage |
| P-FR-03 | Fluxo de página publicada, acesso a mídias, validade e privacidade | Confirmar contrato e regras com backend e responsável |
| P-FR-04 | Pagamento, retorno, edição e área do cliente/admin | Confirmar regras e permissões reais; não inferir funcionalidades de nomes de páginas |
| P-OPS-01 | Hospedagem web, ambiente de homologação e lançamento | Confirmar antes de contratar ou publicar |

Ao surgir nova decisão, atribuir ID, registrar data, alternativas, escolha explícita, impacto e documentos/contratos afetados. Não preencher decisões do responsável por inferência. Atualizar o equivalente no outro repositório se a decisão for compartilhada e houver autorização para ambos.
