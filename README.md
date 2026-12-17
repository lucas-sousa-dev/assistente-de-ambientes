# Meu Arquiteto IA — Assistente de Ambientes

Protótipo web de arquitetura e decoração criado por Lucas Sousa para explorar personalização de espaços, edição localizada de imagens e planejamento por medidas.

**Acesso ao protótipo:** [Meu Arquiteto IA](https://lucas-sousa-dev.github.io/assistente-de-ambientes/)  
**Planejamento:** [REQUISITOS.md](REQUISITOS.md)

## O que existe no frontend

- Interface responsiva por abas: Início, Criar projeto, Personalizar, Medir espaço e Meus projetos.
- Cadastro de briefing com foto/câmera, planta ou vídeo, instruções, estilo e alcance da alteração.
- Prévia ilustrativa local com Canvas; pintura de regiões por toque ou seleção de pontos, ajuste de tolerância, confirmação, desfazer e download.
- Paleta de cores com controle de matiz e entrada HEX; elementos ilustrativos na prévia.
- Personalização de cores em simulação de ambiente e chat por palavras-chave (não é um modelo de linguagem).
- Calculadora de encaixe de móveis por medidas informadas manualmente, com folga e comparação de dimensões.
- Projetos persistidos neste navegador: metadados no localStorage e arquivos no IndexedDB.
- Interface experimental de solicitação de edição de foto por IA, com estados de erro e comparação antes/depois quando há resposta válida.

O processamento manual no navegador não equivale a edição generativa, interpretação de plantas ou reconstrução 3D. A precisão da seleção depende da imagem e precisa ser validada em fotos reais.

## Backend e arquitetura

| Arquivo | Papel |
| --- | --- |
| `index.html` | Frontend, pintura, cálculo e projetos |
| `cloudflare/worker.js` | Worker principal com API HTTP de edição experimental |
| `cloudflare/worker-pintura-precisa.js` | Protótipo alternativo de pintura manual em Canvas |
| `cloudflare/worker-original.js` | Arquivo legado preservado |
| `wrangler.jsonc` | Configuração do Worker e binding Workers AI |
| `.github/workflows/deploy-worker.yml` | Diagnóstico e publicação via GitHub Actions |
| [REQUISITOS.md](REQUISITOS.md) | Visão funcional, critérios de aceitação e evolução |

Frontend em HTML/CSS/JavaScript no GitHub Pages, armazenamento local, Cloudflare Workers, Workers AI e Wrangler. O histórico confirma uma implantação do backend e do Pages em novembro de 2026; isso não comprova o funcionamento da edição generativa.

### Estado da API

| Rota | Finalidade |
| --- | --- |
| GET /health | Verificação do serviço e do binding AI |
| GET /api/capabilities | Capacidades declaradas pela configuração |
| POST /api/edit | Solicitação multipart/form-data de edição de foto |

O código do Worker usa o modelo `@cf/black-forest-labs/flux-2-klein-9b`, sujeito à disponibilidade do serviço. `EDIT_ENABLED` permanece `false` no repositório; edição por IA **não está liberada para uso público**. Quando habilitada para teste, a API exige autorização Bearer com segredo privado `EDIT_TEST_TOKEN`. O frontend público não envia esse segredo, portanto não há um fluxo autenticado de edição generativa pronto para usuários finais.

O Worker valida tipos e tamanho de imagem (JPG, PNG, WebP; até 4 MB) e instrução de até 1000 caracteres. Edição precisa, limites de uso, autenticação e custos exigem validação antes de liberar o recurso. Nunca inclua segredos no frontend ou repositório.

## Executar e publicar

Para testar apenas a interface, sirva a raiz com `python -m http.server 8000` e abra `http://localhost:8000`.

O workflow Cloudflare executa quando arquivos do Worker, configuração ou workflow mudam em `main`, ou manualmente. Requer as credenciais configuradas como secrets do GitHub, sem publicar seus valores. O fluxo verifica acesso à API Cloudflare antes do deploy com Wrangler.

## Próximos passos

- Testar a pintura localizada e a interface com fotos e celulares diferentes.
- Validar integração protegida de edição real, máscara aplicada ao backend e controle de custos/abuso.
- Projetar autenticação, sincronização segura, política de privacidade e armazenamento de projetos.
- Implementar análise de planta, geometria, visualização 3D e medição assistida com referência.
- Avaliar PWA, acesso gratuito/pago e modelos de comercialização somente após validação.

A medição atual é uma comparação de números informados e não substitui medições físicas ou projeto profissional. A revisão documental não incluiu testes de API externa, edição generativa ou dispositivos móveis.

## Manutenção da documentação

Atualize o `README.md` e o [CHANGELOG.md](CHANGELOG.md) no mesmo commit ou pull request de cada mudança relevante. Diferencie o que está implementado, o que foi testado e o que permanece planejado. Não anuncie funcionalidades pendentes, não exponha credenciais e não crie uma versão de aplicativo apenas por revisar documentação.
