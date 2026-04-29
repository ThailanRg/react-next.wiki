Instalei o node.js seguindo a doc https://nodejs.org/pt-br

Acessei a pagina oficial da Vercel, fui na sessão getting-started https://nextjs.org/docs/app/getting-started/installation.

Rodei o comando para criar o projeto:

`yarn init -y` 

Ele cria um novo projeto Node.js automaticamente e também 2 arquivos yarn.lock e package.json.

## [yarn lock](https://github.com/ThailanRg/react-next/wiki/Yarn-Lock-(arquivo-de-bloqueio))

O arquivo yarn.lock existe para garantir que o projeto seja instalado sempre da mesma forma em qualquer computador. Isso acontece porque o package.json define apenas quais dependências o projeto usa, mas não guarda a versão exata que foi instalada.

## package json

Define apenas quais dependências o projeto usa

`yarn add next@latest react@latest react-dom@latest | yarn add next react react-dom`

Rodando o comando com latest será baixado a ultima verão das lib: next, react e react-dom. Sem o latest será considerado o mais estavel. E agora o nosso arquivo “package.json” tem as dependências declaradas aqui, tanto o React quanto o React-dom quanto o Next.

* React é o core do React, a lib principal do código do React. 
* O React-dom faz a cola desse core do React, da parte do Virtual DOM com o navegador, e você poderia ter o React e o React Native para rodar no celular, por exemplo, ao invés de React-dom.
* Next vai atuar fazendo a parte de build para nós, toda a parte de build, de gerenciamento de rotas e muitas coisas aqui, ele vai fazer para nós com o framework.

`npx gitignore node`

Gera o arquivo gitignore já configurado para não considerar changes em alguns arquivos

> quando comando se inicia com NPX isso sinigica que o pacote será executado virtualmente, ele não será instalado no local, isso evita o downaload de arquivos para o projeto.

# Scripts

Agora iremos adicionar alguns scripts em nosso package json, para ser executado via terminal

<img width="498" height="289" alt="image" src="https://github.com/user-attachments/assets/0bd6a96b-8107-4a92-8ff7-6daea50e62ab" />

dev = rodar o projeto
build = preparar para produção
start = rodar versão final
lint = procurar erros
lint:fix = corrigir erros automaticamente

# Via CLI

Para facilitar a vida dos desenvolvedores, os criadores do Next.js criaram a ferramenta create-next-app que instala todas as dependências do framework e cria a estrutura de pastas recomendada com uma linha de comando.

Abra um terminal, navegue até uma pasta desejada e execute o comando:

`yarn create next-app nome-do-projetoCopiar`

## Para os usuários de NPM o comando é:

`npx create-next-app@latestCopiar`

Para criar um novo projeto Next.js. substitua "nome-do-projeto" por algo do seu desejo e aguarde a instalação.

