# AWS Auto Scaling e Load Balancing - Guia Passo a Passo

Este repositório é um guia de estudo para aprender como configurar **Elastic Load Balancing (ELB)** e **Amazon EC2 Auto Scaling** na AWS. Com estas configurações, você poderá distribuir o tráfego entre várias instâncias e ajustar automaticamente a capacidade de acordo com a demanda, garantindo alta disponibilidade e eficiência de custos.

---

## Objetivos

Após seguir este guia, você será capaz de:

- Criar uma **AMI** a partir de uma instância EC2 existente.  
- Criar um **Load Balancer**.  
- Criar um **Launch Template** para Auto Scaling.  
- Configurar um **Auto Scaling Group** em sub-redes privadas.  
- Utilizar **Amazon CloudWatch Alarms** para monitorar o desempenho da infraestrutura.  

---

## 1. Criando uma AMI para Auto Scaling

Uma AMI (Amazon Machine Image) permite criar novas instâncias EC2 com a mesma configuração e software da instância original.

1. No **AWS Management Console**, abra o serviço **EC2**.  
2. Na seção **Instances**, selecione a instância que deseja usar como base (ex: `Web Server 1`).  
3. Certifique-se que a instância esteja **Running**.  
4. No menu **Actions > Image and templates > Create image**:  
   - **Image name:** `Web Server AMI`  
   - **Image description:** `Lab AMI for Web Server`  
5. Clique em **Create image**.  
6. Anote o **AMI ID** exibido — ele será usado no Launch Template.

---

## 2. Criando um Load Balancer

O **Application Load Balancer (ALB)** distribui o tráfego de entrada entre múltiplas instâncias EC2.

1. Em **EC2**, vá para **Load Balancers > Create load balancer**.  
2. Selecione **Application Load Balancer** e clique em **Create**.  
3. Configurações básicas:  
   - **Load balancer name:** `LabELB`  
4. **Network mapping**:  
   - **VPC:** `Lab VPC`  
   - **Availability Zones:** selecione duas AZs públicas, cada uma com sua subnet.  
5. **Security groups:** selecione o grupo que permite HTTP (ex: `Web Security Group`).  
6. **Listeners and routing:**  
   - Clique em **Create target group**  
   - **Target type:** `Instances`  
   - **Target group name:** `lab-target-group`  
   - Clique em **Create target group** e feche a aba de target group.  
7. No Load Balancer, em **Forward to**, selecione `lab-target-group`.  
8. Clique em **Create load balancer** e copie o **DNS name** para testes posteriores.

---

## 3. Criando um Launch Template

O Launch Template define como as instâncias EC2 devem ser lançadas pelo Auto Scaling.

1. Em **EC2 > Launch Templates**, clique em **Create launch template**.  
2. Configurações:  
   - **Launch template name:** `lab-app-launch-template`  
   - **Template version description:** `A web server for the load test app`  
   - **AMI:** selecione a AMI criada (`Web Server AMI`)  
   - **Instance type:** `t3.micro` (ou `t2.micro` se não disponível)  
   - **Key pair:** `Don't include in launch template`  
   - **Security group:** `Web Security Group`  
3. Clique em **Create launch template**.

---

## 4. Criando um Auto Scaling Group

O Auto Scaling Group ajusta automaticamente o número de instâncias conforme a demanda.

1. Em **Launch Templates**, selecione `lab-app-launch-template` e clique em **Create Auto Scaling group**.  
2. **Nome do grupo:** `Lab Auto Scaling Group`  
3. **Rede:**  
   - **VPC:** `Lab VPC`  
   - **Subnets:** escolha duas privadas (ex: `Private Subnet 1` e `Private Subnet 2`)  
4. **Balanceamento de carga:**  
   - **Attach to existing load balancer** → selecione `lab-target-group`  
   - **Health check type:** `ELB`  
5. **Tamanho do grupo:**  
   - **Desired capacity:** 2  
   - **Min size:** 2  
   - **Max size:** 4  
6. **Scaling policy:**  
   - **Target tracking scaling policy**  
   - **Metric type:** Average CPU Utilization  
   - **Target value:** 50%  
7. Adicione uma tag opcional:  
   - **Key:** `Name`  
   - **Value:** `Lab Instance`  
8. Clique em **Create Auto Scaling group**.  

O grupo agora iniciará automaticamente 2 instâncias em subnets privadas.

---

## 5. Verificando o Load Balancer

1. Em **EC2 > Target Groups**, abra `lab-target-group`.  
2. Confirme que as instâncias estejam **healthy** (status íntegro).  
3. Abra o **DNS do Load Balancer** em um navegador — o aplicativo deve responder, indicando que o tráfego está sendo balanceado.

---

## 6. Testando Auto Scaling

1. Em **CloudWatch > Alarms**, localize os alarmes criados automaticamente (`AlarmHigh` e `AlarmLow`).  
2. Gere carga no aplicativo (ex: usando funções internas do app de teste) para aumentar a utilização de CPU.  
3. Observe que o Auto Scaling adiciona instâncias adicionais automaticamente quando a CPU média excede 50%.

---

## 7. Encerrando a instância original

Se você criou uma instância apenas para gerar a AMI:

1. Em **EC2 > Instances**, selecione a instância original (`Web Server 1`).  
2. Escolha **Instance state > Terminate instance**.  

---

## Dicas e boas práticas

- Sempre use subnets privadas para instâncias de aplicação.  
- Utilize Load Balancer para distribuir tráfego e aumentar a tolerância a falhas.  
- Configure Auto Scaling para otimizar custos e performance.  
- Monitore métricas importantes via CloudWatch, como CPU, memória e tráfego de rede.  

---

## Referências

- [Amazon EC2 Auto Scaling – Getting Started](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)  
- [Getting Started with Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)  
- [AWS CLI Create AMI](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-image.html)  

---

