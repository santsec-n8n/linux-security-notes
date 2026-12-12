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



## Bandit Level 5 → Level 6

Objetivo do nível

A senha para o próximo nível está armazenada em algum arquivo dentro do diretório inhere.

O arquivo possui as seguintes características:

- Legível por humanos.
- Tamanho de exatamente 1033 bytes.
- Não executável.

Comandos que podem ser utilizados

ls, cd, cat, file, du e find.

Resolução

Neste desafio, precisamos localizar um arquivo específico dentro de vários diretórios e arquivos existentes.

Como o enunciado informa as características do arquivo, podemos utilizar o comando find com diferentes filtros para encontrar aquele que atende aos requisitos.

Primeiro, acessamos o diretório inhere e iniciamos a pesquisa:

```bash
cd inhere
```

Em seguida, executamos:

```bash
find -type f -readable -size 1033c
```

O resultado foi:

```bash
./maybehere07/.file2
```

O comando find permite pesquisar arquivos e diretórios utilizando diferentes critérios.

Neste caso, utilizamos os seguintes parâmetros:

- -type f: pesquisa somente arquivos comuns.
- -readable: retorna arquivos que podem ser lidos pelo usuário atual.
- -size 1033c: procura arquivos com exatamente 1033 bytes.

O caractere c representa bytes, permitindo especificar o tamanho exato do arquivo.

Após localizar o arquivo, utilizamos cat para visualizar seu conteúdo:

```bash
cat ./maybehere07/.file2
```

Com isso, conseguimos visualizar a senha para o próximo nível.

Nesse desafio, aprendi a combinar diferentes filtros do comando find para localizar arquivos com características específicas, sem precisar verificar manualmente cada arquivo existente.

## Bandit Level 6 → Level 7

Objetivo do nível

A senha para o próximo nível está armazenada em algum lugar do servidor e possui as seguintes características:

- Pertence ao usuário bandit7.
- Pertence ao grupo bandit6.
- Possui exatamente 33 bytes.

Comandos que podem ser utilizados

ls, cd, cat, file, du, find e grep.

Resolução

Neste desafio, precisamos encontrar um arquivo que pode estar localizado em qualquer lugar do sistema de arquivos.

Inicialmente, tentei executar o seguinte comando:

```bash
find -user bandit7 -group bandit6 -size 33c -type f
```

Porém, não encontrei o arquivo porque estava dentro do diretório /home/bandit6.

O comando find estava pesquisando somente a partir do diretório atual.

Como o desafio informa que o arquivo pode estar em qualquer lugar do servidor, precisamos iniciar a pesquisa a partir da raiz do sistema.

Para resolver, utilizei:

```bash
find /. -user bandit7 -group bandit6 -size 33c -type f 2>/dev/null
```

O resultado foi:

```bash
/./var/lib/dpkg/info/bandit7.password
```

Nesse comando, utilizei diferentes parâmetros:

- /. : define a raiz do sistema como ponto inicial da pesquisa.
- -user bandit7: procura arquivos pertencentes ao usuário bandit7.
- -group bandit6: procura arquivos pertencentes ao grupo bandit6.
- -size 33c: procura arquivos com exatamente 33 bytes.
- -type f: retorna somente arquivos comuns.
- 2>/dev/null: descarta as mensagens de erro.

Uma observação importante é que / e /. representam essencialmente o mesmo ponto de partida nesse contexto.

Entendendo o redirecionamento 2>/dev/null

Durante uma pesquisa a partir da raiz do sistema, podemos encontrar diretórios nos quais não temos permissão de acesso.

O Linux possui três fluxos padrão:

- 0 (stdin): entrada padrão.
- 1 (stdout): saída padrão.
- 2 (stderr): saída de erros.

Quando utilizamos 2>/dev/null, estamos redirecionando as mensagens de erro para /dev/null, um dispositivo que descarta tudo que recebe.

Isso não altera as permissões dos arquivos nem concede acesso. Apenas evita que as mensagens de erro apareçam no terminal.

Após localizar o arquivo, utilizei o caminho encontrado para visualizar seu conteúdo:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

Com isso, consegui encontrar a senha para o próximo nível.

O arquivo estava localizado dentro de /var/lib/dpkg/info, diretório utilizado pelo sistema de gerenciamento de pacotes Debian (dpkg) para armazenar informações relacionadas aos pacotes instalados.

Nesse desafio, aprendi a pesquisar em todo o sistema de arquivos, combinar filtros de proprietário, grupo e tamanho, além de utilizar redirecionamentos para controlar a saída do terminal.

## Bandit Level 7 → Level 8

Objetivo do nível

A senha para o próximo nível está armazenada no arquivo data.txt, ao lado da palavra millionth.

Comandos que podem ser utilizados

man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2 e xxd.

Resolução

Neste desafio, precisamos localizar uma informação específica dentro de um arquivo de texto.

Diferentemente dos níveis anteriores, não precisamos procurar um arquivo por suas permissões ou tamanho. O objetivo é encontrar uma palavra específica dentro do conteúdo de data.txt.

Para isso, utilizei o comando grep.

O grep é uma ferramenta utilizada no Linux para pesquisar palavras, expressões e padrões de texto dentro de arquivos.

Primeiro, verifiquei se o arquivo estava presente no diretório atual:

```bash
ls -l
```

Após confirmar a existência de data.txt, executei:

```bash
grep "millionth" data.txt
```

O resultado foi:

```text
millionth       [SENHA OMITIDA]
```

O comando encontrou a palavra millionth e retornou a linha completa, incluindo a senha correspondente.

Entendendo o comando

- grep: executa a pesquisa textual.
- "millionth": palavra que desejo localizar.
- data.txt: arquivo no qual a pesquisa será realizada.

O grep percorre o conteúdo do arquivo e retorna as linhas que correspondem ao padrão informado.

Outros parâmetros úteis do grep

Durante meus estudos, também identifiquei algumas opções importantes:

- grep -i: ignora diferenças entre letras maiúsculas e minúsculas.
- grep -n: exibe o número da linha encontrada.
- grep -v: exibe as linhas que não correspondem ao padrão.
- grep -r: realiza pesquisas recursivas em diretórios.
- grep -w: procura uma palavra inteira.

Dificuldades encontradas durante a resolução

Durante a execução do desafio, cometi alguns erros que ajudaram a compreender melhor o funcionamento dos comandos no terminal.

Inicialmente, tentei procurar pela palavra traduzida para o português:

```bash
grep "milionésimo" data.txt
```

Porém, o comando não retornou resultados porque a palavra presente no arquivo estava em inglês.

A solução foi utilizar exatamente o termo indicado no desafio:

```bash
grep "millionth" data.txt
```

Também tentei executar:

```bash
grep "millionth" /.
```

Nesse caso, o terminal retornou um erro informando que /. é um diretório. Isso aconteceu porque o grep precisava receber um arquivo para realizar a pesquisa, e não um diretório.

Em outra tentativa, esqueci de fechar as aspas:

```bash
grep "millionth
```

O terminal apresentou o caractere >, indicando que estava aguardando o restante do comando.

Utilizei Ctrl + C para cancelar a operação.

Por fim, também tentei informar um caminho incorreto:

```bash
grep "millionth" bandit7/data.txt
```

O arquivo não foi encontrado porque eu já estava dentro do diretório pessoal de bandit7. Portanto, bastava informar o nome do arquivo diretamente.

Nesse desafio, aprendi a utilizar o grep para pesquisar informações específicas dentro de arquivos, compreender mensagens de erro e trabalhar com caminhos relativos.

Aprendizados até aqui

Durante os níveis 5 até 7 do Bandit, pratiquei:

- Pesquisa de arquivos utilizando find.
- Combinação de filtros em pesquisas.
- Identificação de arquivos por tamanho.
- Verificação de permissões de leitura.
- Identificação de proprietários e grupos utilizando -user e -group.
- Pesquisa a partir da raiz do sistema.
- Utilização de redirecionamentos com 2>/dev/null.
- Entendimento dos fluxos stdin, stdout e stderr.
- Pesquisa textual utilizando grep.
- Utilização de parâmetros adicionais do grep.
- Interpretação de mensagens de erro no terminal.
- Diferença entre caminhos relativos e diretórios.

Este projeto continuará sendo atualizado conforme avanço pelos próximos níveis do Bandit, documentando os comandos utilizados, os problemas encontrados e os conhecimentos adquiridos durante a prática.

Projeto de aprendizado pessoal — Linux, infraestrutura e fundamentos de segurança da informação.
