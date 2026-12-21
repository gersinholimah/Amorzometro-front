# Estratégia de testes e validação — Frontend

## Princípios

Usar ferramentas e padrões existentes, dados sintéticos e ambiente isolado. Testes são preparados durante o desenvolvimento; executar bateria consolidada ao término de cada módulo, salvo risco ou bloqueio que justifique teste pontual. Não testar somente caminho feliz. Registrar comando, ambiente, data, resultado, limitações e evidência no [controle de atividades](controle-atividades.md).

## Baseline e comandos previstos

package.json contém scripts start, build, watch e test, com Angular CLI e Vitest. O projeto usa arquivos .spec.ts junto a páginas/componentes. Conferir Node/npm compatíveis com a stack atual sem substituir versões por conveniência.

- Instalar de forma reproduzível: `npm ci`.
- Compilar: `npm run build`.
- Teste consolidado: `npm test -- --watch=false` se a configuração ativa aceitar o argumento; conferir angular.json e vitest.config.ts antes de executar.
- Navegação local: `npm start`; teste integrado apontando para API de desenvolvimento/homologação autorizada.

| Área | Casos mínimos |
| --- | --- |
| Rotas e guards | Link direto, redirecionamento, papel incorreto, sessão expirada, acesso anônimo |
| Serviços/contratos | HTTP, headers, tipos, error interceptor, falha de rede, validação e resposta inesperada |
| Compra | Criação/edição de rascunho, validação de mídia, falha durante upload, retomada, pedido e Pix |
| Pagamento | Pendente, rejeitado, confirmado pelo servidor, timeout, cliques repetidos; não publicar localmente |
| Cliente/admin | Acesso autorizado, negação, recursos de outros usuários, edição e feedback |
| Interface | Carregamento, vazio, erro, responsividade, teclado, acessibilidade, contraste e desempenho |
| Privacidade | Não incluir segredos no bundle/evidência, isolamento de sessão e dados locais |

## Critério de conclusão

- Build/testes pertinentes efetivamente executados e registrados; falhas conhecidas explicitadas.
- Caminhos críticos e negativos com evidência; ausência de integração externa ou acesso marcada como pendência, nunca como teste aprovado.
- Revisar diff, contratos, configuração, risco de regressão e dados sintéticos.
- Separar validação local/simulada, integração em ambiente real e homologação de usuário. Não usar produção, credenciais reais ou recursos pagos para suprir ambiente de teste sem autorização.

**Situação inicial:** documentação apenas; nenhum teste, build, deploy ou migration foi executado para esta entrega.
