# Decisões e pendências — Frontend

Última atualização: 21/12/2026. Registra decisões explicitamente confirmadas na conversa do projeto e diretrizes de engenharia. Decisão aprovada não equivale a implementação.

| ID | Decisão | Situação |
| --- | --- | --- |
| BD-01 | Opção 1 — Banco novo: Supabase PostgreSQL, sem migração de registros antigos | Aprovada; execução pendente |
| BD-02 | Opção 1 — Manter autenticação própria (ASP.NET Core/JWT), sem Supabase Auth | Aprovada; revisão técnica pendente |
| BD-03 | Opção 1 — Supabase Storage | Aprovada; execução pendente |
| INF-01 | Iniciar Supabase no plano Free; avaliar evolução para Pro quando necessária | Aprovada; contratação futura exige autorização |
| INF-02 | Organização Supabase exclusiva do Amorzômetro | Aprovada; provisionamento pendente |
| INF-03 | Hospedar API no VPS InterServer disponibilizado por um colega, Windows/IIS (em vez de Google Cloud Run) | Aprovada; implantação e validação pendentes |
| INF-04 | Opção 1 — Hospedar frontend Angular no mesmo VPS em site IIS independente da API, em vez de hospedagem externa/CDN | Aprovada; implantação e validação pendentes |
| PAG-01 | Mercado Pago como provedor de pagamentos | Aprovada; revisão e homologação pendentes |
| TEC-01 | Atualizar backend ASP.NET Core de .NET 8 para .NET 10 LTS, preservando arquitetura e contratos; revisar compatibilidade dos pacotes e provedor EF | Aprovada pelo responsável em 21/12/2026; implementação e testes pendentes |
| ARQ-01 | Preservar arquitetura, organização de pastas, disposição e nomenclatura de código em todo o projeto; revisar código existente | Aprovada |
| ARQ-02 | Mudança arquitetural exige autorização prévia; reaproveitar código e padrões antes de criar alternativas | Diretriz registrada |
| GOV-01 | Instruções de IA versionadas nos dois repositórios, adaptadas ao Amorzômetro | Solicitada pelo responsável |
| CUSTO-01 | Considerar escalabilidade e custo de armazenamento e tráfego; escolha de Storage não autoriza contratação de plano pago | Diretriz registrada |

## Configuração de hospedagem informada em 21/12/2026

VPS InterServer: Windows, IIS, 8 GB RAM, 80 GB de armazenamento, processador Intel Xeon E3-1240 v5 (4 núcleos físicos/8 threads no host, vCPUs do VPS a verificar); HTTPS e isolamento de aplicação informados pelo responsável, ainda não verificados tecnicamente. Manter frontend e API em sites IIS independentes, com repositórios separados. Usar PostgreSQL e Storage no Supabase, sem transferência de dados antigos. Validar versão do Windows e runtime/Hosting Bundle, capacidade e recursos compartilhados, permissões, DNS/TLS, firewall, isolamento, backups, disponibilidade, pipelines, tarefas de background e webhooks antes de publicar. Não expor portas desnecessárias. Atualização de .NET 8 para .NET 10 LTS autorizada (TEC-01); validar compatibilidade do Windows e Hosting Bundle antes da implantação. Nenhuma contratação, configuração remota ou publicação foi autorizada por estas decisões.

## Questões ainda não definidas / a verificar

| ID | Tema | Próxima ação |
| --- | --- | --- |
| P-FR-01 | Inventário de páginas, navegação, placeholders e fluxo real | Classificar funcionalidades por evidência |
| P-FR-02 | Contratos HTTP, códigos de erro, ambientes e sessão | Comparar com API atual e alvo PostgreSQL/Storage |
| P-FR-03 | Fluxo de página publicada, acesso a mídias, validade e privacidade | Confirmar contrato e regras com backend e responsável |
| P-FR-04 | Pagamento, retorno, edição e área do cliente/admin | Confirmar regras e permissões reais; não inferir funcionalidades de nomes de páginas |
| P-OPS-01 | Validar VPS InterServer/IIS, ambiente de homologação e lançamento | Verificar requisitos técnicos conforme INF-03/04; não publicar ou alterar ambiente sem aprovação |

Ao surgir nova decisão, atribuir ID, registrar data, alternativas, escolha explícita, impacto e documentos/contratos afetados. Não preencher decisões do responsável por inferência. Atualizar o equivalente no outro repositório se a decisão for compartilhada e houver autorização para ambos.
