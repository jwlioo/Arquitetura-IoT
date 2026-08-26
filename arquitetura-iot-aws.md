# Arquitetura IoT na AWS: Mobile + MQTT + Node-RED

**Dupla:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ e \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
**Disciplina:** Computação em Nuvem
**Data:** 25/08/2026

\---

## 1\. Hospedagem do Node-RED (IaaS vs. Containers)

Optamos por hospedar o Node-RED **em container Docker sobre uma instância EC2**, e não instalá-lo diretamente no sistema operacional (IaaS "pura"). A justificativa é:

* **Portabilidade e isolamento:** o container empacota o Node-RED e suas dependências (Node.js, módulos `node-red-contrib-\*`), evitando conflitos de versão com outros serviços que rodem na mesma instância.
* **Facilidade de recuperação:** se o fluxo travar ou a imagem precisar ser atualizada, basta subir um novo container a partir da mesma imagem, sem reconfigurar o SO do zero.
* **Ainda usamos IaaS por baixo:** a EC2 continua sendo necessária porque é ela quem fornece a VM (CPU, RAM, rede) onde o Docker Engine roda — ou seja, combinamos IaaS (a instância) com a camada de containers por cima.

**Tipo de instância e SO sugeridos:**

* Instância: **t3.small** (2 vCPUs, 2 GiB RAM) para começar — suficiente para o Node-RED e um volume moderado de fluxos/mensagens. Pode escalar para `t3.medium` se o número de sensores crescer.
* Sistema operacional: **Amazon Linux 2023**, por ser otimizado para AWS, ter suporte oficial e já vir com boa integração com CloudWatch e IAM Roles, facilitando permissões futuras (ex: publicar logs).

**Persistência dos fluxos (evitar perda ao reiniciar o container):**
O Node-RED guarda seus fluxos, credenciais e configurações na pasta `/data` dentro do container. Se o container for destruído sem persistência, tudo se perde. Para evitar isso:

* Usamos um **volume Docker mapeado** (`-v /home/ec2-user/node-red-data:/data`) apontando para um diretório no disco da EC2 (EBS).
* Como o EBS é um volume persistente (independente do ciclo de vida do container), mesmo que o container seja recriado, os dados em `/data` continuam intactos.
* Como reforço, fazemos **snapshot periódico do EBS** (backup), garantindo recuperação mesmo em caso de falha da instância inteira.

\---

## 2\. Broker MQTT na AWS

|Critério|Opção A – Mosquitto em EC2 (IaaS)|Opção B – AWS IoT Core (PaaS/Gerenciado)|
|-|-|-|
|Custo|Custo fixo da instância EC2 (roda 24/7, independente do tráfego)|Cobrança por mensagem/conexão — pode ser mais barato em baixa escala e mais caro em alta escala|
|Manutenção|Equipe precisa atualizar SO, patches de segurança, escalonar manualmente, configurar TLS/certificados|AWS cuida da disponibilidade, escalabilidade e atualizações do broker|
|Responsabilidade compartilhada|Nós somos responsáveis pelo SO, pelo Docker, pela aplicação **e** pela segurança do broker|AWS responde pela infraestrutura e pelo broker; nós ficamos responsáveis apenas pela configuração de políticas IoT, certificados dos dispositivos e regras de roteamento|
|Escalabilidade|Manual (trocar tipo de instância, configurar load balancer)|Automática, nativa do serviço|
|Integração AWS|Precisa configurar manualmente (SDKs, regras customizadas)|Integração nativa com Lambda, DynamoDB, SNS, regras de IoT (IoT Rules) para acionar alertas no app mobile|

**Escolha da dupla: Opção B — AWS IoT Core.**

Justificativa: como o objetivo é monitoramento industrial em tempo real, com múltiplos sensores/CLPs e um app mobile consumindo alertas, preferimos reduzir a carga operacional da equipe. O AWS IoT Core já entrega broker MQTT gerenciado, autenticação por certificado X.509 (mais seguro que usuário/senha em um Mosquitto autoadministrado), escalabilidade automática e integração direta com **IoT Rules** para disparar notificações (SNS) para o app mobile sem precisarmos programar essa ponte manualmente. O custo por mensagem é aceitável nesta escala (monitoramento industrial, não big data de milhões de eventos por segundo), e o modelo de responsabilidade compartilhada libera a dupla para focar na lógica de negócio (fluxos no Node-RED) em vez de manter o broker no ar.

\---

## 3\. Segurança e Rede (Firewall \& Regiões)

**Região escolhida: `sa-east-1` (São Paulo).**

Motivo: os sensores/CLPs e os operadores (app mobile) estão fisicamente no Brasil, então hospedar em São Paulo reduz a **latência** de forma significativa em relação a `us-east-1` (N. Virgínia) — importante para um sistema de alertas em tempo real, onde atrasos podem significar reação tardia a uma falha industrial. O custo em `sa-east-1` costuma ser um pouco mais alto que em `us-east-1`, mas consideramos que o ganho de latência e a conformidade com a operação local (dados sensíveis de planta industrial permanecendo no país) compensam a diferença de preço.

**Regras de entrada (Inbound Rules) no Security Group:**

|Porta|Protocolo|Origem sugerida|Finalidade|
|-|-|-|-|
|22|TCP|IP fixo da equipe/VPN|Acesso SSH administrativo à EC2|
|1880|TCP|IP da equipe ou via VPN/Load Balancer com HTTPS|Acesso ao editor web do Node-RED (idealmente não deixar aberto para `0.0.0.0/0`)|
|443|TCP|`0.0.0.0/0` (ou restrito ao IP do app/CDN)|HTTPS, caso o dashboard do Node-RED ou uma API fique exposta publicamente através de um Load Balancer/Certificado TLS|
|8883|TCP|Apenas se optássemos pelo Mosquitto próprio|MQTT sobre TLS (não usada nesta arquitetura, pois o AWS IoT Core não exige abrir porta de entrada — os dispositivos se conectam "de fora para dentro" via internet gerenciada pela AWS)|

Observação importante: como escolhemos o **AWS IoT Core**, não precisamos abrir a porta MQTT (8883) no Security Group da nossa EC2, pois o broker não roda mais nela — ele é um serviço gerenciado pela AWS. Isso já reduz a superfície de ataque da nossa instância, que passa a expor apenas o necessário para administração (22) e acesso ao Node-RED (1880/443).

\---

## 4\. Diagrama da Solução

```
 ┌────────────────┐        MQTT/TLS        ┌────────────────────────┐
 │  Sensores/CLP   │ ─────────────────────► │   AWS IoT Core (PaaS)   │
 │ (chão de fábrica)│                        │  Broker MQTT gerenciado │
 └────────────────┘                        └───────────┬────────────┘
                                                          │ IoT Rule
                                                          │ (encaminha dados)
                                                          ▼
                                          ┌───────────────────────────────┐
                                          │   EC2 (sa-east-1) + Docker     │
                                          │   Node-RED (processa regras,   │
                                          │   gera alertas, dashboard)     │
                                          │   Volume EBS -> /data          │
                                          └───────────────┬────────────────┘
                                                            │ HTTPS / Push (SNS)
                                                            ▼
                                          ┌───────────────────────────────┐
                                          │        App Mobile              │
                                          │  (operadores recebem alertas   │
                                          │   em tempo real)               │
                                          └───────────────────────────────┘
```

**Onde entra a AWS:** o AWS IoT Core recebe os dados brutos dos sensores via MQTT; uma regra de IoT (IoT Rule) encaminha essas mensagens para o Node-RED (rodando em container Docker na EC2), que aplica a lógica de negócio (limites, alarmes, correlação de dados); por fim, o Node-RED dispara notificações (via SNS ou API própria) que chegam ao app mobile dos operadores.

\---

## Conclusão

A arquitetura combina **IaaS (EC2)** para o processamento customizado (Node-RED, containerizado com Docker e persistência via volume EBS) com **PaaS (AWS IoT Core)** para a parte que exige alta disponibilidade e escalabilidade nativa (o broker MQTT), reduzindo a responsabilidade operacional da equipe. A escolha da região `sa-east-1` prioriza a latência para a operação local, e as regras de Security Group foram desenhadas para minimizar a superfície exposta, já que o tráfego MQTT dos dispositivos não passa mais diretamente pela nossa instância EC2.

