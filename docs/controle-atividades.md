# Controle de atividades — Frontend

**Checkpoint inicial:** 21/12/2026. Base examinada: branch `master`, commit `59d44959017c806d89debbf879de2a24362edfc1`. Referência tecnológica: Angular 21.1.3, Angular Material 21.1.3, TypeScript 5.9, RxJS 7.8.

Este documento é a fonte de acompanhamento do repositório. Conferir Git e evidências a cada retomada. Um item só fica concluído quando o critério estiver atendido; documentação e inventário não equivalem a código pronto.

| Estado | Significado |
| --- | --- |
| Pendente | Não iniciado nesta retomada |
| Em execução | Diagnóstico ou implementação em andamento |
| Implementado sem teste | Código existente/alterado sem evidência de validação |
| Validado tecnicamente | Testes e critérios técnicos documentados |
| Homologado | Aceite operacional real do responsável |
| Bloqueado | Dependência, acesso ou decisão registrada |

## Grupos de trabalho

- [x] GOV-00 — instruções AGENTS.md e documentação-base preparadas; escopo apenas documental.
- [ ] FE-01 (em execução — diagnóstico parcial) — inventário de telas, código, dependências, rotas, build e contratos API.
- [ ] FE-02 — acesso, sessão, guards, tratamento de erros.
- [ ] FE-03 — criação de página, rascunho, uploads e prévia.
- [ ] FE-04 — pedido, plano e pagamento integrado.
- [ ] FE-05 — área do cliente, edição, publicação e visualização.
- [ ] FE-06 — administração, compliance e permissões.
- [ ] FE-07 — testes integrados, UX, acessibilidade, desempenho e homologação.

## Registro de evidências

| Data | Grupo | Evidência | Resultado | Pendência |
| --- | --- | --- | --- | --- |
| 21/12/2026 | GOV-00 | Inventário GitHub da branch master, arquivos de estrutura/configuração e rotas examinados; decisões BD-01/02/03 registradas | Documentação inicial, sem alteração de código | Não foram executados build, testes, migrations ou deploy |
| 21/12/2026 | GOV-00 | `docs/decisoes-e-pendencias.md`, commit `faeab1d6402cf2d3e36671685af2b42ca9429229`: decisões INF-01 a INF-04 e PAG-01 aprovadas | Registro documental; API e frontend em VPS InterServer/IIS, Supabase Free, organização exclusiva, Mercado Pago | Verificação técnica do VPS, provisionamento, build, testes e deploy pendentes; sem contratação ou publicação |
| 21/12/2026 | GOV-00 | `docs/decisoes-e-pendencias.md`, commit `29a314b3ff4b87b1a14da9e7cbf38183acec9906`: TEC-01 autorizada | Registro documental; preservar contrato API–Angular durante atualização do backend | Validação integrada pendente; nenhum código frontend alterado |
| 21/12/2026 | GOV-00 | `docs/decisoes-e-pendencias.md`, commit `608fe1631a5e1cae483d01aa4361c5a020b40f3e`: ARQ-03 opção 1 aprovada | Registro documental; internacionalização incremental sem duplicar aplicações, Mercado Pago inicial e Stripe futura | Desenvolvimento, testes, definição de mercados e validação comercial pendentes |

| 21/12/2026 | FE-01 | Inspeção estática de app.routes.ts, app.config.ts, rotas de quatro módulos, package.json e 12 componentes | Confirmados 11 placeholders (classes vazias e templates works!); CriarPagina tem implementação extensa, porém não validada | Revisar contratos e fluxo de compra; não executados build, testes ou deploy |

## Diagnóstico estático parcial — FE-01 (21/12/2026)

- Confirmados por classe TypeScript vazia e template HTML com texto de scaffold: compra/pagamento; cliente/alterar-senha, detalhe-pagina, editar-pagina, meus-pedidos, perfil; admin/configuracao-site, dashboard, pagamentos, planos, usuarios (11 componentes).
- `modules/compra/pages/criar-pagina/criar-pagina.ts`: implementação extensa (1096 linhas na revisão), inscrição em streams, formulários e armazenamento local; existência de código não comprova fluxo ponta a ponta.
- `app.config.ts`: locale fixo pt-BR; mapear localização incremental conforme ARQ-03, sem adicionar idiomas/mercados não aprovados.
- `app.routes.ts`: existem guards de autenticação e role para módulos restritos; autorização de recursos permanece no backend. Revisar contratos e navegação, inclusive página pública e pagamento.
- Evidências são estáticas: nenhum build, teste ou navegação executado. Não classificar a aplicação como homologada.

## Próxima ação

FE-01: mapear rotas/páginas, serviços, endpoints, fluxo de compra e placeholders; comparar com contratos existentes da API antes de alterar o código. Auditoria autorizada: continuar contratos de compra/pagamento, depois áreas de cliente/admin conforme roteiro.

Ao concluir sessão, registrar arquivos, estado, testes/comandos e resultados reais, SHA/PR se disponível, limitações, pendências e próximo item. Não marcar homologação com teste simulado ou sem aceite.
