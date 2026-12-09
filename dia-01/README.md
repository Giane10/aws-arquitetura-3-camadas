# Dia 01: Implementação da Arquitetura Base Multi-AZ e VPC Gateway Endpoint

> ⬅️ [Voltar para a visão geral do projeto](../README.md)

Esta pasta documenta a **primeira etapa (Dia 01)** do laboratório prático desenvolvido na **Semana de Arquitetura (Escola da Nuvem)**. O objetivo deste primeiro dia foi construir toda a fundação de rede na AWS, subir a aplicação web desacoplada em três camadas com alta disponibilidade e aplicar uma melhoria própria de segurança e economia de custos na comunicação com o banco de dados.

---

## 🏗️ O que foi construído no Dia 01

Todo o ambiente foi provisionado na região **US East (Ohio - `us-east-2`)** dentro da VPC `vpc-dpcn19`, dividida em **6 sub-redes** (2 públicas e 4 privadas) distribuídas entre duas Zonas de Disponibilidade (`us-east-2a` e `us-east-2b`), utilizando um **NAT Gateway único** na sub-rede pública (`sn-public-01`) para atender às instâncias privadas.



![Arquitetura AWS](img/arquitetura-aws.png)



> **Nota de Arquitetura:** Neste laboratório foi utilizado apenas um NAT Gateway para economia de custos. Em ambientes reais de produção, a boa prática é provisionar **um NAT Gateway em cada Zona de Disponibilidade (AZ)** para evitar ponto único de falha — assim, se uma AZ ficar indisponível, as instâncias privadas da outra zona continuam com acesso de saída à internet normalmente.

<details>
<summary><b>Clique para comparar com o diagrama base proposto no roteiro</b></summary>
<br>

No roteiro original do laboratório (Escola da Nuvem), a proposta previa dois NAT Gateways (um por AZ) e o tráfego para o DynamoDB passando pela internet via NAT:

![Arquitetura Base do Roteiro](img/arquitetura-base.png)

</details>

---

### Fluxo da Aplicação implementado nesta etapa

1. **Entrada dos usuários (Application Load Balancer):** Os usuários acessam o site pelo navegador através do ALB, posicionado nas sub-redes públicas (`sn-public-01` e `sn-public-02`) para distribuir o tráfego entre as zonas.
2. **Camada Web (Frontend):** Duas instâncias EC2 (`frontend1` e `frontend2`), isoladas nas sub-redes privadas (`sn-private-01` e `sn-private-02`), executam uma página web em Python (Flask). Ao enviar um texto no formulário, a aplicação envia a mensagem para a fila.
3. **Fila de mensagens (Amazon SQS):** Uma fila padrão recebe e armazena os pedidos enviados pelo site. Esse desacoplamento garante que, mesmo se os servidores de backend ficarem sobrecarregados ou indisponíveis por um instante, o site continue no ar sem perder nenhuma solicitação.
4. **Processamento (Backend):** Outras duas instâncias EC2 privadas (`backend1` e `backend2`, nas sub-redes `sn-private-03` e `sn-private-04`) leem a fila SQS continuamente em segundo plano, processam os dados e removem a mensagem da fila após concluir.
5. **Banco de dados (Amazon DynamoDB):** Cada registro processado é salvo de forma permanente na tabela do DynamoDB utilizando o campo `requestId` como chave primária.

---

## ✨ Minha Melhoria na Arquitetura (Dia 01)

Além de implementar toda a arquitetura proposta no roteiro da aula, identifiquei uma oportunidade de melhoria na comunicação entre o backend e o banco de dados:

* **Acesso privado ao DynamoDB com VPC Gateway Endpoint (`vpce-dynamodb`):** Criei um Gateway Endpoint e associei diretamente à tabela de rotas privada (`rtb-privada`). Na prática, isso faz com que as instâncias de backend conversem com o DynamoDB por dentro da própria rede interna da AWS, sem precisar passar pelo NAT Gateway.
  * **Por que fiz isso:** Aumenta a segurança (o tráfego não sai para a internet pública) e evita custos de transferência de dados no NAT Gateway — já que o VPC Gateway Endpoint não possui cobrança adicional na AWS.

---

## 🔒 Controles de Segurança e Automação do Laboratório

Durante a montagem do ambiente base do Dia 01, foram configurados os seguintes recursos:

* **Isolamento e Privilégio Mínimo:**
  * Nenhuma das 4 instâncias EC2 recebeu IP público; apenas o Application Load Balancer fica exposto à internet.
  * **Trava entre Security Groups:** O firewall das instâncias EC2 (`ec2-sg`) foi configurado para aceitar conexões HTTP (porta 80) **apenas** quando originadas do Load Balancer (`loadbalancer-sg`).
  * **Sem chaves fixas no código:** Uso de IAM Role (`ec2-role`) anexada às instâncias para que o código Python acesse o SQS e o DynamoDB com credenciais temporárias geradas pela própria AWS.
* **Automação na inicialização:** Scripts `User Data` configuram as dependências e registram tanto o site quanto o worker como serviços do Linux (`systemd`), garantindo que a aplicação inicie sozinha junto com o sistema.

---

## 📸 Evidências e Testes do Dia 01

### 1. Mapa de Recursos da VPC e Gateway Endpoint
Mostra as 6 sub-redes divididas nas duas Zonas de Disponibilidade e o endpoint do DynamoDB conectado na tabela de rotas privada:

![Mapa de Recursos VPC](img/resource-map-vpc.png)

### 2. Tabela de Rotas Privada
Comprova que a rota para o DynamoDB (`vpce-...`) tem prioridade sobre a rota padrão de saída para a internet (`nat-...`):

![Tabela de Rotas Privada](img/tabela-rotas-privada.png)

### 3. Target Group Íntegro (Health Check)
Os destinos do frontend validados como saudáveis (*Healthy*) pelo Application Load Balancer entre as duas Zonas de Disponibilidade (`us-east-2a` e `us-east-2b`):

![Target Group Healthy](img/target-group-healthy.png)

### 4. Teste Completo Funcionando (Site → SQS → DynamoDB)
Envio de duas mensagens pela página web e confirmação do registro salvo no banco de dados com status processado:

![Frontend Sucesso](img/frontend-web.png)
![DynamoDB Registro](img/dynamodb-registro.png)

---

## 🚀 Problemas que resolvi durante o Dia 01

* **Atualização do diagrama da arquitetura (draw.io):** Como o ambiente real utilizou apenas um NAT Gateway e eu adicionei um VPC Gateway Endpoint para o DynamoDB por conta própria, refiz o diagrama da infraestrutura no draw.io para que a documentação refletisse exatamente os recursos e o fluxo de rede implementados na prática.

* **Erro de fila não encontrada (`AWS.SimpleQueueService.NonExistentQueue`):** Ao testar o envio pelo site, a aplicação retornava erro ao tentar localizar a fila SQS porque deixei a região configurada como `us-west-1` no código Python, enquanto a fila estava em Ohio (`us-east-2`). Ajustei a região para `us-east-2` nos scripts de frontend e backend, recriei as instâncias e limpei os destinos antigos no Target Group.


* **Conferência de roteamento com 1 NAT Gateway:** O guia do laboratório mencionava dois NAT Gateways (um em cada Zona de Disponibilidade), mas o ambiente entregue já veio provisionado com apenas um NAT Gateway na sub-rede pública (`sn-public-01`) para otimização de custos. Conferi a tabela de rotas privada (`rtb-privada`) para garantir que a rota de saída (`0.0.0.0/0`) estava direcionada corretamente para esse único NAT Gateway antes de subir as instâncias.

---

## 🧹 Encerramento do Dia 01 (Controle de Custos)

Ao final dos testes desta primeira etapa, o ambiente foi preparado para o **Dia 02** seguindo as boas práticas de economia de recursos:
* **Instâncias encerradas (*Terminated*):** `frontend2` e `backend2` (para evitar cobrança duplicada entre as aulas).
* **Instâncias interrompidas (*Stopped*):** `frontend1` e `backend1` (mantidas prontas para serem religadas no início do Dia 02).
* **Base mantida ativa:** VPC, sub-redes, NAT Gateway, VPC Gateway Endpoint, fila SQS, tabela DynamoDB e Application Load Balancer.


---

## 👩‍💻 Autora

**Giane Costa**