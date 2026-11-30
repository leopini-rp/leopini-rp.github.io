# Site de projetos

Site estático (HTML e CSS, sem compilação) com a lista de projetos e as páginas do Sistema de Vendas.

## Finalidade
Apresentar o aplicativo e publicar sua Política de Privacidade, endereços pedidos na configuração OAuth do Google. O Sistema de Vendas é um programa para Windows: ele roda no computador, não neste site nem em nuvem própria. É um projeto de estudo, e as imagens mostram dados fictícios.

## Estrutura
- `index.html`: lista de projetos.
- `sistema-vendas/index.html`: página do aplicativo (imagens em `sistema-vendas/img/`).
- `sistema-vendas/privacidade.html`: Política de Privacidade.
- `estilo.css`, `favicon.svg`, `fonts/`: visual compartilhado.

## Publicação
GitHub Pages, a partir do ramo `main`, pasta raiz.

- Página do aplicativo: https://leopini-rp.github.io/sistema-vendas/
- Política de Privacidade: https://leopini-rp.github.io/sistema-vendas/privacidade.html

Ao mudar o conteúdo da política, atualize a data no topo da página. Ao mudar um desses endereços, atualize também a configuração no Google.

## Segurança
Nunca incluir aqui credenciais OAuth, tokens, bancos de dados ou dados de usuários.

## Fontes
Inter e Unbounded, sob a licença SIL Open Font (textos em `fonts/`).
