# ☁️ Semana de Arquitetura AWS — Escola da Nuvem

Documentação prática da construção e evolução de uma **arquitetura web de 3 camadas** na AWS ao longo de três dias de laboratório, aplicando boas práticas alinhadas à certificação **AWS Certified Solutions Architect – Associate (SAA-C03)**.

* **Região AWS Principal:** `us-east-2` (US East — Ohio)
* **Pilares Aplicados:** Alta Disponibilidade (Multi-AZ), Desacoplamento, Segurança de Perímetro, Elasticidade, Observabilidade e FinOps.

---

## 🎯 O Desafio

Construir do zero uma aplicação web (*frontend*, *backend* e banco de dados) capaz de receber e processar requisições de usuários de forma **desacoplada, segura, escalável e resiliente**, evoluindo a infraestrutura até o nível de operação, observabilidade e governança de custos.

---

## 🏗️ Arquitetura Base (Pré-requisitos do Ambiente)

O laboratório iniciou com uma topologia de rede base previamente provisionada na conta AWS:

* **1 VPC** configurada na região `us-east-2` (Ohio).
* **2 Zonas de Disponibilidade (AZ A e AZ B)** para distribuição dos recursos.
* **6 Sub-redes** divididas entre as zonas:
  * **2 Sub-redes públicas** (1 em cada AZ).
  * **4 Sub-redes privadas** (2 em cada AZ, separando as camadas de aplicação e dados).
* **1 Internet Gateway (IGW)** anexado à VPC para comunicação externa.
* **1 NAT Gateway** provisionado na sub-rede pública 1 (`sn-public-01`), com tabela de rotas configurada para atender todas as sub-redes privadas.

> **Observação de Boas Práticas (Custo vs. Disponibilidade):** Como o NAT Gateway é um recurso zonal, a utilização de apenas uma instância na `sn-public-01` foi adotada neste ambiente de laboratório com foco em **otimização de custos**. Em um cenário de **produção**, a recomendação arquitetural é provisionar **1 NAT Gateway em cada Zona de Disponibilidade**, eliminando pontos únicos de falha (SPOF) e evitando custos adicionais de tráfego entre zonas (*Cross-AZ data transfer*).

---

## 📈 Evolução dos Laboratórios

| Dia | Tema | Principais Serviços | Status |
| :--- | :--- | :--- | :--- |
| [**Dia 01**](./dia-01/README.md) | **Construindo a Base:** 3 camadas, Multi-AZ e desacoplamento | VPC, VPC Gateway Endpoint, ALB, EC2, SQS, DynamoDB, IAM | ✅ Concluído |
| [**Dia 02**](./dia-02/README.md) | **Segurança e Escalabilidade:** Elasticidade, CDN e gestão de segredos | Auto Scaling Group, CloudFront, SQS DLQ, SSM Parameter Store, Session Manager | ✅ Concluído |
| [**Dia 03**](./dia-03/README.md) | **Observabilidade e Operação:** Monitoramento, alertas, segurança de borda e FinOps | CloudWatch (Dashboard/Alarms), SNS, Managed Prefix List, Scaling por Backlog SQS, Run Command, DynamoDB PITR, Cost Anomaly Detection | ✅ Concluído |

---

## 🗺️ Visão da Arquitetura Final (Consolidada)

![Arquitetura Final - Semana de Arquitetura AWS](./dia-03/img/arquitetura-dia-03.png)

* **Apresentação e Borda:** Amazon CloudFront + Application Load Balancer com tráfego de origem restrito exclusivamente à *Managed Prefix List* do CloudFront.
* **Aplicação:** Instâncias EC2 (*Frontend* e *Backend*) isoladas em sub-redes privadas e gerenciadas por Auto Scaling Groups em Multi-AZ.
* **Mensageria e Resiliência:** Amazon SQS com *Dead-Letter Queue* (DLQ) para quarentena de falhas e política de escalabilidade dinâmica baseada no *backlog* da fila.
* **Persistência e Continuidade:** Amazon DynamoDB acessado via *VPC Gateway Endpoint* e protegido com *Point-in-Time Recovery* (PITR) ativo.
* **Configuração e Operação Segura:** AWS Systems Manager (*Parameter Store* para parâmetros centralizados, *Session Manager* para acesso sem SSH e *Run Command* para testes controlados de carga).
* **Observabilidade e FinOps:** Amazon CloudWatch (*Dashboards* e *Alarms*), notificações em tempo real via Amazon SNS e monitoramento financeiro contínuo com AWS Cost Anomaly Detection.

---

## 🚀 Evolução Arquitetural: Do Laboratório à Produção

Como fechamento do projeto, foi mapeado um *roadmap* de evolução para adaptar esta arquitetura (construída com foco didático e controle de custos) a um cenário corporativo de alta escala em produção:

* **Rede e Otimização de Custos:**
  * **VPC Interface Endpoints (AWS PrivateLink):** Além do *Gateway Endpoint* já implementado para o DynamoDB, adicionar *Interface Endpoints* para **Amazon SQS** e **AWS Systems Manager (SSM)**, reduzindo a dependência do NAT Gateway para o tráfego interno de mensagens e gerenciamento.
* **Observabilidade e Diagnóstico:**
  * **Métricas Granulares e Logs Centralizados:** Monitorar *Cache Hit Rate* e erros `4xx/5xx` do CloudFront (publicados globalmente na região `us-east-1`, enquanto os demais recursos da arquitetura operam em `us-east-2`), métricas de *throttling* e latência do DynamoDB, saúde de alvos segmentada por AZ, logs centralizados via **CloudWatch Agent + Logs Insights**, logs de acesso do ALB/CloudFront no **S3 + Athena** e rastreamento distribuído com **AWS X-Ray**.
  * **ChatOps:** Integrar o **Amazon SNS** ao **Slack** ou **Microsoft Teams** para resposta rápida a incidentes.
* **Segurança, Identidade e Auditoria:**
  * **HTTPS Ponta a Ponta e WAF:** Configurar domínio no **Route 53**, certificado TLS no **AWS Certificate Manager (ACM)**, *listener* HTTPS (porta 443) no ALB e **AWS WAF** no CloudFront.
  * **Segredos e Menor Privilégio:** Migrar parâmetros sensíveis para **AWS Secrets Manager** ou **SSM SecureString (KMS)** e substituir políticas amplas (`AmazonDynamoDBFullAccess`, `AmazonSQSFullAccess`) por permissões IAM restritas aos ARNs específicos da tabela e da fila.
  * **Conformidade Contínua:** Habilitar **AWS CloudTrail**, **AWS Config** e **Amazon GuardDuty**.
* **Resiliência, Dados e Automação (DevOps / IaC):**
  * **Idempotência e Recuperação de Desastres:** Implementar escrita condicional por `requestId` no DynamoDB para evitar duplicidades na fila SQS padrão, centralizar retenções com **AWS Backup**, adotar estratégias de DR multi-região (*Pilot Light* / *Warm Standby*) com failover no **Route 53** e automatizar testes de falha com **AWS Fault Injection Service (FIS)**.
  * **Infraestrutura como Código e CI/CD:** Versionar toda a topologia com **Terraform** ou **AWS CDK**, adotar *Golden AMIs* e automatizar deploys via **GitHub Actions** ou **AWS CodePipeline**.

---

## 📁 Estrutura do Repositório

```text
├── dia-01/          # Documentação, diagrama e evidências do Dia 01 (Base Multi-AZ e Desacoplamento)
├── dia-02/          # Documentação, diagrama e evidências do Dia 02 (Segurança, CDN e Auto Scaling)
├── dia-03/          # Documentação, diagrama e evidências do Dia 03 (Observabilidade, Resiliência e FinOps)
└── README.md        # Visão geral consolidada do projeto
```

---

## 🔒 Higiene de Segurança e Créditos

* **Sanitização de Dados:** Todos os identificadores sensíveis (ID da conta AWS, ARNs completos e endereços de e-mail pessoais) foram devidamente ocultados nas capturas de tela deste repositório.
* **Programa:** Semana de Arquitetura AWS — **Escola da Nuvem** (Instrutor: Fernando Moreira).