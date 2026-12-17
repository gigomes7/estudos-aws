# Estudos AWS

Meus registros de estudo e laboratórios práticos na AWS, com explicações simples, passo a passo, resultados e aprendizados.

## Laboratórios

| Laboratório | Conteúdo | Resultado principal |
| --- | --- | --- |
| [01 — First VPC](laboratorios/01-first-vpc/README.md) | VPC, sub-rede pública, Internet Gateway e roteamento | Sub-rede `192.168.1.0/26`: 59 IPv4 utilizáveis |
| [02 — Test VPC manual e EC2](laboratorios/02-test-vpc/README.md) | VPC manual, rotas, NACL, Security Group, Amazon Linux 2023, SSH e ping | Sub-rede `192.168.1.0/28`: 11 IPv4 utilizáveis; ping 4/4 |
| [229 — Criar usuários e grupos no Linux](laboratorios/229-criar-usuarios-grupos-linux/README.md) | Usuários, grupos, permissões, sudo e auditoria de acesso | Grupos conferidos; permissão de escrita e sudo negados conforme esperado |
| [231 — Editar arquivos com Vim e Nano](laboratorios/231-editar-arquivos-vim-nano/README.md) | vimtutor (lições 1–3), edição, salvamento e descarte de alterações | Arquivos `helloworld` e `cloudworld` editados e conferidos |
| [233 — Trabalhar com o sistema de arquivos](laboratorios/233-trabalhar-sistema-arquivos/README.md) | mkdir, touch, cp, mv, rm, rmdir e tree em EC2 Linux | Estrutura CompanyA/HR organizada com 3 subpastas e 6 arquivos |
| [235 — Trabalhar com arquivos no Linux](laboratorios/235-trabalhar-arquivos-linux/README.md) | tar, backup, registro CSV com tee e movimentação de arquivos | Backup criado e movido para IA; data registrada em backups.csv |
| [237 — Gerenciar permissões de arquivos no Linux](laboratorios/237-gerenciar-permissoes-arquivos/README.md) | chown, chmod simbólico e numérico, proprietários e grupos | HR, Finance, Shipping e Sales com propriedades validadas; chmod 764 confirmado |
| [239 — Gerenciar processos no Linux](laboratorios/239-gerenciar-processos-linux/README.md) | SSH, ps, grep, tee, top e agendamento Cron | processes.csv conferido; top com 1 tarefa running; crontab instalado |
| [241 — Gerenciar serviços no Linux](laboratorios/241-gerenciar-servicos-linux/README.md) | Apache/httpd, systemctl, top, stress.sh e CloudWatch | Apache ativo e testado via HTTP; pico de CPU de ~63,69% registrado |
| [243 — Gerenciamento de software no Linux](laboratorios/243-gerenciamento-software-linux/README.md) | YUM, histórico/undo, Python, pip, AWS CLI e EC2 | httpd instalado e revertido; consulta AWS CLI confirmou t3.micro |
| [245 — Gerenciar arquivos de log no Linux](laboratorios/245-gerenciar-arquivos-log-linux/README.md) | less, logs de autenticação, eventos SSH/PAM e lastlog | Leitura de secure confirmada; último login do ec2-user identificado |
| [247 — Trabalhar com comandos no Linux](laboratorios/247-trabalhar-com-comandos-linux/README.md) | tee, sort, pipe, grep, cut e sed | Arquivos criados; filtros e substituições validados; laboratório encerrado |
| [249 — Shell Bash](laboratorios/249-shell-bash/README.md) | alias, tar, execução de scripts e PATH | Backup CompanyA criado; hello.sh executado via PATH; lab encerrado |
| [251 — Scripts de Shell Bash](laboratorios/251-scripts-de-shell-bash/README.md) | Criar backup.sh com data/hora e tar.gz na EC2 | Backup CompanyA criado (386 bytes) e laboratório encerrado |
| [265 — Comandos de solução de problemas de protocolo da Internet](laboratorios/265-comandos-solucao-problemas-protocolo-internet/README.md) | SSH, ping, traceroute, netstat, telnet e curl em EC2 Linux | Ping 5/5, TCP/80 conectado, HTTPS `200 OK` |
| [266 — Solucionar problemas de rede](laboratorios/266-solucionar-problemas-de-rede/README.md) | Diagnóstico do Apache, Security Group, Network ACL, curl e ss | Apache iniciado, porta HTTP liberada e página de teste aberta |
| [276 — Endurecimento da rede: Amazon Inspector](laboratorios/276-endurecimento-da-rede-amazon-inspector/README.md) | Amazon Inspector, Lambda, CVE, pacote requests e validação da remediação | 4 descobertas fechadas; função atualizada; 2/2 funções monitoradas |
| [277 — Endurecimento de sistemas](laboratorios/277-endurecimento-de-sistemas/README.md) | Systems Manager, Patch Manager, baselines, tags e conformidade | 6/6 instâncias em conformidade (100%) |
| [278 — Proteção de dados usando criptografia](laboratorios/278-protecao-de-dados-usando-criptografia/README.md) | AWS KMS, IAM, Session Manager, Python 3.13 e Encryption CLI | Criptografia e descriptografia com código 0; texto original recuperado |
| [279 — Introdução ao gerenciamento de identidade e acesso (IAM)](laboratorios/279-introducao-ao-iam/README.md) | IAM, usuários, grupos, políticas JSON, S3, EC2 e SCP | Permissões validadas para três usuários; instância Web Server interrompida pelo usuário autorizado |
| [280 — Firewall Malware](laboratorios/280-firewall-malware/README.md) | AWS Network Firewall, Session Manager, Suricata, regras stateless/stateful e troubleshooting | Dois downloads de teste sem resposta após correção; arquivos removidos |

As duas VPCs dos laboratórios 01 e 02 usam `192.168.0.0/18`, em exercícios separados. Seus blocos de sub-rede são diferentes: `/26` e `/28`.

## Materiais de estudo — Linux

Resumos autorais organizados a partir dos slides e anotações das aulas da Escola da Nuvem, com comandos explicados, exemplos, comparações, correções de traduções confusas e perguntas de revisão.

| Aula | Principais assuntos | Laboratório relacionado |
| --- | --- | --- |
| [01 — Trabalhar com arquivos](materiais-de-estudo/linux/01-trabalhar-com-arquivos.md) | find, grep, diff, links, inodes, tar e compressão | 235 |
| [02 — Permissões de arquivos](materiais-de-estudo/linux/02-permissoes-de-arquivos.md) | ls -l, rwx, chmod simbólico e octal, chown, sudo | 237 |
| [03 — Gerenciamento de processos](materiais-de-estudo/linux/03-gerenciamento-de-processos.md) | ps, pstree, top, kill, nice, jobs, at e cron | 239 |
| [04 — Gerenciamento de software](materiais-de-estudo/linux/04-gerenciamento-de-software.md) | RPM, YUM, DPKG, APT, repositórios, wget, curl e AWS CLI | 243 |
| [05 — Gerenciamento de arquivos de log](materiais-de-estudo/linux/05-gerenciamento-de-arquivos-de-log.md) | Syslog, /var/log, head, tail, less, grep, lastlog e logrotate | 245 |
| [06 — Como trabalhar com comandos](materiais-de-estudo/linux/06-como-trabalhar-com-comandos.md) | Bash, curingas, aspas, redirecionamentos, pipes, grep, cut, sed, sort, uniq e awk | Aula teórica e exercícios sugeridos |
| [07 — O shell Bash](materiais-de-estudo/linux/07-o-shell-bash.md) | Variáveis, ambiente, export, PATH, alias e arquivos de inicialização | 249 |
| [08 — Scripts de Shell Bash](materiais-de-estudo/linux/08-scripts-de-shell-bash.md) | Scripts .sh, shebang, variáveis, argumentos, read, if/else, test, for, while, until, break, continue e exit | Aula teórica e exercícios sugeridos |

**Observação:** estes materiais são notas de estudo, não cópias integrais dos slides originais, e os comandos ilustrativos não representam execução adicional na AWS.


## Materiais de estudo — Segurança e governança

| Aula | Principais assuntos |
| --- | --- |
| [AWS CloudTrail](materiais-de-estudo/seguranca/aws-cloudtrail.md) | Auditoria de atividades, eventos, histórico, logs S3 e integridade |
| [AWS Config](materiais-de-estudo/seguranca/aws-config.md) | Inventário, histórico de configuração, regras, conformidade, S3 e SNS |

## Práticas de aula — Linux

| Atividade | Conteúdo | Observação |
| --- | --- | --- |
| [Scripts Bash — for, until e while](praticas-em-aula/linux/for-until-while-bash/README.md) | Criar pastas de alunos e simular carga de bateria com loops | Códigos feitos com professor; resultados esperados distinguidos de saídas confirmadas |

## Sobre os registros

Os textos foram organizados a partir do histórico das aulas e dos resultados dos laboratórios. Os registros documentam a execução que foi relatada e não representam uma nova execução na AWS durante a publicação. Detalhes não confirmados são identificados como tais. Quando há evidências visuais de laboratório, são usadas cópias revisadas com identificadores confidenciais removidos, não as capturas originais sem revisão.

## Segurança

- Não publicar chaves privadas, credenciais, senhas, tokens nem dados confidenciais.
- Restringir SSH ao IP autorizado e liberar somente o tráfego necessário.
- Revisar imagens e saídas de terminal antes de compartilhá-las.
- Remover recursos de laboratório após o uso e conferir possíveis cobranças.

Este repositório contém documentação de estudo; as configurações de laboratório precisam ser revistas antes de qualquer uso em produção.
