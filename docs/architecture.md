# Arquitetura — Frontend Amorzômetro

## Linha de base observada (21/12/2026)

Aplicação web Angular 21.1.3, TypeScript 5.9, RxJS 7.8 e Angular Material. A configuração standalone usa app.config.ts; app.routes.ts organiza acesso e lazy loading. O contrato do backend permanece no repositório [Amorzometro](https://github.com/gersinholimah/Amorzometro).

| Bloco real | Responsabilidade |
| --- | --- |
| app.config.ts e app.routes.ts | Providers, locale pt-BR, HTTP/interceptor, navegação e configuração global |
| modules/home | Entrada pública |
| modules/acesso | Login e recuperação de senha |
| modules/compra | Criação de página/rascunho e pagamento |
| modules/cliente | Perfil, pedidos e gestão de páginas |
| modules/admin | Rotas de dashboard, configuração, pagamentos, planos, usuários |
| modules/compliance | Páginas de políticas; conferir rotas e conteúdo |
| shared | Componentes comuns, guards, APIs/serviços globais, interfaces, constantes, interceptors e validators |

Os módulos acesso e compra possuem @suport/apis e interfaces locais. Preservar essa divisão e não replicar serviços globais dentro de módulos.

## Comunicação e segurança

- A interface chama a API ASP.NET Core por HTTP; serviços de acesso/compra e AuthService existentes são pontos para reutilização. Conferir métodos, versões, payloads e códigos de erro antes de ligar telas.
- Guards e dados de roles servem à navegação; autorização por recurso pertence ao servidor. Não criar autenticação paralela, Supabase Auth ou acesso direto ao PostgreSQL.
- BD-01 PostgreSQL novo e BD-03 Storage são mudanças do backend; frontend acompanha contratos autorizados para upload e consumo de mídias. BD-02 mantém JWT emitido pelo backend.
- Não enviar segredo/credencial privilegiada em environment.ts, bundle ou logs. Revisar armazenamento local/IndexedDB de forma compatível com a política de sessão; evitar guardar dados privados desnecessários e limpar contexto quando pertinente.
- Propagar status de pagamento do backend; não conceder publicação por estado local. Distinguir envio, espera, confirmação e falha, preservar dados úteis do formulário sem vazar informação pessoal.
- Usar o sistema visual existente (Material, styles.css e material-theme.scss), páginas/componentes atuais, acessibilidade e responsividade. Não substituir a UI por outro framework.
- Otimizar imagens/carregamento, lazy loading e chamadas, evitar polling excessivo e duplicação de uploads; medir ganhos.

Os arquivos e rotas são inventário observado, não confirmação de funcionalidade. Telas esqueléticas e fluxos incompletos serão classificados durante revisão. A validação de ponta a ponta exige API e ambiente de teste autorizados.
