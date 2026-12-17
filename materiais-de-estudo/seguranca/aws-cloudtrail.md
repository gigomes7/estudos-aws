# AWS CloudTrail — Auditoria e registro de atividades

**Estudo:** 17/12/2026 | Escola da Nuvem — AWS re/Start

## 1. O que é

O AWS CloudTrail registra atividades realizadas na conta AWS. É uma ferramenta de auditoria, governança e investigação: ajuda a responder **quem fez o quê, quando, de onde e em qual região**.

Uma ação realizada pelo console, pela AWS CLI ou por um SDK pode gerar um evento registrado pelo CloudTrail. Por exemplo: iniciar uma EC2, alterar uma política IAM ou criar um banco de dados RDS.

> Analogia: o CloudTrail funciona como um histórico de ações administrativas. Em uma investigação, ele permite descobrir qual identidade solicitou determinada alteração.

## 2. Como funciona

```text
Usuário / aplicação → solicitação de API → serviço AWS
                               ↓
                        evento CloudTrail
                               ↓
               histórico de eventos / trilha → S3
                               ↓
                    análise e investigação
```

Um evento pode incluir:

| Campo de exemplo | Informação |
| --- | --- |
| userIdentity | Identidade que fez a solicitação (usuário, função ou serviço) |
| eventTime | Data e horário |
| eventName | Operação executada |
| eventSource | Serviço AWS |
| sourceIPAddress | Origem da solicitação |
| awsRegion | Região do evento |
| requestParameters | Parâmetros da solicitação, quando disponíveis |
| responseElements / errorCode | Resultado ou erro, quando disponível |

Os campos podem variar conforme o serviço e o evento. O CloudTrail não é uma ferramenta de medição de custo da chamada, nem um filtro de conteúdo de rede.

## 3. Tipos de eventos e retenção

- **Eventos de gerenciamento:** operações no plano de controle, como criação e alteração de recursos.
- **Eventos de dados:** operações sobre dados de recursos, como leitura ou gravação de objetos no S3. Exigem configuração apropriada; não estão no histórico padrão.
- **Histórico de eventos:** consulta regional dos últimos **90 dias de eventos de gerenciamento**, disponível por padrão. O material antigo da aula menciona sete dias; essa informação foi atualizada conforme a documentação oficial.
- **Trail (trilha):** entrega os eventos configurados para um bucket S3; permite retenção além do histórico padrão. É possível incluir CloudWatch Logs para alertas e análise, quando configurado.

## 4. Benefícios e boas práticas

- Visibilidade das atividades de usuários, funções e recursos.
- Evidências para auditorias e conformidade.
- Investigação de incidentes e alterações inesperadas.
- Ativar a validação de integridade dos arquivos de log para detectar alteração ou exclusão após a entrega.
- Centralizar logs em um bucket S3 protegido; limitar permissões de leitura, gravação e exclusão.
- Usar uma trilha multi-Region para cobrir regiões habilitadas, em vez de apenas uma.
- Integrar com CloudWatch Logs para monitorar eventos relevantes e criar alarmes quando necessário.

## 5. Exemplo prático (hipotético)

Uma instância EC2 foi interrompida sem aviso. No CloudTrail, procure pelo evento `StopInstances`, confira a região, a identidade, a data/hora e os parâmetros registrados. Isso ajuda a determinar se a ação veio de um usuário autorizado, de uma automação ou de uma identidade que precisa ser investigada.

O CloudTrail fornece evidência da ação; não impede a execução nem corrige automaticamente a configuração.

## 6. Revisão para a prova

| Pergunta | Resposta |
| --- | --- |
| Quais dois benefícios principais foram abordados no quiz? | Visibilidade das atividades e simplificação das auditorias mediante logs. |
| Quais dois dados identificam a origem de uma solicitação? | Identidade responsável e endereço IP de origem, quando disponível. |
| Quais duas práticas recomendadas? | Validar a integridade dos logs e centralizá-los em um bucket S3. |
| Qual serviço registra quem alterou um Security Group? | CloudTrail. |
| Qual serviço mede desempenho, métricas e alarmes? | CloudWatch. |
| Qual serviço avalia a configuração de um recurso em relação a uma política? | AWS Config. |

## 7. Referências oficiais

- [Como o CloudTrail funciona](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html)
- [Histórico de eventos (90 dias)](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [Integridade de arquivos de log](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)
- [Trilha multi-Region](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-multi-region-trails.html)

[Voltar ao índice](../../README.md)
