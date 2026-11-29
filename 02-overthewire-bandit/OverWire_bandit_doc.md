# OverTheWire: Bandit

## Projeto — Documentação de Aprendizados Linux

O [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) é um projeto bastante conhecido na comunidade de Linux e segurança da informação. Ele disponibiliza desafios práticos em um ambiente Linux remoto, no qual precisamos investigar diretórios, arquivos, permissões e utilizar comandos do terminal para encontrar informações que nos permitam avançar entre os níveis.

O Bandit é voltado principalmente para iniciantes e ajuda a desenvolver conhecimentos sobre linha de comando Linux, manipulação de arquivos, navegação entre diretórios e outros fundamentos importantes para quem deseja aprender sobre administração de sistemas e segurança da informação.

Neste documento, registrarei os desafios que estou resolvendo, os comandos utilizados, as dificuldades encontradas e o que aprendi durante cada etapa.

---

## Bandit Level 0

### Objetivo do nível

O objetivo deste nível é realizar o login no jogo utilizando SSH (Secure Shell).

O servidor ao qual precisamos nos conectar é:

- **Host:** bandit.labs.overthewire.org
- **Porta:** 2220
- **Usuário:** bandit0

### Comando utilizado

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Neste primeiro desafio, aprendemos a realizar uma conexão remota utilizando o protocolo SSH, que permite acessar e administrar sistemas remotamente por meio de uma conexão segura.

No comando, especificamos o usuário `bandit0`, seguido do endereço do servidor. O argumento `-p 2220` informa a porta em que o serviço SSH está funcionando.

Após executar o comando, o terminal solicita a senha. Utilizamos a credencial fornecida pelo enunciado para realizar o login.

Esse primeiro desafio serviu para entender como funciona uma conexão SSH e como acessar um servidor Linux remoto pelo terminal.

---

## Bandit Level 0 → Level 1

### Objetivo do nível

A senha para o próximo nível está armazenada em um arquivo chamado `readme`, localizado no diretório inicial do usuário.

Precisamos encontrar o arquivo, ler seu conteúdo e utilizar a senha encontrada para acessar o usuário `bandit1`.

### Comandos que podem ser utilizados

`ls`, `cd`, `cat`, `file`, `du` e `find`.

### Resolução

Após realizar o login, precisamos identificar quais arquivos estão presentes no diretório atual.

Para isso, utilizamos:

```bash
ls -l
```

O comando `ls` permite listar os arquivos e diretórios presentes no local atual. Com o argumento `-l`, conseguimos visualizar uma listagem detalhada.

Após identificar o arquivo `readme`, utilizamos o comando `cat` para visualizar seu conteúdo:

```bash
cat readme
```

Com isso, conseguimos visualizar a senha do próximo nível.

Após encontrar a senha, podemos utilizá-la para realizar a conexão com o usuário `bandit1` por meio do SSH.

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

Esse desafio nos ajuda a compreender a utilização dos comandos `ls` e `cat` para localizar e visualizar arquivos no Linux, além de reforçar o processo de conexão entre diferentes usuários em um servidor remoto.

---

## Bandit Level 1 → Level 2

### Objetivo do nível

A senha para o próximo nível está armazenada em um arquivo chamado `-`, localizado no diretório inicial do usuário.

### Comandos que podem ser utilizados

`ls`, `cd`, `cat`, `file`, `du` e `find`.

### Material de leitura útil

- Pesquisa sobre nomes de arquivos que começam com hífen.
- Guia avançado de scripting em Bash — caracteres especiais e argumentos.

### Resolução

Neste desafio, encontramos um arquivo cujo nome é simplesmente `-`.

Ao tentar utilizar o comando `cat -`, o hífen pode ser interpretado como uma opção especial pelo comando, em vez de ser tratado como o nome de um arquivo.

Para contornar esse problema, utilizamos:

```bash
cat ./-
```

O `./` indica que estamos referenciando um arquivo localizado no diretório atual. Dessa forma, o comando recebe um caminho explícito para o arquivo, evitando que o hífen seja interpretado como uma opção.

Assim, conseguimos visualizar o conteúdo do arquivo e encontrar a senha para o próximo nível.

Esse desafio foi importante para entender como os comandos interpretam argumentos e como podemos utilizar caminhos explícitos para acessar arquivos com nomes incomuns.

---

## Bandit Level 2 → Level 3

### Objetivo do nível

A senha para o próximo nível está armazenada em um arquivo chamado `--spaces in this filename--`, localizado no diretório inicial do usuário.

### Comandos que podem ser utilizados

`ls`, `cd`, `cat`, `file`, `du` e `find`.

### Material de leitura útil

- Pesquisa sobre arquivos com espaços no nome.

### Resolução

Neste desafio, encontramos um arquivo cujo nome contém vários espaços.

Ao utilizar comandos como `cat`, os espaços normalmente são utilizados para separar argumentos. Dessa forma, se informarmos o nome do arquivo sem nenhum tratamento, o comando poderá interpretar cada parte do nome como um argumento separado.

Para resolver esse problema, utilizamos aspas para informar ao comando que todo o nome deve ser tratado como uma única referência.

```bash
cat "./--spaces in this filename--"
```

As aspas permitem que o nome seja interpretado como uma única expressão, enquanto o `./` indica que estamos acessando o arquivo no diretório atual.

Assim, conseguimos ler o conteúdo do arquivo e encontrar a senha para o próximo nível.

Nesse desafio, aprendemos como os espaços nos nomes de arquivos podem interferir na execução de comandos e como utilizar aspas para contornar esse problema.

---

## Bandit Level 3 → Level 4

### Objetivo do nível

A senha para o próximo nível está armazenada em um arquivo oculto dentro do diretório `inhere`.

### Comandos que podem ser utilizados

`ls`, `cd`, `cat`, `file`, `du` e `find`.

### Resolução

Neste desafio, precisamos localizar um arquivo oculto dentro do diretório `inhere`.

No Linux, arquivos cujo nome começa com um ponto (`.`) são considerados arquivos ocultos e não aparecem em uma listagem simples utilizando `ls`.

Para visualizar esses arquivos, utilizamos o argumento `-a`, que permite listar também os arquivos ocultos.

Primeiro, acessamos o diretório:

```bash
cd inhere
```

Em seguida, utilizamos:

```bash
ls -la
```

Com o argumento `-a`, conseguimos visualizar os arquivos ocultos presentes no diretório, enquanto `-l` apresenta informações detalhadas sobre eles.

Após identificar o arquivo oculto, utilizamos o `cat` para visualizar seu conteúdo e encontrar a senha para o próximo nível.

Nesse desafio, aprendemos que o Linux possui arquivos ocultos e que podemos visualizá-los utilizando os argumentos apropriados no comando `ls`.

---

## Bandit Level 4 → Level 5

### Objetivo do nível

A senha para o próximo nível está armazenada no único arquivo legível por humanos dentro do diretório `inhere`.

O desafio também recomenda utilizar o comando `reset` caso o terminal apresente problemas de exibição.

### Comandos que podem ser utilizados

`ls`, `cd`, `cat`, `file`, `du` e `find`.

### Resolução

Neste desafio, encontramos vários arquivos dentro do diretório `inhere`, porém apenas um deles contém texto legível por humanos.

Para identificar o tipo de conteúdo presente em cada arquivo, utilizamos o comando `file`.

Primeiro, acessamos o diretório:

```bash
cd inhere
```

Em seguida, utilizamos:

```bash
file ./*
```

O comando `file` analisa os arquivos e informa características sobre seu conteúdo, permitindo identificar, por exemplo, arquivos de texto ASCII, dados binários e outros formatos.

O resultado obtido foi:

```text
./-file00: data
./-file01: data
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: Non-ISO extended-ASCII text, with no line terminators
```

Ao analisar a saída, identificamos que o arquivo `-file07` foi classificado como `ASCII text`, indicando que contém texto ASCII.

Assim, podemos utilizar o comando `cat` para visualizar seu conteúdo:

```bash
cat ./-file07
```

Com isso, conseguimos extrair a senha para o próximo nível.

Nesse desafio, aprendemos a utilizar o comando `file` para identificar o tipo de conteúdo dos arquivos, uma habilidade importante quando precisamos investigar arquivos desconhecidos em um ambiente Linux.

---

## Aprendizados até aqui

Durante os primeiros níveis do Bandit, pratiquei:

- Conexão remota utilizando SSH.
- Navegação entre diretórios.
- Listagem de arquivos e diretórios.
- Leitura de arquivos utilizando `cat`.
- Utilização de caminhos explícitos.
- Manipulação de nomes de arquivos com hífens.
- Manipulação de nomes de arquivos com espaços.
- Identificação e visualização de arquivos ocultos.
- Identificação do tipo de conteúdo de arquivos utilizando `file`.

Este projeto continuará sendo atualizado conforme avanço pelos próximos níveis do Bandit, documentando os comandos utilizados, os problemas encontrados e os conhecimentos adquiridos durante a prática.

---

**Projeto de aprendizado pessoal — Linux, infraestrutura e fundamentos de segurança da informação.**
