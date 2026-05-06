# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 06 de Maio de 2026

**Empresa:** Abstergo Industries

**Responsável:** Fabíola Loterio

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries. O objetivo do projeto foi elencar 3 serviços da AWS, com a finalidade de diminuir custos imediatos, modernizar a infraestrutura de TI e aumentar a segurança dos dados, saindo do modelo de servidor físico local (on-premises) para a nuvem.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

**Etapa 1:**
- **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud) + Application Load Balancer (ALB)
- **Foco da ferramenta:** Computação e Alta Disponibilidade
- **Descrição de caso de uso:** Atualmente, a farmácia mantém um servidor físico rodando o sistema de gestão e controle de estoque. Esse servidor fica sujeito a quedas de energia, problemas de hardware e baixa capacidade de processamento em horários de pico. Com o EC2, migramos o sistema para uma instância do tipo t3.micro (2 vCPUs, 1 GiB de memória)  na região mais próxima. O uso de um Application Load Balancer (ALB) distribuindo o tráfego garante que, se uma instância cair, o tráfego é redirecionado automaticamente, evitando a paralisação das vendas. Além disso, utilizaremos o Auto Scaling para aumentar a capacidade automaticamente em campanhas de alta temporada (início de mês ou mudanças de estação, por exemplo) e reduzir fora delas, pagando apenas pelo que usar. Como o recurso é elástico, a farmácia elimina o custo de manutenção de hardware e energia elétrica do servidor antigo.

**Etapa 2:**
- **Nome da ferramenta:** AWS Storage Gateway e Amazon S3
- **Foco da ferramenta:** Armazenamento Inteligente e Backup
- **Descrição de caso de uso:** A farmácia precisa armazenar recibos de vendas, documentos fiscais e backups do sistema antigo. Ao invés de comprar HDs externos (caros e sujeitos a falhas), instalaremos o Storage Gateway no ambiente local para fazer o upload desses arquivos diretamente para o Amazon S3. A grande vantagem é o custo quase zero para armazenamento "frio". Documentos antigos podem ser movidos automaticamente para a classe S3 Glacier Deep Archive, que custa cerca de $0.00099 por GB/mês . A política de lifecycle (ciclo de vida) move arquivos com mais de 90 dias para essa camada, gerando uma economia massiva em comparação com a compra de discos rígidos que queimam ou enchem rapidamente. Os primeiros 100 GB de gravação no S3 são gratuitos , viabilizando o projeto.

**Etapa 3:**
- **Nome da ferramenta:** AWS Site-to-Site VPN
- **Foco da ferramenta:** Conectividade Segura
- **Descrição de caso de uso:** Para acessar o sistema de gestão e os relatórios financeiros que rodam na nuvem (Etapa 1) sem expor dados sensíveis na internet pública, estabeleceremos um túnel VPN criptografado entre o roteador da farmácia e a VPC da AWS. Isso cria uma "extensão segura" da rede da farmácia. O uso do Site-to-Site VPN substitui a necessidade de um link dedicado caro e garante que as comunicações entre o caixa e o servidor em nuvem sejam sigilosas, essencial para a LGPD.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução de custos operacionais com eletricidade e manutenção de hardware, o aumento da segurança dos dados dos clientes e a garantia de que o sistema de vendas nunca fique offline. A arquitetura de nuvem permite escalar conforme o negócio cresce, sem novos investimentos em equipamento físico, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

---

## Anexo I: Estimativa de Custos Mensais (Base AWS - Região São Paulo - sa-east-1))

| Serviço | Configuração | Custo Mensal Estimado |
| :--- | :--- | :--- |
| **1. EC2 + ALB** | 1 instância t3.micro (Linux) + Application Load Balancer | USD $ 18,10 |
| **2. Storage Gateway + S3** | File Gateway + 50 GB (S3 Standard + Glacier Deep Archive) | USD $ 1,72 |
| **3. Site-to-Site VPN** | 1 conexão ativa (túnel VPN) 24x7 | USD $ 36,50 |
| **TOTAL (USD)** | **Implementação completa** | USD $ 56,32 |
| **TOTAL (BRL - aproximado)** | **Implementação completa** | R$ 337,00 |

---
**Assinatura do Responsável pelo Projeto:**

**Fabíola Loterio**

06/05/2026
