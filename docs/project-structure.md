# Estrutura de pastas — Frontend

Inventário observado na branch master (21/12/2026). A lista descreve a organização existente, não propõe substituição.

| Caminho | Uso |
| --- | --- |
| src/app/app.config.ts | Providers globais |
| src/app/app.routes.ts | Rotas principais e lazy loading |
| src/app/modules/home/pages/ | Página inicial |
| src/app/modules/acesso/pages/ | Login, recuperação |
| src/app/modules/acesso/@suport/ | apis e interfaces específicas |
| src/app/modules/compra/pages/ | Criação de página e pagamento |
| src/app/modules/compra/@suport/ | apis, interfaces, services (YouTube) |
| src/app/modules/cliente/pages/ | Perfil, senha, pedidos, detalhe/edição de página e outras páginas existentes |
| src/app/modules/admin/pages/ | Dashboard, pagamentos, planos, usuários, configuração |
| src/app/modules/compliance/pages/ | Páginas de compliance |
| src/app/modules/*/*.routes.ts | Rotas locais onde já existentes |
| src/app/shared/components/ | Modal, confirmar-codigo, lista-video-youtube, select-codigo-pais |
| src/app/shared/service/ | Auth, Global, IndexedDB e LocalStorage |
| src/app/shared/constants/ | Rotas, erros API, storage, países e respostas |
| src/app/shared/guards/ | Guards de sessão autenticada/não autenticada e role |
| src/app/shared/interceptors/ | ErrorInterceptor |
| src/app/shared/interfaces/ | Contratos compartilhados |
| src/app/shared/validators/ | Validador URL YouTube |
| src/environments/ | Endpoints e configuração pública por ambiente |
| src/styles.css; src/material-theme.scss | Estilos e tema |
| package.json; package-lock.json; angular.json; vitest.config.ts | Dependências, build e testes |
| docs/ | Documentação acrescentada |

Manter @suport e shared/service tal como existentes, incluindo grafia. Seguir a convenção local de arquivos .ts/.html/.css/.spec.ts e as exceções existentes. Não criar outra árvore core/features, migrar para NgModules ou centralizar indiscriminadamente código local. Compartilhar apenas o que tem responsabilidade realmente comum.
