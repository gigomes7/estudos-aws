# Lab 249 — Shell Bash

**Data:** 30/11/2026  
**Ambiente:** Amazon EC2 temporária do Vocareum, região us-west-2 (Oregon), acesso pelo Debian WSL via SSH.  
**Status:** tarefas práticas concluídas e encerramento no Vocareum confirmado.

## Objetivo

Aprender a criar um **alias** para compactar uma pasta, executar scripts usando caminhos relativos e configurar a variável **PATH** para encontrar comandos sem informar seus caminhos completos.

## Tarefa 1 — Conexão à EC2

Foi usada uma chave PEM de laboratório no Debian WSL, com permissão de leitura restrita ao proprietário.

Exemplos dos comandos de acesso, com os dados temporários omitidos:

~~~bash
chmod 400 ~/CHAVE_DO_LAB.pem
ssh -i ~/CHAVE_DO_LAB.pem ec2-user@<IP_PUBLICO_DO_LAB>
~~~

**Resultado confirmado:** conexão como ec2-user, dentro da EC2.

### Validar diretório

~~~bash
pwd
~~~

**Saída confirmada:**

~~~text
/home/ec2-user
~~~

Durante a verificação, o diretório CompanyA também foi acessado; em seguida, a usuária voltou para /home/ec2-user para realizar o backup da pasta inteira.

## Tarefa 2 — Criar um alias para backup

### Criar o atalho

~~~bash
alias backup='tar -cvzf '
~~~

O Bash passa a expandir backup para tar -cvzf, seguido pelos argumentos digitados.

| Opção do tar | Significado |
| --- | --- |
| -c | Criar o arquivo tar |
| -v | Mostrar os itens processados |
| -z | Compactar com gzip |
| -f | Informar o nome do arquivo de saída |

### Primeira tentativa — erro de digitação corrigido

A primeira execução usou o nome de pasta ComapanyA (incorreto):

~~~bash
backup backup_companyA.tar.gz ComapanyA
~~~

**Mensagem observada:**

~~~text
tar: ComapanyA: Cannot stat: No such file or directory
tar: Exiting with failure status due to previous errors
~~~

A grafia correta é **CompanyA**, confirmada no diretório pessoal. Como a tentativa falhou, o comando foi repetido com o nome correto.

### Backup realizado

~~~bash
backup backup_companyA.tar.gz CompanyA
~~~

**Saída real da execução:**

~~~text
CompanyA/
CompanyA/Management/
CompanyA/Management/Sections.csv
CompanyA/Management/Promotions.csv
CompanyA/Employees/
CompanyA/Employees/Schedules.csv
CompanyA/Finance/
CompanyA/Finance/Salary.csv
CompanyA/HR/
CompanyA/HR/Managers.csv
CompanyA/HR/Assessments.csv
CompanyA/IA/
CompanyA/SharedFolders/
CompanyA/bin/
CompanyA/bin/hello.sh
~~~

### Confirmar arquivo gerado

~~~bash
ls -lh backup_companyA.tar.gz
~~~

**Saída confirmada:**

~~~text
-rw-rw-r-- 1 ec2-user ec2-user 441 Nov 30 23:53 backup_companyA.tar.gz
~~~

**Resultado:** arquivo compactado criado com sucesso, com **441 bytes**, contendo a estrutura CompanyA.

**Ponto de estudo:** o alias existe apenas no shell atual, a menos que seja salvo em um arquivo de configuração, como ~/.bashrc. O alias simplifica o comando; não cria uma função independente que valida parâmetros.

## Tarefa 3 — Explorar e atualizar PATH

### Executar o script na própria pasta

~~~bash
cd /home/ec2-user/CompanyA/bin
./hello.sh
~~~

**Resultado confirmado:**

~~~text
hello ec2-user
~~~

O prefixo ./ indica que o executável está no diretório atual.

### Executar o script usando caminho relativo

~~~bash
cd ..
./bin/hello.sh
~~~

**Resultado confirmado:**

~~~text
hello ec2-user
~~~

Agora o terminal está em /home/ec2-user/CompanyA, mas o caminho ./bin/hello.sh permite localizar o script dentro da subpasta bin.

### Executar somente pelo nome — falha esperada

~~~bash
hello.sh
~~~

**Resultado confirmado:** o Bash retornou um erro equivalente a:

~~~text
bash: hello.sh: command not found
~~~

Isso ocorreu porque CompanyA/bin não estava entre os diretórios registrados na variável PATH. Por padrão, o shell não procura automaticamente comandos na pasta atual.

### Consultar PATH

~~~bash
echo $PATH
~~~

**Resultado confirmado:** o PATH mostrou os diretórios usuais do sistema, mas não continha /home/ec2-user/CompanyA/bin.

A variável PATH contém uma **lista de diretórios para localizar executáveis**, separados por :.

### Adicionar a pasta do script

~~~bash
PATH=$PATH:/home/ec2-user/CompanyA/bin
~~~

- PATH= recebe um novo valor.
- $PATH preserva a lista anterior.
- : separa os diretórios.
- /home/ec2-user/CompanyA/bin é o novo caminho acrescentado.

**Importante:** o comando foi executado na sessão em andamento. Não altera automaticamente o PATH em sessões futuras.

### Testar a execução diretamente pelo nome

~~~bash
hello.sh
~~~

**Resultado confirmado:**

~~~text
hello ec2-user
~~~

**Conclusão:** após a inclusão da pasta em PATH, o Bash encontrou e executou o script sem precisar de ./bin/hello.sh.

## Resumo dos comandos praticados

| Comando | Finalidade |
| --- | --- |
| pwd | Verificar o diretório atual |
| cd .. | Voltar ao diretório pai |
| alias backup='tar -cvzf ' | Criar atalho de backup |
| backup backup_companyA.tar.gz CompanyA | Compactar a pasta CompanyA |
| ls -lh backup_companyA.tar.gz | Conferir arquivo e tamanho |
| cd /home/ec2-user/CompanyA/bin | Acessar pasta do script |
| ./hello.sh | Executar script da pasta atual |
| ./bin/hello.sh | Executar script por caminho relativo |
| hello.sh | Executar script por nome, se estiver em PATH |
| echo $PATH | Mostrar a lista de diretórios procurados |
| PATH=$PATH:/home/ec2-user/CompanyA/bin | Acrescentar um diretório a PATH |

## Perguntas rápidas para revisão

1. Para que serve um alias?
2. O que fazem as opções -c, -v, -z e -f do tar?
3. Por que ./hello.sh funcionou, mas hello.sh retornou command not found inicialmente?
4. O que o caractere : separa em PATH?
5. A atribuição PATH=$PATH:/caminho fica ativa em todas as sessões futuras?

**Gabarito:** 1) Atalho para um comando. 2) Criar, mostrar os arquivos, compactar com gzip e indicar arquivo de destino. 3) ./ fornece o caminho relativo; sem ele, o Bash procura em PATH. 4) Diretórios. 5) Não, não automaticamente.

## Finalização

- **Tarefa 1:** conexão à EC2 confirmada.
- **Tarefa 2:** alias criado; erro de digitação da pasta corrigido; backup criado e conferido.
- **Tarefa 3:** script executado com caminhos explícitos; erro esperado sem PATH; PATH atualizado; script executado diretamente.
- **Vocareum:** encerramento confirmado pela usuária em 30/11/2026.

## Material teórico relacionado

[Guia 07 — O shell Bash](../../materiais-de-estudo/linux/07-o-shell-bash.md).

**Fonte:** roteiro do Lab 249 fornecido na conversa e resultados de terminal enviados e confirmados durante o acompanhamento. Não houve nova execução na AWS para produzir esta documentação.

**Segurança:** não foram publicados a chave privada PEM, IP público da instância, credenciais ou conteúdo sensível.
