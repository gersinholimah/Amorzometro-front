# Instruções obrigatórias para agentes — Amorzômetro (Frontend)

## Missão e escopo

Evoluir e concluir o Amorzômetro, sistema de criação e publicação de páginas personalizadas para casais, com rascunhos, planos, pedidos, pagamentos e gestão de contas. Este repositório contém apenas o frontend; a outra aplicação permanece em [Amorzometro](https://github.com/gersinholimah/Amorzometro). Não importar regras específicas de projetos FJU.

A fonte prioritária é a decisão explícita mais recente do responsável, seguida deste arquivo e dos documentos vigentes. O código é evidência da implementação atual, não prova de homologação nem substituto de requisitos aprovados. Havendo conflito, registrar em decisões e pendências; não inventar uma regra.

| Assunto | Fonte |
| --- | --- |
| Arquitetura e integração | [architecture.md](docs/architecture.md) |
| Organização física | [project-structure.md](docs/project-structure.md) |
| Padrões de código | [conventions.md](docs/conventions.md) |
| Decisões aprovadas e pendências | [decisoes-e-pendencias.md](docs/decisoes-e-pendencias.md) |
| Progresso, evidências e próxima ação | [controle-atividades.md](docs/controle-atividades.md) |
| Ordem e critérios dos módulos | [roteiro-implementacao.md](docs/roteiro-implementacao.md) |
| Estratégia de validação | [testing.md](docs/testing.md) |

## Preservação da arquitetura (obrigatória)

- Revisar e corrigir o código sem substituir a arquitetura existente, camadas, organização de pastas, nomenclatura, disposição e responsabilidades. Não reconstruir a aplicação do zero, mover módulos ou introduzir novo padrão arquitetural por conveniência.
- Inspecionar os arquivos envolvidos, implementações análogas e contratos antes de escrever. Reutilizar componentes, serviços, interfaces, validações, helpers e infraestrutura existentes; evitar duplicação.
- Preservar contratos públicos, nomes, dependências entre camadas e semântica das regras de negócio. Mudanças incompatíveis, novas camadas, reorganização de pastas, troca de framework, renomeações e mudanças estruturais dependem de aprovação explícita. Explicar motivo, impacto e alternativa menor.
- Revisar defeitos, segurança, legibilidade, desempenho e escalabilidade dentro do padrão atual. Não deixar vulnerabilidade conhecida sem registro nem usar preservação como justificativa para reproduzi-la.

## Decisões vigentes de infraestrutura

- BD-01: criar banco novo PostgreSQL no Supabase; não transportar registros antigos. Preservar o significado do modelo funcional; rever migrations e diferenças do provedor.
- BD-02: manter autenticação própria do backend ASP.NET Core/JWT, sem Supabase Auth.
- BD-03: utilizar Supabase Storage para arquivos da aplicação; não armazenar binários no banco nem assumir que todos os objetos são públicos.
- Esses itens definem o alvo, não comprovam migração ou configuração executada. Não provisionar serviços pagos, alterar plano/cobrança, executar produção, apagar dados ou publicar credenciais sem autorização.
- Projetar para crescimento: medir armazenamento, tráfego, operações/compute e custos; reduzir transferências e uploads redundantes, definir limites e retenção com o responsável. Nunca prometer custo fixo sem estimar uso.

## Regras específicas deste repositório

- Preservar Angular standalone, Angular Material, módulos funcionais em src/app/modules e elementos compartilhados em src/app/shared. Manter o padrão @suport nos módulos que já o usam, sem renomeação automática.
- Usar rotas, guards, constantes, serviços HTTP e tratamento de erros existentes; conferir request/response contra a API real antes de consumir.
- UI não decide autorização, valores definitivos, pagamento confirmado ou elegibilidade de publicação. Guards auxiliam navegação, mas a API valida toda operação privilegiada.
- Não conectar o navegador diretamente ao banco nem expor chaves de serviço Supabase, JWT secrets ou tokens de pagamento. Storage é acessado somente pelo fluxo autorizado da API.
- Revisar e reaproveitar páginas, componentes Material, CSS, formulários e recursos já existentes; não impor design system concorrente nem substituir a UI sem tarefa aprovada.

## Execução, Git e continuidade

1. Ler o controle de atividades no início, conferir branch e estado Git, alterações locais e requisitos relevantes. Não sobrescrever trabalho do responsável.
2. Diagnosticar antes de corrigir; classificar por evidência: verificado, implementado sem teste, defeito reproduzido, ausente ou decisão pendente. Distinguir a presença de arquivos do funcionamento real.
3. Trabalhar por conjunto funcional completo no repositório correto, com autonomia para correções compatíveis dentro da tarefa autorizada. Não pedir confirmação a cada arquivo; perguntar somente por regra indispensável, mudança arquitetural, risco relevante, acesso ausente ou operação não autorizada.
4. Usar branch de trabalho autorizada; se não indicada para implementação, propor branch derivada de master e preservar a branch principal. Não forçar push, mesclar branches ou realizar deploy sem autorização. Não alterar o outro repositório fora do escopo solicitado.
5. Preparar testes durante o módulo e executar validação consolidada no encerramento; antecipar testes apenas para risco de segurança, dados, contratos críticos ou desbloqueio técnico. Não repetir auditorias e builds sem motivo.
6. Registrar no controle: grupo, arquivos realmente alterados, status, comandos/resultados, commit/PR se houver, limitações e próxima ação. Não declarar testes não executados como aprovados. Homologação do responsável é distinta de validação automática.
7. Não expor CPF, e-mails, senhas, fotos privadas, tokens, chaves, payloads sensíveis ou dados reais em logs, exemplos ou evidências. Usar dados sintéticos e configuração segura; evidência de segredo versionado deve ser comunicada sem seu valor.

## Comunicação

Responder em português, de forma direta. Agrupar decisões e apresentar alternativas numeradas com impactos, sem rediscutir decisões vigentes. Em entregas, informar o que foi feito, o que foi validado, riscos e pendências reais.
