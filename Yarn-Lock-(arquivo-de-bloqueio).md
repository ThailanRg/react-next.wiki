[doc oficial](https://classic.yarnpkg.com/blog/2016/11/24/lockfiles-for-all/?utm_source=chatgpt.com)

O Yarn é um novo gerenciador de pacotes que criamos para ser consistente e confiável. Ao instalar centenas ou até milhares de pacotes de terceiros da internet, você quer ter certeza de que está executando o mesmo código em todos os sistemas.

O fio mantém a consistência entre as máquinas de duas maneiras principais:

O Yarn utiliza um algoritmo determinístico que constrói toda a árvore de dependências antes de colocar os arquivos onde eles precisam estar.
Informações importantes do processo de instalação são armazenadas no yarn.lockarquivo de bloqueio para que possam ser compartilhadas entre todos os sistemas que instalam as dependências.
Este arquivo de bloqueio contém informações sobre as versões exatas de cada dependência instalada, bem como os checksums do código para garantir que ele seja idêntico.