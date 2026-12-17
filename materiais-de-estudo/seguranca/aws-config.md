# AWS Config — Configuração, conformidade e governança

**Estudo:** 17/12/2026 | Escola da Nuvem — AWS re/Start

## 1. O que é

O AWS Config é um serviço gerenciado que registra e avalia configurações dos recursos AWS suportados. Ele ajuda a manter inventários, acompanhar alterações, investigar falhas e verificar se os recursos respeitam políticas internas.

**CloudTrail responde quem fez a alteração; AWS Config responde como o recurso estava configurado e se está em conformidade.**

## 2. Recursos principais

- Inventário de recursos e descoberta de recursos criados ou excluídos.
- Histórico detalhado de configurações e relações entre recursos.
- Avaliação das configurações em comparação com regras desejadas.
- Notificações de mudanças de configuração e conformidade, quando configuradas.
- Evidências para análise de segurança, auditoria e troubleshooting.

## 3. Como funciona

```text
Alteração em um recurso AWS
          ↓
Gravador de configuração (recorder)
          ↓
Item de configuração + histórico → S3 (canal de entrega configurado)
          ↓
Avaliação das regras → COMPLIANT / NON_COMPLIANT
          ↓
Painel, APIs e notificações SNS (quando configurado)
```

Um item de configuração (CI) representa o estado registrado do recurso e pode incluir metadados, atributos, relações com outros recursos e detalhes da configuração. O AWS Config pode registrar continuamente alterações ou usar frequência diária para tipos de recursos compatíveis; o registro e a avaliação não devem ser entendidos como bloqueio instantâneo de uma ação. O histórico é entregue periodicamente ao S3 quando um canal de entrega está configurado.

O Config precisa de permissões IAM para descobrir e registrar recursos e entregar informações aos destinos previstos. É possível usar a função vinculada ao serviço ou permissões apropriadas conforme a configuração. Proteja o bucket de histórico e seus dados em repouso.

## 4. Regras do AWS Config

| Tipo | Funcionamento |
| --- | --- |
| Gerenciadas | Regras prontas disponibilizadas pela AWS, com parâmetros conforme a regra. |
| Personalizadas com AWS Lambda | Código próprio que retorna a avaliação de conformidade. |
| Personalizadas com Guard | Política declarativa usando AWS CloudFormation Guard, alternativa atual para determinadas avaliações. |

As avaliações podem ser disparadas por mudanças de configuração, periodicamente ou conforme as opções de avaliação suportadas pela regra. Podem ser direcionadas a tipos de recursos, IDs ou tags conforme a regra e seu escopo.

### Exemplos de critérios de conformidade

- Volumes do Amazon EBS devem estar criptografados.
- Instâncias EC2 devem usar AMIs aprovadas.
- Endereços Elastic IP devem estar associados quando exigido.
- Instâncias EC2 devem ter as tags obrigatórias.

Se uma regra for violada, o recurso pode aparecer como `NON_COMPLIANT`. O Config não corrige automaticamente por padrão; ações de remediação podem ser configuradas separadamente, por exemplo com Systems Manager Automation.

## 5. Exemplo prático (hipotético)

Uma equipe tem centenas de instâncias EC2. A política interna exige criptografia nos volumes EBS.

1. O AWS Config mantém o inventário e registra as configurações dos volumes.
2. Uma regra avalia se a criptografia está habilitada.
3. Um volume não criptografado aparece como não conforme.
4. A equipe recebe uma notificação (se configurada), analisa o histórico e planeja a remediação.
5. Após a correção, uma nova avaliação permite verificar a conformidade.

## 6. Não confunda os serviços

| Serviço | Pergunta que responde |
| --- | --- |
| CloudTrail | Quem fez determinada ação e quando? |
| AWS Config | Como o recurso está configurado e atende às regras? |
| CloudWatch | Como o serviço está operando? Quais métricas, logs e alarmes existem? |
| GuardDuty | Há sinais de atividade potencialmente maliciosa? |
| AWS Network Firewall | O tráfego de rede deve ser permitido ou bloqueado conforme as regras? |

## 7. Revisão para a prova

| Pergunta | Resposta |
| --- | --- |
| Quais dois recursos do Config aparecem no quiz? | Notificações de alteração de configuração e recuperação do inventário. |
| Qual ferramenta permite escrever regras personalizadas com código? | AWS Lambda (o quiz usa esta alternativa; atualmente também há regras Guard). |
| Quais integrações aparecem no fluxo do exercício? | S3 para entrega de histórico e SNS para notificações, quando configurados. |
| Config corrige automaticamente qualquer configuração que viole uma regra? | Não; a remediação deve ser configurada. |
| Qual serviço ajuda a descobrir o responsável por uma alteração? | CloudTrail. |

## 8. Referências oficiais

- [Como o AWS Config funciona](https://docs.aws.amazon.com/config/latest/developerguide/how-does-config-work.html)
- [Configuração do gravador e frequência](https://docs.aws.amazon.com/config/latest/developerguide/1-click-setup.html)
- [Regras do AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_add-rules.html)
- [Regras personalizadas](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_develop-rules.html)

[Voltar ao índice](../../README.md)
