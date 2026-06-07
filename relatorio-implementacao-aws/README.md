# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

### Data: 06/06/2026
### Empresa: Abstergo Industries
### Responsável: Paula Santos

## Introdução

Este relatório apresenta o processo de implementação de ferramentas AWS na empresa Abstergo Industries. O objetivo do projeto foi identificar e implementar três serviços da Amazon Web Services (AWS) capazes de promover redução imediata de custos operacionais, aumentar a eficiência da infraestrutura tecnológica e melhorar a escalabilidade dos recursos utilizados pela organização.

## Descrição do Projeto

O projeto foi dividido em três etapas, cada uma focada em um serviço AWS específico para otimização de custos e melhoria operacional.

### Etapa 1: Amazon EC2 Auto Scaling

* **Nome da ferramenta:** Amazon EC2 Auto Scaling
* **Foco da ferramenta:** Ajuste automático da capacidade computacional conforme a demanda.
* **Descrição do caso de uso:**

A empresa mantinha servidores ativos durante todo o dia, mesmo em horários de baixa utilização, gerando desperdício de recursos e aumento dos custos operacionais.

Com a implementação do Amazon EC2 Auto Scaling, as instâncias passam a ser criadas ou removidas automaticamente de acordo com a demanda da aplicação. Dessa forma, a empresa utiliza apenas os recursos necessários em cada momento, reduzindo significativamente os custos com processamento.

### Etapa 2: Amazon S3

* **Nome da ferramenta:** Amazon Simple Storage Service (Amazon S3)
* **Foco da ferramenta:** Armazenamento escalável e econômico.
* **Descrição do caso de uso:**

A empresa armazenava arquivos corporativos em servidores locais, exigindo manutenção constante de hardware e custos elevados de armazenamento.

Com a migração dos arquivos para o Amazon S3, foi possível reduzir despesas com infraestrutura física, além de aumentar a durabilidade, disponibilidade e segurança dos dados. Também foi adotada a política de ciclo de vida para mover arquivos pouco acessados para classes de armazenamento mais econômicas.

### Etapa 3: AWS Lambda

* **Nome da ferramenta:** AWS Lambda
* **Foco da ferramenta:** Computação sem servidor (Serverless).
* **Descrição do caso de uso:**

Diversos processos automatizados da empresa executavam em servidores dedicados, permanecendo ativos mesmo quando não estavam processando tarefas.

Com a implementação do AWS Lambda, as funções são executadas apenas quando acionadas, eliminando a necessidade de manter servidores em funcionamento contínuo. O modelo de cobrança baseado no consumo reduz os custos operacionais e aumenta a eficiência dos processos automatizados.

## Conclusão

A implementação dos serviços Amazon EC2 Auto Scaling, Amazon S3 e AWS Lambda possibilita uma redução significativa dos custos operacionais da Abstergo Industries. As soluções adotadas permitem maior eficiência no uso dos recursos computacionais, diminuição de gastos com infraestrutura física e melhor aproveitamento dos serviços em nuvem.

Além da redução de custos, a empresa passa a contar com maior escalabilidade, disponibilidade e flexibilidade para atender às demandas futuras. Recomenda-se a continuidade da utilização dessas soluções e a avaliação periódica de novos serviços AWS que possam contribuir para a evolução tecnológica da organização.

## Anexos

https://docs.aws.amazon.com/pt_br/autoscaling/
https://docs.aws.amazon.com/pt_br/s3/?icmpid=docs_homepage_featuredsvcs
https://docs.aws.amazon.com/pt_br/lambda/?icmpid=docs_homepage_featuredsvcs
https://docs.aws.amazon.com/pt_br/cost-management/latest/userguide/pricing-calculator.html

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/391516dc-006d-4f05-9c1a-b4960cb411ac" />



---

## Assinatura do Responsável pelo Projeto

Paula Santos
