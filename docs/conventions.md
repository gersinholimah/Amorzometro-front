# Convenções de desenvolvimento — Frontend

## Obrigatórias

- Manter idioma, estilo, nomes e localização dos arquivos equivalentes do projeto. Mudança em comportamento exige justificativa; renomear ou reformatar em massa não é revisão funcional.
- Fazer alterações pequenas e coesas dentro de cada módulo; corrigir causas, não criar atalhos. Não duplicar fluxo nem abstração sem caso de uso concreto.
- Validar entradas, tratar erros de forma compatível, preservar dados e autorização. Não ocultar falhas de gravação; não registrar segredos ou dados identificáveis.
- Dependências novas ou upgrades maiores devem ter necessidade, compatibilidade, efeito no custo/segurança e aprovação quando alterarem arquitetura. Não atualizar toda a stack por conveniência.

## Angular e TypeScript

- Preservar Angular standalone, páginas em kebab-case e classes/símbolos no padrão dos vizinhos. Tipar interfaces de requisição/resposta segundo versões reais da API; evitar any para ocultar incompatibilidades.
- Usar módulos por domínio, @suport local, shared apenas para reutilização real. Reaproveitar AuthService, GlobalService, serviços HTTP locais, ErrorInterceptor, constants e validators.
- Separar HTML, CSS e lógica, no padrão da página existente; respeitar inputs e outputs dos componentes. Usar Angular Material existente e formulários coerentes com a implementação local.
- Centralizar endpoints via configuração existente, não hardcode de ambiente. Não inserir chaves privilegiadas no bundle; não codificar autorização no navegador como substituto do backend.
- Manter estados carregando, vazio, erro e sucesso; evitar cliques repetidos e assinaturas/requisições não encerradas. Não limpar formulário por falha transitória ou indicar pagamento/publicação antes de confirmação do backend.
- Respeitar .editorconfig e package-lock.json; usar npm ci para reproduzir dependências, sem alterar a versão Angular aprovada sem justificativa.

## Git e revisão

- Commits explicam o objetivo (ex.: docs: instruções operacionais; fix: corrige fluxo de pedido), sem arquivos de IDE/build, segredos ou dados reais.
- Conferir diff e escopo; preservar trabalho preexistente. Atualizar os documentos afetados e o checkpoint de atividades. Não confundir commit com deploy ou aceite.
- Para revisão, identificar arquivo, comportamento, como reproduzir, risco e correção mínima. Classificar decisão pendente separadamente de defeito confirmado.
