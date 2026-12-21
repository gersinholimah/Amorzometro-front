# Roteiro de implementação — Frontend

Roteiro inicial proposto, não autorização de execução, não prazo e não mudança da arquitetura. O estado vigente fica no [controle de atividades](controle-atividades.md).

| Grupo | Entrega e critério de aceite |
| --- | --- |
| FE-01 Diagnóstico | Inventário de páginas, serviços, rotas e contratos; baseline de build e testes registrado; separar placeholders de funcionalidade validada |
| FE-02 Acesso | Login e recuperação consumindo JWT próprio, roles/guards e estados de sessão coerentes com API, erros e casos de negação testados |
| FE-03 Criação | Formulários, rascunho, mídia e prévia integrados ao backend; upload autorizado via contrato Storage, estados de erro e repetição tratados |
| FE-04 Compra | Plano/pedido/Pix conforme API, valor e confirmação vindos do servidor, retomada e erros tratados sem pedidos duplicados |
| FE-05 Área cliente/publicação | Listagem, detalhes, edição e visualização; ownership e publicação verificadas no backend, preservar UI e organização |
| FE-06 Admin/compliance | Rotas e ações administrativas efetivas conforme permissões e regras aprovadas; políticas e navegação conferidas; sem presumir tela existente como pronta |
| FE-07 Qualidade | Build e regressão consolidados, teste integrado contra backend autorizado, responsividade, acessibilidade, tráfego e aceite humano registrado |

## Fluxo de trabalho por grupo

1. Ler decisões, código e critérios relevantes; classificar a situação real.
2. Implementar apenas no escopo autorizado, sem reorganizar a aplicação. Tratar decisões impeditivas com o responsável; avançar no restante quando seguro.
3. Preparar testes e concentrar execução no fechamento do módulo. Se falhar, corrigir e repetir os testes pertinentes.
4. Documentar evidências e pendências no controle; atualizar contratos e decisões afetados.
5. Em mudanças que envolvam ambos repos, acertar compatibilidade e ordem de integração. Não alterar o outro repositório sem escopo; não publicar ambiente real por consequência da implementação.
