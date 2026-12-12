# 277-SF-Lab — Endurecimento de sistemas

Laboratório prático da Escola da Nuvem, realizado no Vocareum em 11/12/2026.

## Objetivo

Aplicar atualizações de segurança de forma centralizada em seis instâncias EC2 e verificar sua conformidade com as linhas de base de patches, praticando o endurecimento de sistemas (system hardening).

## Ambiente e serviços

- Amazon EC2: três instâncias Amazon Linux 2 e três Windows Server 2019.
- AWS Systems Manager: Fleet Manager, Patch Manager, State Manager e Run Command.
- IAM Role e SSM Agent: gerenciamento remoto dos nós.
- Patch baseline: regras de aprovação de patches.
- Patch group: associação dos servidores às respectivas baselines.

## 1. Atualização dos servidores Linux

No Systems Manager > Fleet Manager, conferi os seis nós gerenciados e a função IAM da instância Linux-1. No Patch Manager, selecionei **Patch now** e configurei:

| Campo | Valor |
| --- | --- |
| Operação | Scan and install |
| Reinicialização | Reboot if needed |
| Destino | Somente instâncias especificadas por tag |
| Chave da tag | `Patch Group` |
| Valor | `LinuxProd` |
| Baseline prevista no roteiro | `AWS-AmazonLinux2DefaultPatchBaseline` |

Acompanhei a associação AWS-PatchNowAssociation até o status Success, com três instâncias processadas com sucesso.

## 2. Baseline personalizada do Windows

No Patch Manager > Patch baselines, criei a baseline:

- Nome: `WindowsServerSecurityUpdates`
- Descrição: `Windows security baseline patch`
- Sistema operacional: Windows
- Baseline padrão: não

| Regra | Produto | Classificação | Severidade | Aprovação automática | Severidade de conformidade |
| --- | --- | --- | --- | --- | --- |
| 1 | WindowsServer2019 | SecurityUpdates | Critical | 3 dias | Critical |
| 2 | WindowsServer2019 | SecurityUpdates | Important | 3 dias | High |

A aprovação automática após três dias torna o patch elegível conforme as regras; não agenda a instalação por si só.

Em Actions > Modify patch groups, associei a baseline ao grupo `WindowsProd`.

## 3. Tags e aplicação dos patches Windows

No EC2, adicionei a tag `Patch Group=WindowsProd` nas instâncias Windows-1, Windows-2 e Windows-3, mantendo as tags existentes. Executei Patch now com Scan and install, Reboot if needed e destino restrito a esse grupo.

Acessei o ID da execução no State Manager, abri a saída de uma instância no Run Command e consultei o documento de execução de patches. A etapa PatchWindows da Windows-2 retornou código 0 e o log confirmou `PatchGroup: WindowsProd` e a associação à baseline personalizada.

O Run Command foi acionado pelo Systems Manager; não foi necessário executar comandos SSH ou RDP manualmente.

## 4. Conformidade e resultado

| Evidência observada | Resultado |
| --- | --- |
| Operação Linux | 3 de 3 instâncias com sucesso |
| Painel de conformidade | 100% |
| Instâncias em conformidade | 6 de 6 |
| Patches ausentes / com falha | 0 nós |
| Reinicializações pendentes | 0 nós |
| Instâncias que relataram conformidade | 100% |
| Envio no Vocareum | Concluído, conforme relatado |

Na conferência individual da Windows-3, o painel indicou 26 atualizações contabilizadas como instaladas e nenhuma necessária ou com erro. A nota do Vocareum não foi informada; o percentual acima corresponde à conformidade técnica, não à nota.

## Troubleshooting

Ao selecionar Create patch policy em vez de Create patch baseline, a interface apresentou uma negativa explícita de SCP para `ssm-quicksetup:ListQuickSetupTypes`.

Solução: retornei ao Patch Manager, abri a aba Patch baselines e criei a baseline personalizada no local correto. Não alterei permissões do laboratório.

## Aprendizados

- Aplicar patches em grupos reduz trabalho manual e permite acompanhamento centralizado.
- Baselines definem quais atualizações são aprovadas; tags ajudam a direcionar a operação.
- A atualização pode reiniciar servidores: em produção, é necessário planejar janelas de manutenção, testes e recuperação.
- Conformidade com uma baseline não significa ausência de todas as vulnerabilidades.

As evidências foram registradas a partir das telas e dos resultados da execução; identificadores de conta, instâncias e associações foram omitidos. As capturas originais não estão anexadas.
