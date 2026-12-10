# Lab 276 — Endurecimento da rede: Amazon Inspector e AWS Lambda

**Trilha:** AWS / Escola da Nuvem  
**Região:** us-west-2 (Oregon)  
**Data da prática:** 09/12/2026  
**Status:** laboratório prático concluído e validado.

> Registro autoral das atividades realizadas em ambiente temporário de laboratório. Os dados de identificação da conta AWS foram omitidos das evidências públicas.

## Objetivo

Ativar o **Amazon Inspector**, interpretar descobertas de vulnerabilidade em funções **AWS Lambda**, corrigir a dependência vulnerável e comprovar o resultado de uma nova verificação.

Embora o título do laboratório mencione "endurecimento da rede", a prática se concentra na **gestão de vulnerabilidades de dependências de software** em aplicações sem servidor.

## Passo a passo executado

### 1. Habilitação e cobertura

1. Acessei **AWS Management Console → Amazon Inspector**.
2. O serviço foi habilitado e iniciou o processo de verificação.
3. No resumo, confirmei **100% de cobertura de funções sem servidor: 2/2 funções**.
4. Na área **Inventário → Descobertas**, consultei as vulnerabilidades encontradas.

A interface atual do console apresentava a opção **Descobertas**, embora o roteiro traduzido tivesse um nome diferente.

### 2. Investigação das descobertas

Foram mostradas **quatro descobertas ativas**, todas de severidade **média** e relacionadas à função **get-request**, em um pacote Python chamado **requests**:

| ID da descoberta | Pacote | Gravidade inicial |
| --- | --- | --- |
| CVE-2024-47081 | requests | Média |
| CVE-2024-35195 | requests | Média |
| CVE-2023-32681 | requests | Média |
| CVE-2026-25645 | requests | Média |

O roteiro esperava três descobertas, mas o ambiente da execução apresentou **quatro**. O registro descreve os valores efetivamente exibidos no console.

Inspecionei a **CVE-2023-32681**, incluindo o link do **NVD (National Vulnerability Database)**. A descoberta indicava:

- **Pacote vulnerável:** requests.
- **Versão identificada:** 2.20.0.
- **Versão de correção indicada para esta CVE:** 2.31.0.
- **Gravidade:** média, CVSS 6.1.
- **Impacto:** possível vazamento de credenciais de proxy em determinados redirecionamentos HTTP.

Referência pública: https://nvd.nist.gov/vuln/detail/CVE-2023-32681

### 3. Correção na função Lambda

1. No painel da descoberta, abri o recurso impactado **get-request**.
2. No editor de código do Lambda, abri o arquivo **requirements.txt**.
3. Conforme as instruções do laboratório, alterei a dependência:

Antes:

~~~text
requests==2.20.0
~~~

Depois:

~~~text
requests
~~~

4. Cliquei em **Deploy / Implantar**.
5. O console exibiu a confirmação de que **a função get-request foi atualizada com êxito**.

**Nota técnica:** remover a versão fixa foi o procedimento exigido no exercício. Em produção, é geralmente mais seguro testar e fixar uma versão corrigida específica, além de verificar como a dependência é empacotada no artefato efetivamente implantado. Mudar apenas o texto de requirements.txt, isoladamente, não prova que um pacote já instalado foi substituído.

### 4. Validação no Amazon Inspector

1. Retornei a **Inspector → Descobertas** e atualizei a consulta.
2. No filtro **Closed / Fechado**, observei as **quatro descobertas**, inclusive a **CVE-2023-32681**, indicando que as descobertas exibidas haviam sido fechadas.
3. Em **Configurações → Cobertura de recursos → Funções sem servidor**, conferi que **duas funções permaneciam monitoradas**, sem recursos da categoria fora da verificação.
4. Na coluna **Última verificação**, a função **get-request** apresentava **09/12/2026 às 21:12 (UTC−03:00)**, posterior ao registro da outra função, exibido como **21:02**.

**Resultado observado:** cobertura 2/2 ativa; implantação bem-sucedida; a CVE solicitada apareceu como **fechada** no Inspector; houve registro de nova verificação da função. A tela "Closed" evidencia o status do Inspector, não representa prova absoluta de inexistência de quaisquer outras vulnerabilidades futuras.

## Evidências — capturas reais do laboratório

As imagens abaixo são recortes de capturas fornecidas durante a prática, preparados para publicação sem expor os dados da conta.

### Descobertas antes da correção

![Amazon Inspector: quatro descobertas ativas](imagens/01-descobertas.webp)

### Alteração implantada na função Lambda

![AWS Lambda: requirements.txt alterado para requests e confirmação de sucesso](imagens/02-lambda-corrigida.webp)

### Descobertas fechadas após a correção

![Amazon Inspector: CVE-2023-32681 exibida entre descobertas fechadas](imagens/03-descobertas-fechadas.webp)

### Cobertura e nova verificação

![Amazon Inspector: duas funções monitoradas e última verificação atualizada](imagens/04-cobertura-final.webp)

## Aprendizados

- O **Amazon Inspector** identifica vulnerabilidades em recursos habilitados para verificação.
- Uma descoberta **CVE** informa qual componente pode estar vulnerável e orienta a investigação.
- A **remediação** envolve atualizar ou substituir o componente vulnerável.
- Após alterar uma função, é importante **validar novamente** os resultados no serviço de segurança.
- A segurança é um processo contínuo: **identificar → corrigir → verificar**.

## Encerramento

A prática foi informada como concluída pela estudante após a validação final. As capturas registram o estado do console durante o laboratório; não há chaves PEM, tokens ou credenciais neste material.

---
_Registro de estudo. Os procedimentos de laboratório não devem ser reproduzidos em produção sem avaliação das dependências, testes e controle de mudanças._
