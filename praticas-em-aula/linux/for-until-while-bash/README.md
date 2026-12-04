# Prática em aula — Scripts Bash com for, until e while

**Curso:** AWS / Escola da Nuvem — Princípios básicos do Linux  
**Contexto:** exercícios realizados com o professor em uma instância EC2 Linux, compartilhados após o Lab 251  
**Assunto:** criar diretórios com for e simular o carregamento de uma bateria com until e while

Este registro preserva os **códigos e comandos fornecidos na conversa**. Não há saídas completas de execução para os três scripts; portanto, as simulações apresentadas abaixo são **resultados esperados a partir da leitura do código**, e não logs de execução confirmados.

## 1. Preparar a pasta de scripts na EC2

Os comandos enviados foram:

~~~bash
pwd
mkdir scripts
cd scripts/
pwd
nano lista.sh
~~~

**Saídas de pwd compartilhadas:**

~~~text
/home/ec2-user
/home/ec2-user/scripts
~~~

- mkdir scripts cria o diretório scripts.
- cd scripts/ entra na pasta criada.
- nano lista.sh abre o editor para criar/alterar lista.sh.

## 2. Script lista.sh — Repetição com for

### Código feito em aula

~~~bash
#!/bin/bash

for aluno in Alexandro João Cinthia Erick Natasha
do
    mkdir "$aluno"
    echo "Diretorio criado para: $aluno"
done

echo "Total de Pastas: $(ls | wc -l)"
~~~

### O que o código faz?

- for aluno in ... percorre os cinco nomes, um por vez.
- A cada repetição, a variável aluno recebe um nome diferente.
- mkdir "$aluno" tenta criar uma pasta com aquele nome.
- echo mostra qual nome foi processado.
- done finaliza o loop.
- $(ls | wc -l) executa ls e conta as linhas retornadas pelo comando.

### Resultado esperado em pasta inicialmente vazia

~~~text
Diretorio criado para: Alexandro
Diretorio criado para: João
Diretorio criado para: Cinthia
Diretorio criado para: Erick
Diretorio criado para: Natasha
Total de Pastas: 5
~~~

**Observações importantes:**
- O total 5 vale **apenas se a pasta não tiver outros arquivos ou pastas visíveis**. No exemplo com lista.sh salvo na mesma pasta, o resultado de ls | wc -l tende a ser **6** (cinco pastas e o arquivo lista.sh).
- ls | wc -l conta itens listados, **não apenas diretórios**. Para contar somente pastas de primeiro nível, um exemplo alternativo seria find . -mindepth 1 -maxdepth 1 -type d | wc -l.
- Se as pastas já existirem, mkdir produzirá avisos de File exists, mas o echo original ainda imprimirá “Diretorio criado”, independentemente de sucesso.
- A correção feita durante os estudos foi usar wc -l (letra L minúscula), e não wc -1 (algarismo um).

### Uma pequena melhoria opcional (não é o código original)

~~~bash
for aluno in Alexandro João Cinthia Erick Natasha
do
    if mkdir -p "$aluno"; then
        echo "Diretório disponível: $aluno"
    else
        echo "Não foi possível preparar: $aluno"
    fi
done
~~~

mkdir -p evita erro quando a pasta já existe, mas a mensagem foi alterada para **diretório disponível**, pois pode já ter sido criado antes.

## 3. Script bateria.sh — Repetição com until

### Código fornecido pela usuária (mantido como na aula)

~~~bash
#!/bin/bash

carga=10
until [ $carga -ge 100 ]
do
        echo "Carregando... $carga%"
        carga=$((carga + 20))
        sleep 2
done
echo "Bateria complesta $carga%"
~~~

### Explicação simples

- carga=10 começa a simulação com 10%.
- until [ $carga -ge 100 ] significa **repetir ATÉ a carga ser maior ou igual a 100**.
- echo mostra a porcentagem.
- carga=$((carga + 20)) aumenta 20 pontos percentuais a cada volta.
- sleep 2 espera 2 segundos entre as repetições.
- done fecha o loop.

### Saída esperada do código original

~~~text
Carregando... 10%
Carregando... 30%
Carregando... 50%
Carregando... 70%
Carregando... 90%
Bateria complesta 110%
~~~

**Por que termina em 110%?** A contagem começa em 10 e soma 20: 10 → 30 → 50 → 70 → 90 → **110**. Só ao chegar em 110 a condição maior ou igual a 100 passa a ser verdadeira e o loop termina. O script é uma simulação; uma bateria real não deveria mostrar 110%.

A palavra complesta também contém um erro de digitação no exemplo original. Para uma mensagem de saída melhor, pode-se alterar para “Bateria completa”.

### Melhoria opcional: limitar a carga a 100%

**Esta é uma versão adicional, não a transcrição da aula:**

~~~bash
#!/bin/bash

carga=10
until [ "$carga" -ge 100 ]
do
    echo "Carregando... $carga%"
    carga=$((carga + 20))

    if [ "$carga" -gt 100 ]; then
        carga=100
    fi

    sleep 2
done
echo "Bateria completa $carga%"
~~~

Esse ajuste impede que o texto final mostre 110%.

## 4. Script com while — Outra simulação de bateria

### Código fornecido pela usuária (mantido como na aula)

~~~bash
#!/bin/bash

carga=0
while [ $carga -lt 100 ]
do
        echo "Carregando... $carga%"
        carga=$((carga + 20))
        sleep 1
done
echo "Bateria complesta $carga%"
~~~

### Explicação simples

- carga=0 começa em 0%.
- while [ $carga -lt 100 ] significa **repetir ENQUANTO a carga for menor que 100**.
- A cada ciclo, echo imprime a porcentagem atual.
- carga=$((carga + 20)) soma 20 pontos percentuais.
- sleep 1 espera um segundo.
- Quando carga chega a 100, o teste deixa de ser verdadeiro, e o loop termina.

### Saída esperada a partir do código

~~~text
Carregando... 0%
Carregando... 20%
Carregando... 40%
Carregando... 60%
Carregando... 80%
Bateria complesta 100%
~~~

**Nota:** o arquivo exato para esta última versão não foi especificado no texto enviado. O comando de abertura fornecido foi nano bateria.sh para o exemplo until. Se quiser guardar os dois scripts separadamente, uma sugestão é usar bateria_until.sh e bateria_while.sh.

## 5. Comparação entre for, until e while

| Estrutura | Quando usar? | Exemplo desta aula |
| --- | --- | --- |
| for | Quando você tem uma sequência de valores/nomes | Criar as pastas dos alunos |
| until | Repetir até a condição se tornar verdadeira | Parar quando a carga for maior ou igual a 100 |
| while | Repetir enquanto a condição é verdadeira | Continuar enquanto a carga for menor que 100 |

**Memorização rápida:**
- for = **para cada item, faça**.
- while = **enquanto for verdade, continue**.
- until = **até ser verdade, continue**.

Embora while e until possam resolver problemas semelhantes, os testes têm sentidos diferentes.

## 6. Revisão dos símbolos usados

| Símbolo/comando | Significado |
| --- | --- |
| $aluno | Recupera o nome atual do loop |
| "$aluno" | Protege o nome ao passá-lo como argumento ao mkdir |
| -ge | Maior ou igual a |
| -lt | Menor que |
| $((carga + 20)) | Soma 20 ao valor da variável |
| sleep 2 | Aguarda 2 segundos |
| sleep 1 | Aguarda 1 segundo |
| wc -l | Conta linhas |
| pipe (barra vertical) | Envia a saída de ls como entrada para wc |
| done | Termina a estrutura de repetição |

## 7. Exercício de revisão

1. No script de alunos, quantas vezes o corpo do for é executado?
2. O comando ls | wc -l conta exclusivamente pastas?
3. Qual é a diferença entre -ge e -lt?
4. No until, por que a carga passa de 100?
5. O que sleep 2 faz?
6. No exemplo while, qual é a última carga impressa dentro do loop?
7. Qual a diferença de ideia entre while e until?

**Gabarito:** 1) Cinco vezes. 2) Não, conta as entradas listadas, uma por linha no caso simples. 3) Maior ou igual vs. menor que. 4) Inicia em 10 e incrementa 20 até atingir 110. 5) Aguarda dois segundos. 6) 80%. 7) while repete enquanto verdadeiro, until repete até verdadeiro.

## 8. Relacionamento com os demais estudos

- [Material 08 — Scripts de Shell Bash](../../../materiais-de-estudo/linux/08-scripts-de-shell-bash.md) — explica variáveis, condições, loops e outros comandos.
- [Lab 251 — Scripts de Shell Bash](../../../laboratorios/251-scripts-de-shell-bash/README.md) — automação do backup da pasta CompanyA.
- [Lab 249 — Shell Bash](../../../laboratorios/249-shell-bash/README.md) — alias e PATH.

**Fonte:** códigos e histórico enviados pela usuária relativos à prática feita em aula com o professor. Os trechos “Resultado esperado” são simulações baseadas no código, não registros de saída do terminal. Os ajustes opcionais foram claramente separados das versões originais. Não foram executados novos comandos de EC2 para preparar este documento.
