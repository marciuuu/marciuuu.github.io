---
title: "AWS Cloud Foundations (Parte 1): Fundamentos, Segurança e Redes na Prática"
date: 2026-12-28T14:00:00-03:00
draft: false
series: ["AWS Cloud Foundations"]
tags: ["aws", "cloud", "infraestrutura", "redes", "seguranca", "laboratorio"]
description: "Guia técnico e diário prático dos Módulos 1 a 5 e Labs 1 a 3 do AWS Academy Cloud Foundations: economia de nuvem, infraestrutura global, IAM, VPC e EC2."
summary: "Síntese técnica e registro prático dos Módulos 1 a 5 e dos laboratórios de IAM, VPC e EC2 do curso AWS Academy Cloud Foundations."
---

## 1. Contexto do Curso e Mudança de Mentalidade

Concluí em 28/12/2026 o curso **AWS Academy Cloud Foundations** (20 horas de carga horária, 10 módulos teóricos, 6 laboratórios práticos e 2 atividades guiadas), com 100% na avaliação final e emissão do Training Badge oficial.

Para quem vem do estudo tradicional de infraestrutura e redes *on-premises*, o principal ganho do curso não é decorar nomes de serviços, mas perceber o que muda quando a infraestrutura vira software:

- **Provisionamento sob demanda:** subir uma rede isolada com sub-redes em duas zonas físicas distintas, NAT Gateway e servidor web leva minutos via Console, CLI ou SDK — em vez de semanas comprando e cabeando switches e servidores.
- **Capacidade elástica em vez de estimativa estática:** não há necessidade de dimensionar hardware para o pior pico do ano e mantê-lo ocioso no restante do tempo.
- **Automação desde o primeiro boot:** scripts de *User Data*, políticas declarativas em JSON e firewalls lógicos vinculados a interfaces substituem grande parte da configuração manual repetitiva.

A trilha foi dividida em duas partes neste blog. Esta **Parte 1** cobre os Módulos 1 a 5 (fundamentos, economia, infraestrutura global, segurança e redes) junto aos **Laboratórios 1, 2 e 3**.

---

## 2. Economia de Nuvem e Modelos de Preço

Na nuvem pública, o cliente deixa de ser dono do hardware físico. A troca financeira central é sair de **CapEx** (despesa de capital antecipada com servidores, refrigeração e data center) para **OpEx** (despesa operacional variável conforme o consumo).

A precificação da AWS apoia-se em três princípios: **pague conforme o uso** (*pay-as-you-go*), **pague menos ao reservar** (compromissos de 1 ou 3 anos) e **pague menos por unidade ao usar mais** (descontos progressivos por volume e economias de escala). Nos três grandes vetores de cobrança:

- **Computação (EC2):** cobrada por hora ou segundo, conforme o tipo de instância.
- **Armazenamento (S3, EBS):** cobrado por GB armazenado.
- **Transferência de dados:** entrada na AWS geralmente é gratuita; saída para a internet é cobrada por GB.

Na análise de **TCO (Total Cost of Ownership)**, compara-se o custo real de operar *on-premises* (servidores, armazenamento, rede, energia, refrigeração, espaço físico e equipe operacional) com o equivalente na AWS.

### Modelos de Compra no Amazon EC2

| Modelo | Compromisso | Interrupção pela AWS | Melhor caso de uso |
| --- | --- | --- | --- |
| **On-Demand** | Nenhum | Não | Cargas curtas, protótipos, testes ininterruptos e picos imprevisíveis |
| **Reserved Instances (RI)** | 1 ou 3 anos | Não | Cargas contínuas e previsíveis de longo prazo (modalidades **AURI** *All Upfront*, **PURI** *Partial Upfront* e **NURI** *No Upfront*) |
| **Spot Instances** | Nenhum | Sim (com aviso prévio) | Processamento *batch*, cargas flexíveis e tolerantes a falhas que buscam o maior desconto |

> **Padrão prático de custo:** manter a carga base constante em *Reserved Instances* e absorver picos esporádicos com instâncias *On-Demand*.

Serviços como **Amazon VPC**, **AWS IAM**, **Auto Scaling**, **Elastic Beanstalk**, **CloudFormation** e **Cobrança Consolidada** não têm custo direto pelo serviço em si — paga-se pelos recursos subjacentes que eles criam (instâncias EC2, NAT Gateways, volumes EBS). Para governança financeira, o ecossistema inclui **AWS Organizations** (múltiplas contas em Unidades Organizacionais, fatura única e *Service Control Policies* — SCPs), **AWS Pricing Calculator** (estimativa prévia), **Cost Explorer** (análise histórica), **AWS Budgets** (alertas de orçamento) e **Cost and Usage Report (CUR)**. Os planos de suporte dividem-se em **Basic**, **Developer**, **Business** (24/7 + Trusted Advisor completo) e **Enterprise** (TAM dedicado e SLA de até 15 min para incidentes críticos).

---

## 3. Infraestrutura Global e Segurança

### Regiões, Zonas de Disponibilidade e Pontos de Presença

- **Regiões:** áreas geográficas físicas isoladas (como `us-east-1` na Virgínia do Norte ou `sa-east-1` em São Paulo). Cada Região contém **duas ou mais Zonas de Disponibilidade**. A escolha da Região impacta diretamente a latência e requisitos legais de residência de dados.
- **Zonas de Disponibilidade (AZs):** um ou mais data centers discretos com energia, refrigeração e conectividade independentes, interligados por links privados de baixa latência. Um data center físico nunca é compartilhado entre duas AZs, o que permite arquiteturas **Multi-AZ** com isolamento de falhas.
- **Pontos de Presença (PoPs / Edge Locations):** distribuídos globalmente (inclusive fora de áreas com Regiões) para cache e entrega de conteúdo de baixa latência via **Amazon CloudFront**.

### Modelo de Responsabilidade Compartilhada

| Camada | Responsável | Escopo |
| --- | --- | --- |
| **Segurança *da* nuvem** | **AWS** | Data centers físicos, manutenção de hardware, rede física e infraestrutura de virtualização |
| **Segurança *na* nuvem** | **Cliente** | Security Groups, criptografia de dados em repouso e em trânsito, SO/patches em EC2, configurações de aplicação e gestão de identidades/IAM |

### AWS IAM e Auditoria

O **AWS IAM** centraliza autenticação e autorização (acesso ao Console via usuário/senha e acesso programático via CLI/SDK com *Access Keys*):

- **IAM Users e Groups:** usuários individuais agrupados por função para herdar permissões de forma padronizada, sempre seguindo o princípio do menor privilégio.
- **IAM Roles (Funções):** identidades assumidas temporariamente por serviços (como EC2 ou Lambda) ou por contas externas via credenciais temporárias (AWS STS), evitando chaves fixas em código ou usuários permanentes para acessos temporários.
- **Políticas (JSON):** compostas por `Effect` (`Allow`/`Deny`), `Action` e `Resource`. Podem ser **Managed** (reutilizáveis entre vários usuários/grupos) ou **Inline** (vinculadas a uma única identidade).
- **Proteção da conta:** não usar o **Root User** no dia a dia, excluir suas chaves de acesso após o setup inicial e ativar **MFA** (autenticação multifator). Tarefas restritas ao *root* incluem ações de alto nível da conta, como alterar o plano do AWS Support.
- **AWS CloudTrail:** registra chamadas de API e atividades da conta para auditoria e governança (quem fez o quê, quando e de onde). Não atua como barreira de login (papel do MFA) nem como controle preventivo de contas (papel das SCPs no Organizations).

---

## 4. Redes na AWS

A **Amazon VPC (Virtual Private Cloud)** fornece uma rede virtual isolada dentro de uma Região. Para IPv4, o maior bloco CIDR permitido é `/16` (65.536 endereços) e a menor sub-rede suportada é `/28` (16 endereços, dos quais **11 são utilizáveis**, pois a AWS reserva 5 IPs em cada sub-rede).

### Sub-redes e Gateways

O que define se uma sub-rede é **pública** ou **privada** não é o nome nem a faixa CIDR, mas o destino da rota padrão (`0.0.0.0/0`) em sua **Route Table**:

- **Internet Gateway (IGW):** anexado à VPC (1 por VPC), permite comunicação bidirecional com a internet. Uma sub-rede cuja tabela de rotas aponta `0.0.0.0/0` para o IGW é pública.
- **NAT Gateway:** provisionado em uma sub-rede pública, permite que instâncias em **sub-redes privadas** iniciem conexões de saída para a internet (como download de pacotes) sem aceitar conexões iniciadas de fora para dentro.

Na borda de rede e conectividade complementar, entram **Amazon Route 53** (DNS gerenciado), **Amazon CloudFront** (CDN nos Edge Locations) e **AWS Direct Connect** (link físico dedicado entre o ambiente *on-premises* e a AWS).

### Security Groups vs. Network ACLs (NACLs)

| Critério | Security Group | Network ACL (NACL) |
| --- | --- | --- |
| **Camada de atuação** | Instância (interface de rede / ENI) | Sub-rede |
| **Estado** | **Stateful** (tráfego de retorno liberado automaticamente) | **Stateless** (entrada e saída avaliadas separadamente) |
| **Tipos de regra** | Apenas **Allow** (nega tudo implicitamente por padrão) | **Allow** e **Deny** explícitos |
| **Avaliação** | Avalia todas as regras antes de decidir | Avalia em ordem numérica crescente (primeira correspondência vence) |

---

## 5. Na Prática: Labs 1, 2 e 3

### Lab 1 — Introdução ao AWS IAM

- **Cenário:** aplicar o princípio do menor privilégio na região `us-east-1`, distribuindo três usuários existentes (`user-1`, `user-2`, `user-3`) em grupos com permissões distintas e validando o acesso efetivo no Console.
- **O que foi configurado:**
  - `user-1` → grupo `S3-Support` com a política gerenciada `AmazonS3ReadOnlyAccess`.
  - `user-2` → grupo `EC2-Support` com a política gerenciada `AmazonEC2ReadOnlyAccess`.
  - `user-3` → grupo `EC2-Admin` com *Inline Policy* permitindo visualizar e interromper instâncias EC2.
  - Login validado via URL específica do IAM (`https://<ACCOUNT_ID>.signin.aws.amazon.com/console`) testando leitura de buckets S3 (`user-1`), visualização bloqueada para *Stop* na instância `LabHost` (`user-2`) e interrupção bem-sucedida da `LabHost` (`user-3`).

![Grupos de usuários do IAM configurados no Lab 1](/images/aws-cloud-foundations/lab-1-iam-grupos.png)

- **Aprendizado prático:** ver alertas de `Acesso negado` no painel do IAM ou do EC2 ao logar com contas restritas não é erro de configuração — é a confirmação visual de que o menor privilégio está funcionando. Além disso, o EC2 é regional: conferir a região ativa (`us-east-1`) evita falsos alarmes de recursos "sumidos".

### Lab 2 — Construção de VPC e Servidor Web

- **Cenário:** projetar uma VPC customizada em duas Zonas de Disponibilidade (`us-east-1a` e `us-east-1b`) com segmentação público/privada, NAT Gateway e um servidor web provisionado automaticamente via *User Data*.
- **O que foi configurado:**
  - **VPC:** `lab-vpc` com bloco CIDR `10.0.0.0/16` (DNS hostnames e resolution habilitados).
  - **Sub-redes em `us-east-1a`:** `lab-subnet-public1-us-east-1a` (`10.0.0.0/24`) e `lab-subnet-private1-us-east-1a` (`10.0.1.0/24`).
  - **Sub-redes em `us-east-1b`:** `lab-subnet-public2` (`10.0.2.0/24`) e `lab-subnet-private2` (`10.0.3.0/24`).
  - **Roteamento:** `lab-rtb-public` associada às duas sub-redes públicas apontando para o **Internet Gateway**; `lab-rtb-private1-us-east-1a` associada às duas sub-redes privadas com rota `0.0.0.0/0` apontando para o **NAT Gateway** zonal (`nat-0027bd0003af284c2`).
  - **Firewall:** `Web Security Group` na `lab-vpc` liberando entrada **HTTP (TCP/80)** para `0.0.0.0/0`.
  - **Instância EC2:** `Web Server 1` (`t2.micro`, Amazon Linux 2023, key pair `vockey`) na `lab-subnet-public2`, com IP privado `10.0.2.88` e script *User Data* instalando Apache (`httpd`), PHP, MariaDB e a aplicação `lab-app.zip`.

![Tabela de rotas privada da lab-vpc apontando para o NAT Gateway](/images/aws-cloud-foundations/lab-2-vpc-route-table-privada.png)

![Validação da aplicação web rodando na instância Web Server 1 em us-east-1b](/images/aws-cloud-foundations/lab-2-web-server-validacao.png)

- **Aprendizado prático:** o assistente de criação de VPC cria a base rapidamente, mas expandir para a segunda AZ exigiu associar explicitamente as novas sub-redes às tabelas de rotas corretas. Sem essa associação, a sub-rede herdaria a tabela principal sem saída configurada.

### Lab 3 — Introdução ao Amazon EC2

- **Cenário:** cobrir o ciclo de vida operacional de uma instância EC2 — lançamento com script de inicialização, monitoramento, liberação de firewall, redimensionamento vertical de CPU/RAM e disco, consulta de cotas e testes de proteção.
- **O que foi configurado:**
  - **Instância:** `Web Server` (`i-038846395fe7987a9`, Amazon Linux 2023, `IMDSv2 Required`, key pair `vockey`) na `Lab VPC` / `PublicSubnet1`, com **Termination Protection** ativada e *User Data* subindo o Apache com a página `Hello From Your Web Server!`.
  - **Monitoramento:** validação dos *Status Checks* (2/2 aprovados), métricas básicas do CloudWatch (5 min), *System Log* e captura de tela da instância.
  - **Security Group:** o acesso inicial ao IP público (`54.242.154.50`) expirou porque o `Web Server security group` nasceu sem regras de entrada. Após liberar **HTTP (TCP/80)** para `0.0.0.0/0`, a página respondeu normalmente.
  - **Redimensionamento e proteções:** instância parada para upgrade de `t2.micro` para `t2.small`, volume EBS raiz expandido de `8 GiB` para `10 GiB` e ativação de **Stop Protection** (`disableApiStop`), validada com uma tentativa bloqueada de interrupção antes de desabilitá-la e parar a máquina.
  - **Service Quotas:** verificação da cota `Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances` (cota aplicada: `256`, padrão AWS: `5`, utilização: `1`).

![Resumo da instância EC2 Web Server no console da AWS](/images/aws-cloud-foundations/lab-3-ec2-resumo-instancia.png)

- **Aprendizado prático:** parar (*Stop*) uma instância sem Elastic IP mantém o **IPv4 privado** (`10.0.1.9`), mas altera o **IPv4 público** ao reiniciar (mudou de `54.242.154.50` para `100.52.252.100`). Outro detalhe real de teste: navegadores endurecidos (como LibreWolf) forçam HTTPS na porta 443 por padrão — quando o laboratório expõe apenas a porta 80, é preciso especificar `http://` explicitamente.

---

Na **Parte 2** desta série (Armazenamento, Bancos de Dados, Elasticidade e Serverless), que será publicada em breve, avanço para os Módulos 6 a 10 e os laboratórios de EBS, RDS, Auto Scaling, Lambda e Elastic Beanstalk.
