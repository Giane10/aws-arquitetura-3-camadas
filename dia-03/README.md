# Dia 03: Observabilidade, Segurança de Perímetro, Testes de Resiliência e Governança de Custos

[⬅️ Voltar para a visão geral do projeto](../README.md)

Esta pasta documenta a **terceira etapa (Dia 03)** do laboratório prático desenvolvido na **Semana de Arquitetura AWS (Escola da Nuvem)**. O objetivo deste terceiro dia foi consolidar a arquitetura em produção com foco em observabilidade em tempo real, blindagem de perímetro no balanceador de carga, testes reais de estresse e escalonamento, recuperação pontual de dados no DynamoDB e governança financeira (FinOps).

> **Região AWS:** `us-east-2` (Ohio)

---

## 🎯 Problemas Resolvidos nesta Etapa

1. **Acesso direto desprotegido ao Application Load Balancer:** Substituição da regra de entrada aberta (`0.0.0.0/0`) no Security Group do ALB pela *Managed Prefix List* oficial do Amazon CloudFront, impedindo o *bypass* da camada de borda.
2. **Falta de visibilidade operacional em tempo real:** Criação de um painel unificado no Amazon CloudWatch (`Dashboard-Arquitetura-GianeCosta`) monitorando filas SQS, utilização de CPU, frota dos Auto Scaling Groups e saúde do ALB.
3. **Ausência de resposta automatizada a incidentes:** Configuração de alarmes no CloudWatch integrados ao Amazon SNS (`alertas-GianeCosta`) para envio imediato de notificações por e-mail em caso de mensagens retidas na Dead-Letter Queue (`alarm-dlq-GianeCosta`) ou saturação de CPU (`alarm-cpu-frontend-GianeCosta`).
4. **Risco de perda ou corrupção acidental de dados:** Ativação do *Point-in-Time Recovery* (PITR) na tabela `tabela-registros-GianeCosta` do Amazon DynamoDB para backups contínuos.
5. **Falta de controle proativo de gastos:** Validação do monitoramento de anomalias financeiras com o AWS Cost Anomaly Detection para alertar desvios percentuais acima do padrão histórico.

---

## 🏗️ Arquitetura Implementada

![Diagrama da Arquitetura - Dia 03](./img/arquitetura-dia-03.png)

*Diagrama de arquitetura redesenhado por mim no draw.io para refletir fielmente os recursos implementados na prática ao final do Dia 03, integrando o VPC Gateway Endpoint para o DynamoDB (Dia 01), a camada de borda com Amazon CloudFront e restrição por Managed Prefix List no ALB, os Auto Scaling Groups em Multi-AZ, a Dead-Letter Queue (DLQ), o fluxo de observabilidade e alertas (CloudWatch Alarms + Amazon SNS) e o monitoramento financeiro com AWS Cost Anomaly Detection.*

<details>
<summary><b>Clique para comparar com o diagrama base proposto no roteiro</b></summary>
<br>

No roteiro original do laboratório (Escola da Nuvem), o diagrama de referência mantinha dois NAT Gateways (um por AZ) e conectava o *backend* diretamente ao DynamoDB sem explicitar o VPC Gateway Endpoint configurado na arquitetura real:

![Arquitetura Base do Roteiro - Dia 03](img/diagrama-lab-edn.png)

</details>

---

## 🛠️ Recursos Implementados e Validados

| Camada / Serviço | Recurso / Identificador | Finalidade |
| :--- | :--- | :--- |
| **Segurança de Rede** | Security Group + CloudFront Prefix List | Restrição de origem no `projeto-alb-GianeCosta` apenas para IPs do CloudFront |
| **Observabilidade** | CloudWatch Dashboard (`Dashboard-Arquitetura-GianeCosta`) | Monitoramento consolidado de SQS, EC2 ASG e ALB |
| **Alertas & Mensageria** | SNS Topic (`alertas-GianeCosta`) | Envio de notificações por e-mail para incidentes de fila e CPU |
| **Alarme de Fila** | CloudWatch Alarm (`alarm-dlq-GianeCosta`) | Dispara ao detectar $\ge 1$ mensagem na `dlq-registros-GianeCosta` |
| **Alarme de Computação** | CloudWatch Alarm (`alarm-cpu-frontend-GianeCosta`) | Dispara ao ultrapassar o limite de CPU no `asg-frontend-GianeCosta` |
| **Automação Operacional** | Systems Manager Run Command (`AWS-RunShellScript`) | Execução controlada de testes de carga (`stress-ng`) sem acesso SSH |
| **Persistência & Backup** | DynamoDB PITR (`tabela-registros-GianeCosta`) | Recuperação pontual contínua habilitada com retenção de 1 dia |
| **FinOps** | AWS Cost Anomaly Detection | Monitoramento contínuo de anomalias de custo com alerta diário |

---

## 🧪 Validações e Evidências Práticas

### 1. Painel Unificado no Amazon CloudWatch
Visão consolidada das métricas de mensagens visíveis/invisíveis e idade da mensagem mais antiga no SQS, utilização de CPU, contagem de instâncias em serviço (`asg-backend-GianeCosta` e `asg-frontend-GianeCosta`) e métricas do ALB.

![Dashboard CloudWatch](./img/01-cloudwatch-dashboard.png)

---

### 2. Bloqueio de Acesso Direto ao DNS do ALB
Após restringir o Security Group do ALB à *Managed Prefix List* do CloudFront, o acesso direto pelo navegador retornou `ERR_CONNECTION_TIMED_OUT`, validando a proteção de origem.

![Bloqueio de acesso direto ao ALB](./img/02-alb-prefix-list-bloqueio.png)

---

### 3. Escalonamento Automático do Backend por Backlog SQS
Durante o represamento controlado de mensagens na fila `fila-registros-GianeCosta`, a política `SQS-Backlog-Backend` acionou o lançamento automático de uma segunda instância EC2 no `asg-backend-GianeCosta`.

![Auto Scaling do Backend por SQS Backlog](./img/03-backend-scaling-backlog.png)

---

### 4. Quarentena na DLQ e Notificação via Amazon SNS
Com os consumidores de *backend* temporariamente indisponíveis, a mensagem não processada foi redirecionada para a `dlq-registros-GianeCosta`, alterando o estado do `alarm-dlq-GianeCosta` para `ALARM` e enviando o alerta por e-mail.

![Alerta da DLQ recebido por e-mail](./img/04-dlq-alarme-email.png)

---

### 5. Teste de Estresse de CPU no Frontend (`stress-ng`)
Execução remota do `stress-ng` via Systems Manager Run Command na instância de *frontend*, elevando o consumo de CPU e acionando o alarme `alarm-cpu-frontend-GianeCosta` (`Em alarme`).

![Alarme de CPU do Frontend disparado](./img/05-frontend-stress-cpu.png)

---

### 6. Proteção de Dados no DynamoDB (PITR Ativo)
Habilitação da recuperação em um ponto anterior no tempo (*Point-in-Time Recovery*) na tabela `tabela-registros-GianeCosta` com período de retenção configurado para 1 dia.

![DynamoDB PITR Ativado](./img/06-dynamodb-pitr-ativo.png)

---

### 7. Monitoramento de Anomalias de Custo (FinOps)
Validação do AWS Cost Anomaly Detection ativo na conta, identificando desvios percentuais e impacto financeiro diário acima do gasto esperado.

![AWS Cost Anomaly Detection](./img/07-cost-anomaly-detection.png)

---
