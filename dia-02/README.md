# Dia 02: Segurança com Parameter Store, Auto Scaling, CloudFront e Resiliência com SQS DLQ

⬅️ [Voltar para a visão geral do projeto](../README.md)

Esta pasta documenta a **segunda etapa (Dia 02)** do laboratório prático desenvolvido na **Semana de Arquitetura AWS (Escola da Nuvem)**. O objetivo deste segundo dia foi evoluir a arquitetura base em três camadas para torná-la escalável, resiliente a falhas e mais segura, eliminando dados de configuração expostos no código-fonte, removendo a necessidade de acesso via SSH e adicionando distribuição de borda com Amazon CloudFront.


---

## 🎯 Problemas Resolvidos nesta Etapa

1. **Acoplamento e exposição de configurações no código:** Remoção de URLs de filas SQS e nomes de tabelas DynamoDB diretamente nos arquivos Python (`app.py` e `worker.py`), centralizando esses parâmetros no **AWS Systems Manager Parameter Store**.
2. **Acesso administrativo sem exposição de portas:** Substituição do acesso tradicional via SSH (porta 22) pelo **AWS Systems Manager Session Manager**, autenticado inteiramente por permissões IAM.
3. **Capacidade fixa e ponto único de falha:** Substituição das instâncias EC2 estáticas por **Launch Templates** e **Auto Scaling Groups** distribuídos em múltiplas Zonas de Disponibilidade (`us-east-2a` e `us-east-2b`), com auto-recuperação (*auto-healing*) e escalabilidade dinâmica.
4. **Latência e exposição direta do Load Balancer:** Inclusão do **Amazon CloudFront** como camada de entrega HTTPS na borda à frente do Application Load Balancer (ALB).
5. **Prevenção contra perda de mensagens:** Implementação de uma **Dead-Letter Queue (DLQ)** no Amazon SQS para reter mensagens não processadas após 3 tentativas e permitir reprocessamento seguro (*redrive*).

---

## 🏗️ Arquitetura Implementada

![Diagrama da Arquitetura - Dia 02](./img/diagrama-drawio.png)

*Diagrama de arquitetura redesenhado por mim no draw.io para refletir fielmente os recursos implementados na prática, incluindo o VPC Gateway Endpoint (Dia 01), a camada de borda com Amazon CloudFront, os Auto Scaling Groups em Multi-AZ, a Dead-Letter Queue (DLQ) na região e os serviços do AWS Systems Manager.*

<details>
<summary><b>Clique para comparar com o diagrama base proposto no roteiro</b></summary>
<br>

No roteiro original do laboratório (Escola da Nuvem), o diagrama de referência mantinha dois NAT Gateways (um por AZ) e não incluía o VPC Gateway Endpoint para o DynamoDB:

![Arquitetura Base do Roteiro - Dia 02](img/diagrama-lab-02.png)

</details>

---

## 🛠️ Recursos Provisionados e Configurações

| Serviço AWS | Recurso / Identificador | Finalidade e Configuração |
| :--- | :--- | :--- |
| **SSM Parameter Store** | `/projeto/GianeCosta/region`<br>`/projeto/GianeCosta/sqs/queue-url`<br>`/projeto/GianeCosta/dynamodb/table-name` | Armazenamento centralizado (`String`) das variáveis de ambiente consumidas dinamicamente via SDK `boto3`. |
| **IAM Role** | `ec2-role-GianeCosta` | Anexadas as políticas `AmazonSSMManagedInstanceCore` (Session Manager) e `AmazonSSMReadOnlyAccess` (leitura dos parâmetros). |
| **Launch Templates** | `Frontend-GianeCosta`<br>`Backend-GianeCosta` | Modelos de execução com Amazon Linux 2023 e scripts *User Data* configurando automaticamente os serviços `systemd` (`frontend-app.service` e `backend-worker.service`). |
| **Auto Scaling Groups** | `asg-frontend-GianeCosta`<br>`asg-backend-GianeCosta` | Distribuição Multi-AZ em sub-redes privadas, capacidade `Min: 1 / Desejada: 1 / Max: 2` e política *Target Tracking* de **60% de CPU**. |
| **Amazon CloudFront** | `CloudFront-GianeCosta` | Distribuição CDN entregando HTTPS aos usuários e encaminhando requisições HTTP para a origem (ALB). |
| **Amazon SQS & DLQ** | `fila-registros-GianeCosta`<br>`dlq-registros-GianeCosta` | Fila principal com *Long Polling* (`20s`), *Visibility Timeout* (`30s`) e redirecionamento após **3 falhas** para a DLQ (retenção de 14 dias). |

---

## 🧪 Validação Prática e Evidências

Para comprovar a alta disponibilidade e a tolerância a falhas da arquitetura, foi realizada uma **simulação controlada de queda no backend**:

1. **Interrupção do Backend:** A instância ativa do `asg-backend-GianeCosta` foi interrompida manualmente no console EC2.
2. **Envio de Requisição:** Uma mensagem de teste (`teste-sqs-dlq`) foi submetida pela interface web via domínio HTTPS do CloudFront.
3. **Acionamento da DLQ:** Como não havia worker ativo para consumir a mensagem dentro do limite de 3 tentativas, o SQS moveu-a automaticamente para a `dlq-registros-GianeCosta`.
4. **Auto-Recuperação (Auto Scaling):** O Auto Scaling detectou a falha de integridade da instância interrompida e provisionou uma nova instância EC2 saudável automaticamente.
5. **Reprocessamento (*DLQ Redrive*) e Persistência:** Após a nova instância entrar em execução, foi iniciado o redirecionamento da DLQ de volta para a fila principal, permitindo o processamento completo e a gravação no DynamoDB.

### Evidências do Laboratório

1. **Auto Scaling Groups ativos e íntegros (Multi-AZ):**

   ![Auto Scaling Groups](./img/auto-scaling-groups.png)

2. **Acesso à aplicação web via HTTPS pelo Amazon CloudFront:**

   ![Distribuição CloudFront](./img/cloudfront-frontend.png)

3. **Mensagem retida na Dead-Letter Queue (`dlq-registros-GianeCosta`) após exceder tentativas:**

   ![Mensagem na DLQ](./img/mensagem-dlq.png)

4. **Auto Scaling substituindo automaticamente a instância interrompida no EC2:**

   ![Resiliência EC2 Auto Scaling](./img/ec2-auto-healing.png)

5. **Redirecionamento (*Redrive*) da DLQ concluído com êxito:**

   ![Redrive DLQ Concluído](./img/dlq-redrive.png)

6. **Persistência final do item processado no Amazon DynamoDB (`tabela-registros-GianeCosta`):**

   ![Item no DynamoDB](./img/dynamodb-item-processado.png)

---

## Próximos Passos (Dia 03: Operação, Observabilidade e Segurança)

Com a arquitetura base implementada, escalável e auto-recuperável, o foco da próxima etapa muda da criação de infraestrutura para a **operação em produção, testes de caos e fechamento de lacunas críticas**:

* **Observabilidade e Alertas Proativos:** Criação de painéis de monitoramento com métricas visíveis no **Amazon CloudWatch** e configuração de notificações automáticas por e-mail via **Amazon SNS** para identificar falhas sem depender de acompanhamento manual no console.
* **Engenharia do Caos (Testes de Falha):** Simulação intencional de incidentes para observar o comportamento autônomo da arquitetura, analisar a causa raiz e aplicar apenas as correções que realmente agregam resiliência.
* **Endurecimento de Segurança (Perímetro do ALB):** Restrição do Security Group do **Application Load Balancer** utilizando a *Managed Prefix List* do **Amazon CloudFront**, bloqueando o acesso direto ao DNS do balanceador pela internet (desafio pendente desta etapa).
* **Resiliência de Dados e Otimização de Custos:** Implementação de estratégia de backup e proteção de dados no **Amazon DynamoDB**, aliada à revisão de custos da infraestrutura ativa.