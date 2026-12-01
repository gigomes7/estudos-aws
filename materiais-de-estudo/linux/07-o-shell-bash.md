# Material 07 — O shell Bash

**Escola da Nuvem | Princípios básicos do Linux | 30/11/2026**

Guia de estudo organizado a partir dos slides e anotações compartilhados. Conceitos explicados de forma simples, exemplos práticos, correções técnicas e vínculo com o Lab 249.

## 1. O que é shell? E o que é Bash?

O **shell** é um programa que interpreta comandos do usuário. O **Bash** (Bourne Again Shell) é um dos shells mais usados no Linux.

**Analogia:** o terminal é a janela por onde você conversa com o computador; o Bash interpreta o que você digita.

~~~bash
pwd             # Mostra a pasta atual
whoami          # Mostra o usuário atual
echo "Olá!"     # Exibe uma mensagem
~~~

## 2. Variáveis: como guardar informações

**Variável = uma caixinha com nome que guarda um valor.**

~~~bash
curso="AWS"
echo "$curso"
~~~

**Resultado:** AWS.

~~~bash
curso="Linux"
echo "$curso"
~~~

**Resultado:** Linux. O valor foi alterado.

- curso é o nome da variável;
- = atribui o valor;
- "AWS" é o valor guardado;
- $curso consulta esse valor.

**Regras para lembrar:**
- Não coloque espaços antes ou depois do sinal =.
- Para textos com espaços, utilize aspas: nome="Ana Silva".
- Nomes podem ter letras, números e _, mas não devem começar por número.
- O Bash distingue letras maiúsculas e minúsculas: curso não é CURSO.
- Em geral, use aspas ao expandir variáveis: echo "$nome".

### Cuidado com $ e substituição de comandos

~~~bash
echo "$curso"       # Mostra o valor da variável
echo "$(pwd)"       # Executa o comando pwd e mostra seu resultado
~~~

**Correção dos slides:** para mostrar uma variável use $NOME ou a forma com chaves; $(NOME) tenta executar NOME como um comando.

## 3. Variáveis de shell x variáveis de ambiente

Uma **variável de shell** pertence à sessão atual do Bash. Uma **variável de ambiente** pode ser recebida pelos programas iniciados a partir dessa sessão, desde que esteja exportada.

~~~bash
turma="AWS"
echo "$turma"

export turma
~~~

Também é possível declarar e exportar diretamente:

~~~bash
export curso="AWS"
~~~

**Analogia:** uma variável comum é uma anotação do seu Bash; uma variável exportada também é entregue aos programas que ele iniciar.

O export não torna a configuração permanente automaticamente e não muda os programas que já estavam em execução.

### Comandos para consultar

~~~bash
env
printenv PATH
echo "$HOME"
export -p
~~~

- env mostra variáveis presentes no ambiente.
- printenv PATH mostra o valor de PATH.
- echo "$HOME" mostra uma variável específica.
- export -p mostra as variáveis marcadas para exportação.

## 4. Variáveis comuns do Linux

| Variável | Significado |
| --- | --- |
| HOME | Pasta pessoal |
| USER | Nome do usuário, quando definida |
| PATH | Lista de pastas onde procurar comandos executáveis |
| SHELL | Shell de login configurado, quando definido |
| PWD | Pasta atual |
| PS1 | Configuração do prompt principal do Bash |

~~~bash
echo "$HOME"
echo "$USER"
echo "$PATH"
echo "$SHELL"
~~~

**Correção importante:** PATH é usado para encontrar **executáveis**, não para pesquisar bibliotecas em geral.

## 5. PATH: como o Bash encontra os comandos?

O PATH é como uma lista de endereços em que o Bash procura programas quando digitamos apenas o nome deles.

~~~bash
echo "$PATH"
~~~

Exemplo ilustrativo:

~~~text
/usr/local/bin:/usr/bin:/home/ec2-user/bin
~~~

Os diretórios são separados por dois-pontos (:).

### Exemplo real do Lab 249

O script estava localizado em:

~~~text
/home/ec2-user/CompanyA/bin/hello.sh
~~~

Estando dentro da pasta bin, foi executado assim:

~~~bash
./hello.sh
~~~

Estando dentro de CompanyA, foi executado assim:

~~~bash
./bin/hello.sh
~~~

Mas somente hello.sh retornou **command not found**, porque a pasta do script não estava em PATH.

A solução foi:

~~~bash
PATH=$PATH:/home/ec2-user/CompanyA/bin
hello.sh
~~~

**Resultado confirmado:** hello ec2-user.

Entendendo:
- PATH= recebe um novo valor;
- $PATH mantém os diretórios anteriores;
- : separa os caminhos;
- /home/ec2-user/CompanyA/bin é adicionado ao fim.

**Importante:** essa alteração foi feita na sessão atual, não é automaticamente permanente. Também não é correto afirmar que o Bash pesquisa sempre o diretório atual: o prefixo ./ fornece explicitamente essa localização.

## 6. Alias: um atalho para comandos

Um **alias** é um apelido para executar um comando maior com menos digitação.

~~~bash
alias ll='ls -la'
ll
~~~

Agora ll executa ls -la.

~~~bash
alias          # Lista aliases
alias ll       # Mostra a definição de ll
unalias ll     # Remove ll
~~~

### Exemplo do Lab 249: criar backup

~~~bash
alias backup='tar -cvzf '
backup backup_companyA.tar.gz CompanyA
~~~

O alias expande backup para tar -cvzf, permitindo informar o arquivo de destino e a pasta a ser compactada.

| Opção do tar | Significado |
| --- | --- |
| -c | Criar o tar |
| -v | Mostrar os itens processados |
| -z | Compactar com gzip |
| -f | Indicar o arquivo de saída |

**Resultado confirmado na prática:** o backup foi criado e tinha 441 bytes.

O alias definido no terminal atual não fica salvo para sempre. Para comandos com lógica mais complexa, funções Bash costumam ser mais adequadas.

## 7. Arquivos de inicialização do Bash

O Bash pode carregar arquivos de configuração distintos, dependendo do modo de abertura e da distribuição.

| Arquivo | Uso habitual |
| --- | --- |
| /etc/profile | Configuração geral de sessões de login |
| ~/.bash_profile | Configuração de login do usuário, se existir |
| ~/.bash_login | Alternativa se não houver ~/.bash_profile |
| ~/.profile | Outra alternativa pessoal para login |
| ~/.bashrc | Configuração pessoal de shells Bash interativos não-login |
| /etc/bashrc | Configuração global em algumas distribuições Red Hat |
| /etc/bash.bashrc | Configuração global em algumas distribuições Debian |

**Atenção:** nem todos esses arquivos são lidos em todo início de Bash. O comportamento depende da distribuição e se o shell é interativo e/ou de login.

### Visualizar arquivos ocultos e configurações

~~~bash
ls -a ~
cat ~/.bashrc
cat /etc/profile
~~~

- ls -a inclui nomes de arquivos ocultos, como .bashrc;
- cat permite ler arquivos sem alterá-los.

**Correção do material:** não use cd /etc/profile para visualizar o arquivo. /etc/profile **é um arquivo**, não um diretório.

Para manter um alias em futuras sessões interativas, normalmente pode-se registrá-lo em ~/.bashrc, por exemplo:

~~~bash
alias ll='ls -la'
~~~

Edite configurações de inicialização com cuidado. Um erro de sintaxe pode causar problemas na abertura do shell.

## 8. Diferença entre variável, export, PATH e alias

| Recurso | Para que serve | Exemplo |
| --- | --- | --- |
| Variável | Guardar um valor | curso="AWS" |
| $ | Consultar valor | echo "$curso" |
| export | Passar variável aos processos filhos | export curso |
| PATH | Definir caminhos de busca de executáveis | echo "$PATH" |
| alias | Criar atalho de comando | alias ll='ls -la' |

## 9. Exercício opcional no Debian WSL

Estes comandos são apenas sugestões de prática; não foram executados pela usuária durante o Lab 249.

~~~bash
curso="AWS"
echo "Meu curso é $curso"

echo "$HOME"
echo "$PATH"

alias ola='echo Olá do Bash'
ola
alias ola
unalias ola
~~~

Não exige sudo nem altera arquivos do sistema.

## 10. Perguntas de revisão

1. Qual é a função de um shell?
2. Para que serve uma variável?
3. Como mostrar o valor da variável curso?
4. Pode colocar espaços em curso = "AWS"?
5. O que o comando export faz?
6. Qual variável define onde o Bash procura executáveis?
7. O que separa os diretórios dentro do PATH?
8. Qual comando adicionou CompanyA/bin ao PATH no Lab 249?
9. Qual é a função de um alias?
10. Como visualizar ~/.bashrc?

**Gabarito:** 1) Interpretar comandos. 2) Guardar valores. 3) echo "$curso". 4) Não. 5) Disponibiliza a variável aos processos filhos. 6) PATH. 7) Dois-pontos (:). 8) PATH=$PATH:/home/ec2-user/CompanyA/bin. 9) Criar um nome curto para um comando. 10) cat ~/.bashrc.

## 11. Cola rápida de prova

- **Bash** é um shell que interpreta comandos.
- **Variável** guarda um valor; $nome consulta o valor.
- **export** torna a variável herdável pelos processos filhos.
- **env** mostra variáveis de ambiente.
- **PATH** é uma lista de diretórios de comandos executáveis.
- **alias** cria atalhos.
- **~/.bashrc** contém configurações pessoais comuns para Bash interativo.
- **/etc/profile** é um arquivo de configuração para sessões de login em ambientes que o carregam.

## Laboratório relacionado

[Lab 249 — Shell Bash](../../laboratorios/249-shell-bash/README.md).

**Fonte:** slides e anotações da aula “O shell Bash — Princípios básicos do Linux” enviados no chat. Material resumido em palavras próprias, com observações técnicas explícitas e sem reproduzir os slides na íntegra.
