# Lab 251 — Scripts de Shell Bash

**Curso:** AWS / Escola da Nuvem — Princípios básicos do Linux  
**Data da execução:** 04/12/2026  
**Ambiente:** instância EC2 de laboratório no Vocareum, região us-west-2 (Oregon), acessada por SSH a partir do Debian WSL  
**Status:** atividades práticas concluídas, backup conferido e encerramento do laboratório confirmado pela usuária

## Objetivo

Criar e executar um script Bash chamado backup.sh para **automatizar um backup compactado da pasta CompanyA**, incluindo data e hora no nome do arquivo de destino.

## 1. Acesso e validação do ambiente

A conexão SSH à EC2 foi confirmada no acompanhamento. A autenticação usou uma chave privada PEM temporária, não publicada neste repositório.

No diretório pessoal da instância, o comando ls confirmou a existência das pastas necessárias:

~~~bash
ls
~~~

**Saída informada:**

~~~text
backups  CompanyA
~~~

A pasta CompanyA é a origem do backup. A pasta backups é o destino. Depois de verificar CompanyA, a usuária voltou para a pasta pessoal:

~~~bash
cd ~
pwd
~~~

**Diretório confirmado no roteiro:** /home/ec2-user.

## 2. Criar o arquivo do script

~~~bash
touch backup.sh
ls -l backup.sh
~~~

**Saída real compartilhada:**

~~~text
-rw-rw-r-- 1 ec2-user ec2-user 0 Dec  4 22:57 backup.sh
~~~

O arquivo estava vazio, com tamanho 0.

## 3. Dar permissão de execução

~~~bash
sudo chmod 755 backup.sh
ls -l backup.sh
~~~

**Saída real compartilhada:**

~~~text
-rwxr-xr-x 1 ec2-user ec2-user 0 Dec  4 22:57 backup.sh
~~~

O modo **755** significa:
- 7: proprietário pode ler, escrever e executar;
- 5: grupo pode ler e executar;
- 5: outros usuários podem ler e executar.

## 4. Criar o script de backup

O arquivo foi aberto com:

~~~bash
vi backup.sh
~~~

No editor vi, pressionar i inicia a inserção. O conteúdo orientado e confirmado como salvo foi:

~~~bash
#!/bin/bash

DAY="$(date +%Y_%m_%d_%T_%H_%M)"

BACKUP="/home/$USER/backups/$DAY-backup-CompanyA.tar.gz"

tar -cvzf "$BACKUP" "/home/$USER/CompanyA"
~~~

Depois de inserir o conteúdo, a usuária salvou e saiu usando Esc, :wq e Enter.

### Explicação linha por linha

| Trecho | Para que serve |
| --- | --- |
| #!/bin/bash | Usa Bash como interpretador na execução direta |
| date +%Y_%m_%d_%T_%H_%M | Obtém data/hora para diferenciar o nome de cada backup |
| DAY=... | Guarda essa data formatada em uma variável |
| $USER | Indica o usuário atual; no laboratório, ec2-user |
| BACKUP=... | Monta o caminho e nome do arquivo .tar.gz |
| tar -cvzf | Cria um arquivo tar compactado com gzip e mostra os itens processados |

**Complemento técnico:** o formato de data deste roteiro inclui a hora duas vezes, pois %T representa HH:MM:SS e %H_%M acrescenta novamente hora e minuto. Isso não impediu a execução e foi mantido por fidelidade ao exercício.

**Correção de tradução:** o roteiro da plataforma continha comandos traduzidos de forma incorreta, como “toque em” para touch e “senha” para pwd. Aqui foram usados os comandos Bash válidos. Também foi utilizado tar -cvzf, que foi o comando efetivamente escrito no script durante o acompanhamento.

## 5. Executar o script

~~~bash
./backup.sh
~~~

**Saída real compartilhada:**

~~~text
tar: Removing leading '/' from member names
/home/ec2-user/CompanyA/
/home/ec2-user/CompanyA/Management/
/home/ec2-user/CompanyA/Management/Sections.csv
/home/ec2-user/CompanyA/Management/Promotions.csv
/home/ec2-user/CompanyA/Employees/
/home/ec2-user/CompanyA/Employees/Schedules.csv
/home/ec2-user/CompanyA/Finance/
/home/ec2-user/CompanyA/Finance/Salary.csv
/home/ec2-user/CompanyA/Finance/Hourly.csv
/home/ec2-user/CompanyA/HR/
/home/ec2-user/CompanyA/HR/Managers.csv
/home/ec2-user/CompanyA/HR/Assessments.csv
/home/ec2-user/CompanyA/IA/
/home/ec2-user/CompanyA/SharedFolders/
~~~

A mensagem Removing leading '/' from member names **não indica falha**. O tar retira a barra inicial dos caminhos absolutos ao armazenar os itens no arquivo para evitar gravar entradas com caminhos absolutos.

O terminal voltou ao prompt sem mostrar erro de compactação.

## 6. Verificar o arquivo gerado

~~~bash
ls -lh backups/
~~~

**Saída real compartilhada:**

~~~text
total 4.0K
-rw-rw-r-- 1 ec2-user ec2-user 386 Dec  4 23:02 2026_12_04_23:02:28_23_02-backup-CompanyA.tar.gz
~~~

### Resultado

| Campo | Confirmação |
| --- | --- |
| Script | backup.sh |
| Origem | /home/ec2-user/CompanyA |
| Destino | /home/ec2-user/backups |
| Arquivo | 2026_12_04_23:02:28_23_02-backup-CompanyA.tar.gz |
| Tamanho | 386 bytes |
| Compactação | Realizada sem erro aparente |
| Verificação | Arquivo presente na pasta backups |
| Laboratório | Encerramento no Vocareum confirmado |

**Limite da validação:** a existência do arquivo, seu tamanho e a saída do tar foram confirmados. O conteúdo não foi extraído nem testado por restauração durante a sessão relatada.

## 7. Comandos aprendidos

| Comando | Função |
| --- | --- |
| pwd | Mostrar o diretório atual |
| ls | Listar arquivos e pastas |
| cd ~ | Voltar à pasta pessoal |
| touch backup.sh | Criar o script vazio |
| sudo chmod 755 backup.sh | Definir permissão de execução |
| vi backup.sh | Editar o script |
| ./backup.sh | Executar o script |
| date | Obter data e hora |
| tar -cvzf | Criar um arquivo tar.gz |
| ls -lh backups/ | Conferir a existência e o tamanho do backup |

## 8. Revisão

1. Por que usamos #!/bin/bash no início do script?
2. Qual variável guarda a data formatada?
3. Para que serve $USER?
4. Por que o backup recebeu data e hora no nome?
5. Qual comando confirmou que o arquivo .tar.gz foi criado?
6. O aviso do tar sobre a barra inicial indica erro?

**Gabarito:** 1) Indica o interpretador. 2) DAY. 3) Obter o nome do usuário. 4) Diferenciar arquivos de backup. 5) ls -lh backups/. 6) Não, é aviso sobre nomes relativos no arquivo tar.

## 9. Conclusão e referências

**Concluído:** o script foi criado, recebeu permissão de execução, gerou o arquivo compactado, teve seu resultado conferido no diretório de destino e o ambiente foi encerrado no Vocareum.

**Aula relacionada:** [Material 08 — Scripts de Shell Bash](../../materiais-de-estudo/linux/08-scripts-de-shell-bash.md).

**Prática complementar de aula:** [Exercícios com for, until e while](../../praticas-em-aula/linux/for-until-while-bash/README.md).

**Origem das informações:** instruções do Lab 251 e saídas reais do terminal fornecidas na conversa. Não houve nova execução na AWS durante a escrita deste registro. Nenhuma chave PEM, IP público temporário, senha ou credencial foi publicada.
