# 278-SF-Lab — Proteção de dados usando criptografia

Laboratório prático da Escola da Nuvem, realizado no Vocareum em 11/12/2026 (horário de Brasília).

## Objetivo

Criar uma chave simétrica no AWS KMS, configurar um servidor Linux e usar a AWS Encryption CLI para criptografar um arquivo e recuperar o conteúdo original.

## Serviços e conceitos

| Recurso | Função |
| --- | --- |
| AWS KMS | Gerenciamento de chaves criptográficas |
| Amazon EC2 | File Server Linux |
| IAM / key policy | Permissões administrativas e de uso da chave |
| Session Manager | Acesso remoto sem abrir SSH |
| AWS CLI | Autenticação e interação com a AWS |
| AWS Encryption CLI | Criptografia e descriptografia de arquivos |
| Python e pip | Ambiente e instalação da ferramenta |

## 1. Criação da chave KMS

No KMS, criei uma chave gerenciada pelo cliente com as seguintes configurações:

- Tipo: simétrica.
- Uso: criptografar e descriptografar.
- Alias: `MyKMSKey`.
- Descrição: `Key used to encrypt and decrypt data files.`
- Administrador e usuário da chave: função IAM `voclabs`, conforme o roteiro.
- Política de chave gerada pelo console, sem alterações manuais.

Copiei o ARN da chave para uso posterior. O identificador real foi omitido neste registro.

## 2. Configuração do File Server

No EC2, selecionei File Server > Connect > Session Manager. Não alterei o Security Group nem utilizei chave SSH.

```bash
cd ~
pwd
aws configure
```

Configurei inicialmente os valores temporários 1 para access key e secret key, a região us-west-2 e mantive o formato de saída padrão. Em seguida, obtive as credenciais temporárias do Vocareum em AWS Details > AWS CLI e substituí os valores no arquivo:

```bash
vi ~/.aws/credentials
```

No editor vi, usei dd para remover linhas, i para inserir o bloco de credenciais e Esc seguido de :wq para salvar e sair. O arquivo continha o perfil default, access key, secret key e session token. Nenhum valor real é publicado.

## 3. Ajuste de compatibilidade orientado pelo professor

Antes do passo 28, o professor solicitou os seguintes comandos:

```bash
pip3.14 uninstall -y aws-encryption-sdk-cli
sudo dnf install -y python3.13 python3.13-pip
pip3.13 install --user aws-encryption-sdk-cli "setuptools<82"
alias python3=python3.13
alias pip3=pip3.13
```

O primeiro comando retornou `sh: pip3.14: command not found`. Pulei apenas a desinstalação e concluí a instalação do Python 3.13 e da Encryption CLI. A causa exata da incompatibilidade mencionada na aula não foi confirmada.

Validações:

```bash
python3 --version
pip3 --version
aws sts get-caller-identity
export PATH=$PATH:/home/ssm-user/.local/bin
aws-encryption-cli --version
```

| Componente | Resultado observado |
| --- | --- |
| Python | 3.13.18 |
| pip | 24.2 (Python 3.13) |
| AWS Encryption SDK CLI | 4.3.0 |
| AWS Encryption SDK | 3.3.1 |
| Setuptools | 81.0.0 |
| Autenticação AWS | Sucesso, conforme relatado |

O aviso de que ~/.local/bin não estava no PATH foi tratado com export. Não repeti a instalação com as versões antigas do roteiro para preservar o ajuste do professor. A validação com STS substituiu a exibição do arquivo de credenciais com cat, evitando expor segredos.

## 4. Preparação dos arquivos

```bash
cd ~
touch ~/secret1.txt ~/secret2.txt ~/secret3.txt
echo 'TOP SECRET 1!!!' > ~/secret1.txt
cat ~/secret1.txt
mkdir -p ~/output
```

Saída observada do cat:

```text
TOP SECRET 1!!!
```

Armazenei o ARN em uma variável de shell (valor ilustrativo abaixo; substituir pelo ARN da própria chave):

```bash
keyArn="arn:aws:kms:us-west-2:ACCOUNT_ID:key/KEY_ID"
echo "$keyArn"
```

O diretório output e os parâmetros em inglês foram utilizados para corrigir a tradução automática do roteiro. PATH, aliases e keyArn são configurações da sessão atual.

## 5. Criptografia

```bash
aws-encryption-cli --encrypt \
    --input ~/secret1.txt \
    --wrapping-keys key=$keyArn \
    --metadata-output ~/metadata \
    --encryption-context purpose=test \
    --commitment-policy require-encrypt-require-decrypt \
    --output ~/output/.
echo $?
```

Resultado observado: código de retorno 0.

```bash
ls ~/output
cd ~/output
cat secret1.txt.encrypted
```

O arquivo `secret1.txt.encrypted` foi criado. A leitura mostrou dados binários ilegíveis, com alguns metadados visíveis, como o contexto purpose=test. A saída binária completa e o ARN real foram omitidos.

A Encryption CLI realiza criptografia de envelope: a chave de dados protege o conteúdo do arquivo, enquanto a chave KMS protege a chave de dados. O arquivo original não é apagado pela operação.

## 6. Descriptografia

```bash
aws-encryption-cli --decrypt \
    --input ~/output/secret1.txt.encrypted \
    --wrapping-keys key=$keyArn \
    --commitment-policy require-encrypt-require-decrypt \
    --encryption-context purpose=test \
    --metadata-output ~/metadata \
    --max-encrypted-data-keys 1 \
    --buffer \
    --output ~/output/.
echo $?
ls ~/output
cat ~/output/secret1.txt.encrypted.decrypted
```

Resultados observados:

```text
0
secret1.txt.encrypted  secret1.txt.encrypted.decrypted
TOP SECRET 1!!!
```

O parâmetro --buffer retém os dados até a conclusão da verificação da mensagem. A política require-encrypt-require-decrypt exige key commitment.

## Troubleshooting

| Ocorrência | Solução ou interpretação |
| --- | --- |
| pip3.14: command not found | Desinstalação ignorada; instalação com Python 3.13 concluída |
| Aviso sobre ~/.local/bin | Diretório incluído no PATH |
| Executar $keyArn sozinho retornou No such file or directory | O shell tentou executar o ARN como comando; echo $keyArn confirmou a variável |
| Digitar os nomes dos arquivos retornou command not found | Os nomes eram a saída de ls, não comandos; cat com o caminho correto recuperou o texto |

## Resultado e aprendizados

- Chave KMS criada e permissões configuradas.
- Criptografia e descriptografia retornaram código 0.
- Conteúdo fictício original recuperado com sucesso.
- Laboratório finalizado conforme relatado; nota do Vocareum não informada.
- A comparação adicional com diff foi sugerida, mas sua execução não foi confirmada.

Pratiquei criptografia simétrica, criptografia de envelope, permissões IAM, gerenciamento de pacotes Python, variáveis de shell e troubleshooting Linux.

Em produção, não armazenar credenciais em texto aberto sem necessidade, preferir funções IAM e credenciais temporárias, restringir permissões da chave e proteger também os arquivos originais. Contextos de criptografia não devem conter dados confidenciais.

As evidências deste registro são saídas de terminal e resultados observados durante a execução. Capturas originais, credenciais, IDs de conta e ARNs reais não foram publicados.
