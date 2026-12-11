# Semana de Arquitetura AWS — Escola da Nuvem

Documentação prática da construção e evolução de uma **arquitetura web de 3 camadas** na AWS ao longo de três dias de laboratório, aplicando boas práticas alinhadas à certificação **AWS Certified Solutions Architect - Associate (SAA-C03)**.

## O Desafio

Construir do zero uma aplicação web (frontend, backend e banco de dados) capaz de receber e processar requisições de usuários de forma **desacoplada, segura, escalável e resiliente**, evoluindo a infraestrutura até o nível de operação e observabilidade.

---

## Arquitetura Base (Pré-requisitos do Ambiente)

O laboratório iniciou com uma topologia de rede base previamente provisionada na conta AWS:

* **1 VPC** configurada na região do laboratório.
* **2 Zonas de Disponibilidade (AZ A e AZ B)** para distribuição dos recursos.
* **6 Sub-redes** divididas entre as zonas:
  * **2 Sub-redes públicas** (1 em cada AZ).
  * **4 Sub-redes privadas** (2 em cada AZ, separando as camadas de aplicação e dados).
* **1 Internet Gateway (IGW)** anexado à VPC para comunicação externa.
* **1 NAT Gateway** provisionado na sub-rede pública 1 (`sn-public-01`), com tabela de rotas configurada para atender todas as sub-redes privadas.

> **Observação de Boas Práticas (Custo vs. Disponibilidade):** Como o NAT Gateway é um recurso zonal, a utilização de apenas uma instância na `sn-public-01` foi adotada neste ambiente de laboratório com foco em **otimização de custos**. Em um cenário de **produção**, a recomendação arquitetural é provisionar **1 NAT Gateway em cada Zona de Disponibilidade**, eliminando pontos únicos de falha (SPOF) e evitando custos adicionais de tráfego entre zonas (*Cross-AZ data transfer*).

---

## Evolução dos Laboratórios

| Dia | Tema | Principais Serviços | Status |
| :--- | :--- | :--- | :--- |
| [**Dia 01**](./dia-01/README.md) | **Construindo a Base:** 3 camadas, Multi-AZ e desacoplamento | VPC, ALB, EC2, SQS, DynamoDB, IAM | Concluído |
| [**Dia 02**](./dia-02/README.md) || **Segurança e Escalabilidade:** Elasticidade, CDN e gestão de segredos | Auto Scaling Group, CloudFront, SQS DLQ, SSM Parameter Store, Session Manager | Concluído |
| **Dia 03** | **Observabilidade e Operação:** Monitoramento, alertas e resiliência | CloudWatch, SNS, Restrição ALB/CloudFront, Scaling por Backlog SQS, Cost Anomaly Detection | Em andamento |

---

## Visão da Arquitetura Final (Meta dos 3 Dias)

* **Apresentação:** Amazon CloudFront + Application Load Balancer (acesso restrito via CDN).
* **Aplicação:** Instâncias EC2 (Frontend e Backend) em sub-redes privadas gerenciadas por Auto Scaling Groups.
* **Mensageria e Resiliência:** Amazon SQS com Dead Letter Queue (DLQ) e escalabilidade baseada em backlog.
* **Persistência:** Amazon DynamoDB para armazenamento escalável.
* **Configuração e Segurança:** SSM Parameter Store (sem segredos no código) e Session Manager (acesso sem porta SSH aberta).
* **Observabilidade e Custos:** CloudWatch Dashboards/Alarms, notificações via SNS e AWS Cost Anomaly Detection.

---

## Estrutura do Repositório

* `dia-01/` — Documentação, diagrama e evidências do Dia 1.
* `dia-02/` — Documentação, diagrama e evidências do Dia 2.
* `dia-03/` — Documentação, diagrama e evidências do Dia 3.