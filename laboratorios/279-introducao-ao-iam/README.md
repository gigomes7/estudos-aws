# 279 — Lab: Introdução ao gerenciamento de identidade e acesso (IAM)

Laboratório prático da Escola da Nuvem, realizado no Vocareum em 15/12/2026 (horário de Brasília).

## Objetivo

Explorar o AWS Identity and Access Management (IAM), associar usuários a grupos com permissões diferentes e validar na prática quais ações cada usuário pode executar no Amazon S3 e no Amazon EC2.

## Serviços e conceitos

| Recurso | Função |
| --- | --- |
| AWS IAM | Gerenciamento de identidades e permissões |
| Usuários do IAM | Identidades com credenciais próprias |
| Grupos do IAM | Reunião de usuários com permissões em comum |
| Políticas do IAM | Documentos JSON que definem ações permitidas ou negadas |
| Amazon S3 | Armazenamento de objetos |
| Amazon EC2 | Instâncias de servidores virtuais |
| SCP (Service Control Policy) | Limites de permissões aplicados pela organização |
| MFA | Fator adicional de autenticação |

## 1. Configuração da política de senha

No console do IAM, acessei **Configurações > Política de senha > Editar**. Substituí a configuração padrão pela política personalizada solicitada no laboratório.

| Configuração | Valor |
| --- | --- |
| Tamanho mínimo | 10 caracteres |
| Letras maiúsculas e minúsculas | Obrigatórias |
| Números e caracteres especiais | Obrigatórios |
| Expiração de senha | 90 dias |
| Usuário pode alterar a própria senha | Sim |
| Impedir reutilização | Últimas 5 senhas |
| Exigir redefinição pelo administrador após expiração | Não |

Salvei as alterações. Estes valores fazem parte do exercício; uma política para produção deve seguir os requisitos de segurança da organização.

## 2. Inspeção dos usuários

Em **IAM > Usuários do IAM**, encontrei três usuários já criados: `user-1`, `user-2` e `user-3`. Nenhum pertencia inicialmente a um grupo.

No `user-1`, confirmei que não havia políticas de permissões anexadas nem associação a grupos. O acesso ao console já estava habilitado, sem MFA e sem chave de acesso criada. Não criei novas credenciais nem alterei a configuração de MFA.

A existência de um usuário autenticado não significa que ele esteja autorizado a acessar os recursos da conta.

## 3. Inspeção dos grupos e políticas

Os três grupos já estavam disponíveis em **IAM > Grupos de usuários do IAM**.

| Grupo | Política | Tipo |
| --- | --- | --- |
| EC2-Support | AmazonEC2ReadOnlyAccess | Gerenciada pela AWS |
| S3-Support | AmazonS3ReadOnlyAccess | Gerenciada pela AWS |
| EC2-Admin | EC2-Admin-Policy | Em linha (inline) |

### EC2-Support

O grupo permite consultar informações do EC2 e de serviços relacionados, sem conceder ações de iniciar, interromper ou excluir instâncias. A política visualizada no laboratório era:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:Describe*",
                "ec2:GetSecurityGroupsForVpc"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "elasticloadbalancing:Describe*",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "cloudwatch:ListMetrics",
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:Describe*"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "autoscaling:Describe*",
            "Resource": "*"
        }
    ]
}
```

### S3-Support

Permite ações de leitura e listagem do S3, mas não concede permissão de escrita ou exclusão de objetos. A política visualizada era:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*",
                "s3:Describe*",
                "s3-object-lambda:Get*",
                "s3-object-lambda:List*"
            ],
            "Resource": "*"
        }
    ]
}
```

### EC2-Admin

A política em linha concede apenas as ações especificadas de consulta, início e interrupção de instâncias. Apesar do nome do grupo, ela não concede administração irrestrita do EC2.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "ec2:Describe*",
                "ec2:StartInstances",
                "ec2:StopInstances"
            ],
            "Resource": [
                "*"
            ],
            "Effect": "Allow"
        }
    ]
}
```

Os documentos acima registram as políticas observadas durante o laboratório. Não alterei nenhuma delas. O curinga `*` pode representar várias ações ou recursos; em produção, o escopo deve ser restrito sempre que possível.

## 4. Associação dos usuários aos grupos

Em cada grupo, abri a aba **Usuários > Adicionar usuários**, selecionei o usuário correspondente e confirmei a associação.

| Usuário | Grupo | Responsabilidade no exercício |
| --- | --- | --- |
| user-1 | S3-Support | Suporte de armazenamento, com leitura do S3 |
| user-2 | EC2-Support | Suporte de servidores, com leitura do EC2 |
| user-3 | EC2-Admin | Consulta, início e interrupção de instâncias EC2 |

Os usuários passaram a receber as permissões dos respectivos grupos, sem necessidade de anexar a mesma política diretamente a cada um.

## 5. Teste de acesso com user-1

Utilizei o link de login do console para usuários do IAM em uma janela privativa, mantendo a sessão principal de gerenciamento separada. Entrei com as credenciais fornecidas pelo laboratório.

- Acessei o Amazon S3 e abri o bucket do exercício.
- A aba **Objetos** mostrou 0 objetos. A listagem foi bem-sucedida; não havia objeto para testar download.
- No Amazon EC2, na região Oregon (`us-west-2`), a listagem de instâncias falhou com erro HTTP 403.

Trecho relevante da mensagem:

```text
ec2:DescribeInstances
no identity-based policy allows the ec2:DescribeInstances action
```

Resultado esperado: o usuário do grupo S3-Support não possui permissão para consultar instâncias EC2.

## 6. Teste de acesso com user-2

Ao entrar com o segundo usuário, o console inicialmente abriu na região Ohio (`us-east-2`). A solicitação de listagem do EC2 falhou com HTTP 403, desta vez por uma negação explícita em uma SCP.

Mudei a região para **Estados Unidos (Oregon) — us-west-2**, sem alterar políticas. A instância **Web Server**, do tipo `t2.micro`, foi exibida em execução, na zona `us-west-2a`, com 2/2 verificações de status aprovadas.

Validei duas tentativas de ações administrativas:

| Ação | Resultado |
| --- | --- |
| Encerrar (excluir) instância — `ec2:TerminateInstances` | Negada |
| Interromper instância — `ec2:StopInstances` | Negada |

A primeira tentativa ocorreu ao selecionar a opção de encerramento por engano. Corrigi a seleção e testei a interrupção. Nenhuma das ações alterou a instância, que continuou em execução.

Também acessei o Amazon S3. O console exibiu:

```text
Você não tem permissões para listar buckets
s3:ListAllMyBuckets
```

Resultado esperado: EC2-Support consegue consultar instâncias, mas não pode interrompê-las, excluí-las nem listar os buckets do S3.

## 7. Teste de acesso com user-3

Entrei com o terceiro usuário, selecionei a região Oregon, acessei **EC2 > Instâncias** e selecionei a instância Web Server.

Em **Estado da instância > Interromper instância**, confirmei a interrupção.

Evidência observada no console, com identificadores omitidos:

```text
Interrupção iniciada com êxito
Executando → Interrompendo → Interrompido
```

A instância foi interrompida com sucesso. A ação de iniciar é prevista pela política, mas não foi testada. A instância permaneceu interrompida ao término do exercício.

## 8. Matriz de validação

| Ação | user-1 (S3-Support) | user-2 (EC2-Support) | user-3 (EC2-Admin) |
| --- | --- | --- | --- |
| Listar bucket/objetos no S3 | Permitido — confirmado | Negado — confirmado | Não testado; sem permissão na política do grupo |
| Consultar instâncias EC2 em Oregon | Negado — confirmado | Permitido — confirmado | Permitido — confirmado |
| Interromper instância EC2 | Não testado; sem permissão na política do grupo | Negado — confirmado | Permitido — confirmado |
| Iniciar instância EC2 | Não testado | Não testado | Permitido pela política; não testado |
| Encerrar (excluir) instância EC2 | Não testado | Negado — confirmado | Não testado; sem permissão na política do grupo |

## Troubleshooting

| Ocorrência | Interpretação e solução |
| --- | --- |
| HTTP 403 com user-1 no EC2 | Negação implícita: a política do grupo não autoriza a ação solicitada |
| HTTP 403 com user-2 em Ohio | Negação explícita em uma SCP; a mudança para a região Oregon resolveu a listagem. O conteúdo integral da SCP não foi inspecionado |
| Falha ao interromper ou excluir EC2 com user-2 | Comportamento esperado de uma identidade com acesso de leitura |
| Falha ao listar buckets com user-2 | A política EC2-Support não concede a ação do S3 |

Aprendi a distinguir **interromper** (parar temporariamente) de **encerrar** (excluir a instância). Também observei que simplesmente encontrar um botão disponível no console não significa possuir autorização para executar a ação.

## Resultado e aprendizados

- Política de senha personalizada salva.
- Três usuários associados aos respectivos grupos.
- Permissões de leitura e ações administrativas validadas com usuários diferentes.
- Negação implícita e negação explícita identificadas na prática.
- Instância Web Server interrompida com sucesso pelo usuário autorizado.
- Laboratório enviado e finalizado conforme relatado; nota do Vocareum não informada.

A principal lição foi entender o princípio do **menor privilégio**: conceder apenas as permissões necessárias para cada responsabilidade. Uma negação explícita aplicável prevalece sobre permissões; na ausência de autorização aplicável, a solicitação é negada por padrão.

Para ambientes de produção, é importante avaliar o uso de identidades federadas e credenciais temporárias, habilitar MFA e restringir o acesso aos recursos necessários. As evidências foram registradas em texto, sem publicar capturas originais, credenciais, IDs de conta, identificadores de recursos ou IPs.