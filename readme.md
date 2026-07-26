
## Comandos úteis

| Comando | O que faz |
|---------|-----------|
| `hugo new posts/nome.md` | Criar um novo post |
| `hugo server --port=1314` | Rodar servidor local na porta 1314 |
| `hugo` | Gerar os arquivos estáticos na pasta `public/` |
| `hugo server -D` | Rodar servidor mostrando rascunhos (draft: true) |

## Como criar um novo post

1. `hugo new posts/titulo-do-post.md`
2. Editar o arquivo em `content/posts/titulo-do-post.md`
3. Mudar `draft: true` para `draft: false` quando estiver pronto
4. `hugo server --port=1314` para visualizar

## Templates criados

### baseof.html
Template base com estrutura HTML e estilo CSS. Todos os outros templates herdam dele.

### home.html
Página inicial. Mostra a mensagem de boas-vindas e a lista dos 5 posts mais recentes.

### list.html
Página de listagem de todos os posts.

### single.html
Página de um post individual. Mostra título, data e conteúdo.

## Estilo

O estilo é minimalista, inspirado no site do Guilherme Garcia:
- Fonte Verdana
- Largura máxima de 720px
- Suporte a modo escuro automático
- Cores suaves

## Deploy

Para publicar o site:
1. `hugo` - gera a pasta `public/`
2. Enviar o conteúdo da pasta `public/` para o servidor
3. Ou configurar GitHub Pages para fazer deploy automático

## Links úteis

- [Documentação do Hugo](https://gohugo.io/documentation/)
- [Tema Hermit-V2](https://github.com/1bl4z3r/hermit-V2)