# Material 08 — Scripts de Shell Bash

**Escola da Nuvem | Princípios básicos do Linux | 01/12/2026**

Guia de estudo autoral baseado nos slides e anotações enviados nesta conversa. Objetivo: entender **o que é um script, como executá-lo e como automatizar tarefas utilizando variáveis, condições e loops**. Os exemplos práticos complementares estão sinalizados e não foram executados automaticamente na AWS.

## 1. O que é um script Bash?

Um **script** é um arquivo de texto contendo vários comandos. O Bash interpreta esses comandos e executa a tarefa definida.

**Usos apresentados na aula:**
- Fazer backups.
- Arquivar logs.
- Configurar sistemas e serviços.
- Automatizar tarefas repetitivas.
- Agendar scripts usando cron.
- Localizar e organizar arquivos.

**Analogia:** em vez de digitar uma receita de comandos manualmente a cada vez, você deixa a receita escrita num arquivo e a executa quando precisar.

## 2. Estrutura de um script

Exemplo simples inspirado nos slides:

~~~bash
#!/bin/bash
# Exemplo para apresentar o usuário e a data

echo "Olá, $USER!"
echo "Hoje é $(date)"
~~~

| Item | Explicação |
| --- | --- |
| #!/bin/bash | **Shebang:** informa qual interpretador deve executar o arquivo quando chamado diretamente |
| # comentário | Anotação que normalmente não é executada |
| echo | Mostra uma mensagem |
| $USER | Valor de uma variável de ambiente |
| $(date) | Executa date e insere sua saída no texto |

**Importante:** embora o caractere # introduza comentários no Bash, o shebang #! na primeira linha é especial para a execução de arquivos.

## 3. Como criar e executar um script

**Etapas da aula:**
1. Criar um arquivo .sh em um editor (nano, vim etc.).
2. Escrever os comandos.
3. Salvar o arquivo.
4. Dar permissão de execução.
5. Executar usando ./.

~~~bash
nano hello.sh
chmod u+x hello.sh
./hello.sh
~~~

**Permissões citadas nos slides:**

~~~bash
chmod 744 hello.sh
ls -l hello.sh
~~~

A permissão 744 resulta em **rwxr--r--**: o dono pode ler, escrever e executar; os demais apenas ler. Já chmod u+x acrescenta permissão de execução para o dono, sem redefinir as outras permissões.

**Por que ./?** O Bash procura comandos nos diretórios do PATH. Normalmente, a pasta atual não está nessa lista. O prefixo ./ indica que o arquivo está no diretório atual. Você já estudou esse comportamento no [Lab 249](../../laboratorios/249-shell-bash/README.md).

**Explicação adicional:** bash hello.sh é outra forma de executar um arquivo legível diretamente com o interpretador Bash, mesmo sem o bit de execução habilitado.

## 4. Documentação e comentários

Os slides recomendam escrever comentários explicando a finalidade, o autor, a data, os parâmetros e o modo de uso do script.

~~~bash
#!/bin/bash
# Título: verificar-usuario.sh
# Objetivo: exibir informações básicas da sessão
# Uso: ./verificar-usuario.sh

echo "Usuário: $USER"
echo "Diretório: $(pwd)"
~~~

Não há um único modelo obrigatório. O importante é que outra pessoa consiga compreender o script.

## 5. Variáveis: guardar valores

Variável é uma **caixinha identificada por um nome** que armazena um valor.

~~~bash
#!/bin/bash
NOME="Ana"
echo "Olá, $NOME!"
~~~

**Resultado:** Olá, Ana!

- NOME recebe um valor.
- = significa atribuir.
- $NOME recupera o valor.
- Não coloque espaços antes nem depois de = na atribuição.

## 6. read: receber dados do usuário

Os slides mostram como pedir uma informação e armazená-la.

~~~bash
#!/bin/bash
echo "Qual é seu nome?"
read nome
echo "Olá, $nome"
~~~

O comando **read** espera a pessoa digitar uma resposta. Essa resposta fica na variável nome.

**Complemento técnico:** para evitar interpretação especial de barras invertidas, scripts reais frequentemente usam read -r nome.

## 7. Argumentos $1 e $2

Também podemos passar valores diretamente ao executar um script.

~~~bash
./soma.sh 3 8
~~~

Dentro de soma.sh:
- $1 = 3, o primeiro argumento.
- $2 = 8, o segundo argumento.
- $0 representa como o script foi chamado.
- $# representa quantos argumentos foram recebidos.

**Exemplo do slide, com sintaxe Bash legível:**

~~~bash
#!/bin/bash
soma=$(( $1 + $2 ))
echo "$1 + $2 = $soma"
~~~

**Resultado:** 3 + 8 = 11.

**$(( ... ))** é usado para cálculos aritméticos. A adição com + acontece dentro da expressão aritmética. Esse exemplo pressupõe dois argumentos numéricos.

## 8. Condicionais: if, elif, else, fi

Condicionais permitem criar **decisões** dentro do script.

### if: se a condição for verdadeira

~~~bash
#!/bin/bash
idade=20

if [ "$idade" -ge 18 ]; then
    echo "Maior de idade"
fi
~~~

- if: inicia o teste.
- then: inicia o trecho executado se for verdadeiro.
- fi: fecha a condição.

### if / else: duas possibilidades

~~~bash
#!/bin/bash
idade=16

if [ "$idade" -ge 18 ]; then
    echo "Maior de idade"
else
    echo "Menor de idade"
fi
~~~

### if / elif / else: três caminhos

~~~bash
#!/bin/bash
a=7
b=5

if [ "$a" -gt "$b" ]; then
    echo "Primeiro número maior"
elif [ "$a" -lt "$b" ]; then
    echo "Segundo número maior"
else
    echo "Números iguais"
fi
~~~

**Atenção ao exemplo de copiar e apagar dos slides:** o trecho com if [ cp file1 /tmp ] está escrito com sintaxe problemática. Para testar se a **execução de cp teve sucesso**, o formato adequado é:

~~~bash
if cp arquivo.txt pasta-destino/; then
    echo "Cópia concluída"
else
    echo "Falha na cópia"
fi
~~~

O exemplo acima é apenas ilustrativo e exige arquivo/pasta válidos. **Não apague o original sem validar o resultado e a integridade da cópia.**

## 9. test e comparação de números

O comando **test** e a forma **[ ... ]** verificam condições.

~~~bash
test 5 -gt 3
echo $?
~~~

**Resultado esperado de echo $?:** 0, pois 5 é maior que 3.

| Operador | Significado | Exemplo |
| --- | --- | --- |
| -eq | Igual | [ 5 -eq 5 ] |
| -ne | Diferente | [ 5 -ne 3 ] |
| -gt | Maior que | [ 5 -gt 3 ] |
| -ge | Maior ou igual | [ 5 -ge 5 ] |
| -lt | Menor que | [ 3 -lt 5 ] |
| -le | Menor ou igual | [ 3 -le 3 ] |

**Regra de Bash importante:** nas condições [ ... ], mantenha os espaços obrigatórios depois de [ e antes de ]. Com (( ... )), comparações aritméticas usam operadores convencionais, como > e <=:

~~~bash
if (( 7 > 5 )); then
    echo "Sete é maior"
fi
~~~

## 10. Comparação de textos

Os slides também apresentam testes de **strings**:

| Operador | Significado | Exemplo |
| --- | --- | --- |
| = | Igualdade | [ "$a" = "$b" ] |
| != | Diferença | [ "$a" != "$b" ] |
| -z | Texto vazio | [ -z "$a" ] |
| -n | Texto não vazio | [ -n "$a" ] |
| < e > | Ordem textual com sintaxe Bash [[ ... ]] | [[ "$a" < "$b" ]] |

~~~bash
a="AWS"
b="Linux"

if [ "$a" = "$b" ]; then
    echo "Textos iguais"
else
    echo "Textos diferentes"
fi
~~~

**Observação técnica adicional:** para < e > em comparações de strings, prefira [[ ... ]] no Bash. Na sintaxe [ ... ], esses símbolos precisam ser escapados para não funcionar como redirecionamento. A ordem textual pode depender da configuração regional.

## 11. Loops: for, while e until

Loops são instruções usadas para repetir comandos.

| Comando | O que faz |
| --- | --- |
| for | Repete para cada valor de uma lista |
| while | Repete enquanto a condição for verdadeira |
| until | Repete até que a condição fique verdadeira |
| done | Termina o bloco de repetição |

### for — cada elemento da lista

~~~bash
#!/bin/bash
for x in 1 2 3 a b c
do
    echo "Valor: $x"
done
~~~

**Saída:** Valor: 1, Valor: 2, Valor: 3, Valor: a, Valor: b e Valor: c, cada um em uma linha.

### while — enquanto for verdadeiro

~~~bash
#!/bin/bash
contador=1

while [ "$contador" -le 3 ]; do
    echo "$contador"
    ((contador++))
done
~~~

**Saída:** 1, 2 e 3.

### until — até ficar verdadeiro

~~~bash
#!/bin/bash
contador=1

until [ "$contador" -gt 3 ]; do
    echo "$contador"
    ((contador++))
done
~~~

**Saída:** 1, 2 e 3.

**Detalhe do slide de until:** quando o teste é contador -gt 10, o script imprime até 10, aumenta o contador para **11** e então a condição torna-se verdadeira, terminando o loop.

## 12. break e continue

Os slides comparam duas formas de controlar um loop:

- **break:** sai imediatamente da repetição.
- **continue:** pula o restante da repetição **atual** e segue para a próxima.

**Exemplo com break:**

~~~bash
for numero in 1 2 3 4 5; do
    if [ "$numero" -eq 4 ]; then
        break
    fi
    echo "$numero"
done
~~~

**Saída:** 1, 2, 3.

**Exemplo com continue:**

~~~bash
for numero in 1 2 3 4 5; do
    if [ "$numero" -eq 3 ]; then
        continue
    fi
    echo "$numero"
done
~~~

**Saída:** 1, 2, 4, 5.

**Correção de leitura:** continue não encerra todo o loop, só a iteração atual. É o break que interrompe o loop.

## 13. true, false, exit e $?

- **true:** comando que retorna status 0 (sucesso).
- **false:** comando que retorna status não zero (falha).
- **exit:** encerra o script/shell com um código de saída.
- **$?:** guarda o código de saída do comando executado mais recentemente.

~~~bash
true
echo $?        # 0

false
echo $?        # 1, normalmente
~~~

**Exemplo com verificação:**

~~~bash
#!/bin/bash

if touch meu-arquivo.txt; then
    echo "Arquivo criado"
    exit 0
else
    echo "Não foi possível criar o arquivo"
    exit 1
fi
~~~

**Aviso:** touch cria um arquivo quando ele não existe ou atualiza sua data quando já existe. Execute em uma pasta de estudos.

### Cuidado com while true

Os slides mostram que while true pode gerar um loop que roda continuamente. Um loop desse tipo precisa de um break ou de outra condição de término; caso contrário, pode ficar repetindo indefinidamente. Ctrl+C interrompe a execução interativa na maioria dos casos.

## 14. Substituição de comandos

Permite aproveitar a saída de um comando dentro de outro, como nos slides:

~~~bash
echo "Olá, $USER"
echo "Hoje é $(date)"
usuario=$(whoami)
echo "Executado por $usuario"
~~~

A forma $(comando) é mais fácil de ler do que a forma antiga com acentos graves (crases).

## 15. Automação na Amazon EC2 — User Data

Um slide mostra o uso de um **script de dados do usuário (User Data)** ao criar uma instância EC2. A ideia é automatizar a configuração inicial:

1. Instalar o servidor HTTP Apache.
2. Iniciar/configurar o serviço.
3. Criar uma página HTML.
4. Verificar a página pelo IP público da instância, quando a configuração de rede permitir.

**Essa parte é conceitual, como nos slides.** Não significa que foi criada uma instância nesta conversa. Antes de testar, verifique distribuição, gerenciador de pacotes, permissões da rede, credenciais e eventuais custos da AWS.

## 16. Comandos úteis citados

| Comando | O que faz |
| --- | --- |
| echo | Imprime texto |
| read | Recebe entrada do usuário |
| mkdir | Cria diretórios |
| touch | Cria arquivo vazio se não existir ou atualiza data |
| file | Identifica o tipo do arquivo |
| cp | Copia arquivos |
| mv | Move ou renomeia |
| chmod | Altera permissões |
| rm | Remove arquivos: usar com cuidado |
| ls | Lista itens |
| grep | Pesquisa linhas |
| cron/crontab | Agenda tarefas |
| if, elif, else, fi | Tomam decisões |
| for, while, until, done | Repetem instruções |

**Nota de precisão em relação ao slide:** o comando file normalmente **identifica o tipo de um arquivo**, não abre o arquivo para edição. A referência a subStr não é um comando Bash padrão; o Bash tem formas próprias de extrair trechos de strings. E o operador + apresentado para somar números deve ser interpretado no contexto aritmético $(( ... )).

## 17. Exercício opcional — faça no Debian WSL

Este exercício foi **proposto para praticar**, não é parte de uma execução já confirmada.

**Passo 1 — Criar uma pasta para testes:**

~~~bash
mkdir -p ~/treino-scripts
cd ~/treino-scripts
~~~

**Passo 2 — Abrir um script novo:**

~~~bash
nano apresentacao.sh
~~~

**Passo 3 — Digitar no arquivo:**

~~~bash
#!/bin/bash
# Pede um nome e apresenta uma contagem

echo "Qual é seu nome?"
read -r nome
echo "Olá, $nome!"

if [ -n "$nome" ]; then
    echo "Nome informado"
else
    echo "Nenhum nome informado"
fi

for numero in 1 2 3; do
    echo "Contagem: $numero"
done
~~~

**Passo 4 — Salvar no nano:** Ctrl+O, Enter, Ctrl+X.

**Passo 5 — Executar:**

~~~bash
chmod u+x apresentacao.sh
./apresentacao.sh
~~~

**Resultado esperado:** pergunta seu nome, mostra uma mensagem e imprime Contagem: 1, 2 e 3.

Os comandos não exigem sudo nem removem arquivos.

## 18. Perguntas de revisão (estilo prova)

1. O que é um script Bash?
2. Qual é a função do #!/bin/bash?
3. Como executar um script localizado na pasta atual?
4. O que significa chmod 744?
5. Para que serve read?
6. O que representam $1 e $2?
7. O que faz $(( $1 + $2 ))?
8. Quais estruturas permitem executar comandos dependendo de uma condição?
9. Qual operador significa maior que? E menor que?
10. O que significa um código de saída 0?
11. Qual loop repete enquanto uma condição é verdadeira?
12. Qual loop repete até uma condição ficar verdadeira?
13. Qual a diferença entre break e continue?
14. Qual variável especial indica o status de saída do último comando?
15. Qual comando permite passar uma saída ao texto de outro comando?
16. No exemplo until com contador de 1 e condição -gt 10, qual é o valor do contador ao terminar?

**Gabarito:** 1) Arquivo de comandos para automação. 2) Define o interpretador para execução direta. 3) ./script.sh (com permissão) ou bash script.sh. 4) Dono rwx, grupo r--, outros r--. 5) Recebe entrada do usuário. 6) Primeiro e segundo argumentos. 7) Soma os argumentos como números. 8) if, elif, else. 9) -gt e -lt. 10) Sucesso. 11) while. 12) until. 13) break encerra o loop; continue pula a iteração atual. 14) $?. 15) Substituição de comandos $(...). 16) 11.

## 19. Resumo para memorizar

| Preciso... | Uso... |
| --- | --- |
| Criar automação | Script .sh |
| Indicar interpretador | #!/bin/bash |
| Documentar | # comentário |
| Dar permissão de execução | chmod u+x script.sh |
| Executar script local | ./script.sh |
| Mostrar texto | echo |
| Receber texto do usuário | read |
| Guardar valor | nome="Ana" |
| Acessar argumento | $1, $2 |
| Somar | $(( a + b )) |
| Comparar números | -eq, -ne, -gt, -ge, -lt, -le |
| Criar decisões | if / elif / else / fi |
| Repetir lista | for |
| Repetir enquanto verdadeiro | while |
| Repetir até ficar verdadeiro | until |
| Sair do loop | break |
| Pular iteração atual | continue |
| Encerrar script | exit |
| Ver status anterior | echo $? |
| Reutilizar saída de comando | $(comando) |

## Materiais relacionados

- [Material 06 — Como trabalhar com comandos](06-como-trabalhar-com-comandos.md).
- [Material 07 — O shell Bash](07-o-shell-bash.md).
- [Lab 249 — Shell Bash](../../laboratorios/249-shell-bash/README.md).

**Fonte:** slides e anotações da aula “Scripts de shell Bash — Princípios básicos do Linux” compartilhados em 01/12/2026. Notas técnicas e exemplos complementares foram distinguidos do material original. Não foram executados novos comandos em contas AWS para elaborar este guia.
