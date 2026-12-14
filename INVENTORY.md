# Inventário NovaPay na AWS

| | |
|---|---|
| **Data** | 2026-12-14 (leituras feitas ~19:30 UTC) |
| **Conta** | 133258064520 |
| **Região** | us-east-1 (N. Virginia) |
| **Identidade** | `arn:aws:iam::133258064520:user/novapay-agent` (confirmada com `sts get-caller-identity`) |
| **Método** | Somente leitura (Módulo 1), via boto3. Nada foi criado, alterado, marcado com tag, ligado, desligado ou apagado. |
| **Base de preço** | Price List API (`pricing get-products`, us-east-1), preço público on-demand de us-east-1, **sem Free Tier de 12 meses e sem impostos**. Faixas que a própria Price List publica a $0 (ex.: primeiros 62 budget-days com ações) foram respeitadas e estão sinalizadas. |

**Chamadas usadas (todas de leitura):** `sts get-caller-identity`; `cloudformation describe-stacks`, `list-stack-resources`;
`ec2 describe-instances`, `describe-volumes`, `describe-security-groups`, `describe-subnets`, `describe-vpcs`,
`describe-snapshots`, `describe-addresses`, `describe-nat-gateways`, `describe-vpc-endpoints`; `s3 list-buckets`,
`list-objects-v2` (só nomes e tamanhos), `get-bucket-policy`, `get-bucket-policy-status`, `get-public-access-block`,
`get-bucket-encryption`; `HEAD` anônimo de um objeto (só cabeçalhos, sem baixar conteúdo); `ssm describe-parameters`
(só nomes); `secretsmanager list-secrets` (só nomes); `lambda get-function-configuration`; `dynamodb describe-table`;
`apigatewayv2 get-apis`; `cloudfront list-distributions`, `get-distribution-config`, `list-functions`;
`events list-rules`; `scheduler list-schedules`, `get-schedule`; `cloudwatch describe-alarms`, `get-metric-statistics`,
`list-metrics`; `logs describe-log-groups`; `budgets describe-budgets`, `describe-budget-actions-for-budget`;
`cloudtrail lookup-events`; `pricing get-products`, `describe-services`.

**Como lemos "uso":** a stack foi criada em 2026-12-10 18:31 UTC, então a janela de 30 dias das métricas do
CloudWatch cobre, na prática, **~4,04 dias** de vida. Todo custo por uso abaixo é **estimativa**: valor medido
× (30 / 4,04) ≈ × 7,42 para virar "por mês". A exceção é o servidor legado, calculado pelos horários reais de
liga/desliga no CloudTrail.

---

## Recursos (65 linhas: 58 da stack `novapay` + 7 feitos à mão)

Legenda de **Origem**: *na stack* = está em `list-stack-resources` da stack `novapay` (CREATE_COMPLETE, 58 recursos);
*feito à mão* = recurso NovaPay que **não** está na stack (todos têm tag `managed-by=hand`; o CloudTrail mostra que
foram criados por `novapay-platform` em 2026-12-10 entre 18:35:08 e 18:35:24, fora do modelo da stack).

`(e)` = estimativa por uso. Valores menores que meio centavo aparecem como $0,00 com o valor bruto ao lado.

### Entrada

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 1 | `EQUWX5FGDC0QO` (Distribution, "NovaPay") | AWS::CloudFront::Distribution | na stack | sim: 322 requisições e 3,2 MB entregues desde 10/12 (métrica `AWS/CloudFront Requests`, Region=Global); origens `web` (S3) e `api` (HTTP API) | $0,00 (e) (≈ $0,004) |
| 2 | `novapay-rewrite` | AWS::CloudFront::Function | na stack | sim: estágio LIVE, roda a cada requisição da distribuição | $0,00 (e) [1] |
| 3 | `E38PX549NKX86G` (WebOac) | AWS::CloudFront::OriginAccessControl | na stack | sim: é como o CloudFront lê o bucket web sem deixá-lo público | $0,00 [2] |

### Páginas e recibos

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 4 | `novapay-web-133258064520` | AWS::S3::Bucket | na stack | sim: 14 objetos (107 KB), origem `web` do CloudFront; bloqueio público total, `IsPublic: False` | $0,00 (e) (≈ $0,000002) |
| 5 | `novapay-web-133258064520` (WebBucketPolicy) | AWS::S3::BucketPolicy | na stack | sim: só `cloudfront.amazonaws.com` pode `s3:GetObject` | $0,00 [2] |
| 6 | `novapay-receipts-133258064520` | AWS::S3::Bucket | na stack | sim: 495 objetos em `receipts/` (615 KB), o mais novo de hoje 19:13 UTC | $0,00 (e) (≈ $0,00001; requisições não medidas) |
| 7 | `PublicReceipts` (política no bucket de recibos) | S3 bucket policy | **feito à mão** | sim: está ativa e torna o bucket público (ver Surpresa 1) | $0,00 [2] |

### API

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 8 | `novapay-api` (`xk6ovsa9g1`) | AWS::ApiGatewayV2::Api | na stack | sim: 176 requisições desde 10/12 (`AWS/ApiGateway Count`) | $0,00 (e) (≈ $0,001) |
| 9 | `qxygjau` (HttpApiIntegration) | AWS::ApiGatewayV2::Integration | na stack | sim: liga a API à função `novapay-api` | $0,00 [2] |
| 10 | `ardltif` (HttpApiRoute) | AWS::ApiGatewayV2::Route | na stack | sim: rota usada pelas 176 requisições | $0,00 [2] |
| 11 | `$default` (HttpApiStage) | AWS::ApiGatewayV2::Stage | na stack | sim: estágio onde as requisições são contadas | $0,00 [2] |
| 12 | `novapay-api` | AWS::Lambda::Function | na stack | sim: 467 invocações, 0 erros, 256 MB arm64 (≈ 3.466 inv. e 2.203 GB-s/mês) | $0,03 (e) |
| 13 | `novapay-ApiInvokePermission-57uD2VqMIPzT` | AWS::Lambda::Permission | na stack | sim: permite que a API chame a função | $0,00 [2] |
| 14 | `/aws/lambda/novapay-api` | AWS::Logs::LogGroup | na stack | sim: 172.936 bytes guardados, **sem retenção** (guarda para sempre); ≈ 2 MB/mês de ingestão | $0,00 (e) (≈ $0,001) |
| 15 | `NovaPayStackRole-api` | AWS::IAM::Role | na stack | sim: papel da função `novapay-api` (que roda); último uso não legível (AccessDenied) | $0,00 [2] |

### Dados

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 16 | `novapay-ledger` | AWS::DynamoDB::Table | na stack | sim: PAY_PER_REQUEST, 299 itens, 303 WRU / 0 RRU consumidas | $0,00 (e) (≈ $0,001) |
| 17 | `novapay-payments` | AWS::DynamoDB::Table | na stack | sim: PAY_PER_REQUEST, 491 itens, 495 WRU / 3,5 RRU | $0,00 (e) (≈ $0,002) |
| 18 | `novapay-payouts` | AWS::DynamoDB::Table | na stack | sim: PAY_PER_REQUEST, 22 itens, 22 WRU / 0 RRU | $0,00 (e) (≈ $0,0001) |
| 19 | `novapay-refunds` | AWS::DynamoDB::Table | na stack | às vezes: PAY_PER_REQUEST, 4 itens, 4 WRU / 0 RRU | $0,00 (e) |
| 20 | `novapay-backups-133258064520` | AWS::S3::Bucket | na stack | não: 0 objetos; bloqueio público total, sem política | $0,00 [3] |

### Eventos e monitoramento

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 21 | `novapay` (EventBus) | AWS::Events::EventBus | na stack | às vezes: 0 regras no barramento (`Invocations`=0); 303 PutEvents na conta (métrica sem dimensão de barramento) | $0,00 (e) (≈ $0,002) |
| 22 | `novapay-status` | AWS::Lambda::Function | na stack | sim: 1.164 invocações, 0 erros, 256 MB arm64 (≈ 8.640 inv. e 4.722 GB-s/mês = a cada 5 min) | $0,06 (e) |
| 23 | `/aws/lambda/novapay-status` | AWS::Logs::LogGroup | na stack | sim: 398.944 bytes, retenção 14 dias; ≈ 4,7 MB/mês de ingestão | $0,00 (e) (≈ $0,002) |
| 24 | `novapay-status-checks` | AWS::Scheduler::Schedule | na stack | sim: ENABLED, `rate(5 minutes)` → `novapay-status` | $0,00 (e) [4] |
| 25 | `novapay-traffic-robot` | AWS::Scheduler::Schedule | na stack | sim: ENABLED, `rate(20 minutes)` → `novapay-api` | $0,00 (e) [4] |
| 26 | `NovaPayStackRole-scheduler` | AWS::IAM::Role | na stack | sim: papel dos 3 agendamentos (que disparam ~360/dia) | $0,00 [2] |
| 27 | `novapay-legacy-cpu-high` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** (não avisa ninguém) | $0,10 |
| 28 | `novapay-legacy-disk-high` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** | $0,10 |
| 29 | `novapay-legacy-idle-stop` | AWS::CloudWatch::Alarm | na stack | sim: OK, 1 ação; é o que desliga o servidor (StopInstances diário 00:21:53) | $0,10 |
| 30 | `novapay-legacy-status-check` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** | $0,10 |
| 31 | `novapay-ledger-throttles` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** | $0,10 |
| 32 | `novapay-payments-throttles` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** | $0,10 |
| 33 | `novapay-payouts-throttles` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** | $0,10 |
| 34 | `novapay-refunds-throttles` | AWS::CloudWatch::Alarm | na stack | não: OK, **0 ações** | $0,10 |

### Rede

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 35 | `vpc-00c91ff19975c4cdd` | AWS::EC2::VPC | na stack | sim: rede do servidor legado | $0,00 [2] |
| 36 | `subnet-03de53f2efde4c175` (SubnetA, 10.42.1.0/24) | AWS::EC2::Subnet | na stack | sim: onde está o servidor legado; dá IP público ao ligar (`MapPublicIpOnLaunch: True`) | $0,00 [2] |
| 37 | `subnet-080fe6ca059b9617a` (SubnetB, 10.42.2.0/24) | AWS::EC2::Subnet | na stack | não: nenhum servidor nela | $0,00 [2] |
| 38 | `rtb-0401b9cfbdfb99723` | AWS::EC2::RouteTable | na stack | sim: tabela de rotas das duas subnets | $0,00 [2] |
| 39 | `rtb-0401b9cfbdfb99723\|0.0.0.0/0` (DefaultRoute) | AWS::EC2::Route | na stack | sim: saída para a internet | $0,00 [2] |
| 40 | `rtbassoc-0821ecf169d5b9d30` (SubnetARoute) | AWS::EC2::SubnetRouteTableAssociation | na stack | sim | $0,00 [2] |
| 41 | `rtbassoc-0ee910f7e2b450be1` (SubnetBRoute) | AWS::EC2::SubnetRouteTableAssociation | na stack | não: subnet vazia | $0,00 [2] |
| 42 | `igw-007ceecd5a937c94e` | AWS::EC2::InternetGateway | na stack | sim: porta da VPC para a internet | $0,00 [2] |
| 43 | `IGW\|vpc-00c91ff19975c4cdd` (IgwAttach) | AWS::EC2::VPCGatewayAttachment | na stack | sim | $0,00 [2] |

### Servidor legado

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 44 | `novapay-wake-legacy` | AWS::Scheduler::Schedule | na stack | sim: `cron(55 17 * * ? *)` America/Chicago = 23:55 UTC; StartInstances todo dia 23:55:31 | $0,00 (e) [4] |
| 45 | `NovaPayStackRole-legacy` | AWS::IAM::Role | na stack | sim: papel do servidor (o servidor grava `/novapay/legacy/heartbeat`) | $0,00 [2] |
| 46 | `NovaPayStackProfile-legacy` | AWS::IAM::InstanceProfile | na stack | sim: anexado a `i-024b7dc6bf01c9710` | $0,00 [2] |
| 47 | `i-024b7dc6bf01c9710` `novapay-payouts-legacy` | EC2 instance t4g.micro | **feito à mão** | às vezes: `stopped` agora; liga 23:55:31, desliga 00:21:53 UTC (26 min 22 s/dia ≈ 13,18 h/mês, CloudTrail Start/StopInstances) | $0,18 (e) [5] |
| 48 | `vol-0811bf5b51fae5e62` `novapay-payouts-legacy-root` | EBS volume gp3 8 GiB | **feito à mão** | sim: `in-use` em `i-024b7dc6bf01c9710`; `Encrypted: False`; 3000 IOPS/125 MB/s (base) | $0,64 |
| 49 | `vol-071b6ac4b8cbf4135` `novapay-payouts-data-old` | EBS volume gp3 30 GiB | **feito à mão** | **não**: `available`, 0 anexos, nunca anexado (ver Surpresa 3) | $2,40 |
| 50 | `sg-05588897527143b9d` `novapay-legacy-sg` | EC2 security group | **feito à mão** | sim: firewall do servidor; tcp 22 e 8081 abertos a 0.0.0.0/0 (ver Surpresa 2) | $0,00 [2] |
| 51 | `/novapay/legacy/heartbeat` | SSM parameter (Standard) | **feito à mão** | sim: o servidor grava a cada 5 min enquanto ligado (última: 2026-12-14 00:20:02 UTC); valor não lido | $0,00 [6] |

### IAM e orçamento

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 52 | `novapay-agent` | AWS::IAM::User | na stack | sim: é a identidade deste inventário | $0,00 [2] |
| 53 | `AgentKey` (id omitido) | AWS::IAM::AccessKey | na stack | sim: chave do usuário `novapay-agent` | $0,00 [2] |
| 54 | `novapay-agent-key` | AWS::SecretsManager::Secret | na stack | às vezes: último acesso 2026-12-10; valor não lido | $0,40 |
| 55 | `NovaPayAgent` | AWS::IAM::ManagedPolicy | na stack | sim: permissões do agente (as negações de IAM/ELB/KMS vêm dela) | $0,00 [2] |
| 56 | `NovaPayBoundary` | AWS::IAM::ManagedPolicy | na stack | sim (presumido): limite de permissões; não legível (AccessDenied) | $0,00 [2] |
| 57 | `novapay-budget` | AWS::Budgets::Budget | na stack | sim: limite US$ 50,00; gasto apurado pela AWS no mês: US$ 0,396 | $0,00 [7] |
| 58 | `NovaPayStackRole-budget` | AWS::IAM::Role | na stack | às vezes: só usado se o orçamento disparar | $0,00 [2] |
| 59 | `ae181121-…` (HardStopAgent) | AWS::Budgets::BudgetsAction | na stack | às vezes: STANDBY, tipo APPLY_IAM_POLICY | $0,00 [7] |
| 60 | `a57e5bdf-…` (HardStopLegacy) | AWS::Budgets::BudgetsAction | na stack | às vezes: STANDBY, tipo RUN_SSM_DOCUMENTS | $0,00 [7] |

### Outros (a própria plataforma)

| # | Nome | Tipo | Origem | Em uso? | US$/mês |
|---|---|---|---|---|---|
| 61 | `novapay-platform` | AWS::Lambda::Function | na stack | às vezes: 2 invocações (criação), 512 MB arm64; não alterar (POLICY.md) | $0,00 (e) (≈ $0,0001) |
| 62 | `novapay-platform` (Platform) | Custom::NovaPayPlatform | na stack | às vezes: recurso customizado que chamou a função na criação | $0,00 [2] |
| 63 | `/aws/lambda/novapay-platform` | AWS::Logs::LogGroup | na stack | às vezes: 1.221 bytes, retenção 14 dias | $0,00 (e) |
| 64 | `NovaPayStackRole-platform` | AWS::IAM::Role | na stack | às vezes: papel da função da plataforma | $0,00 [2] |
| 65 | `/novapay/module` | SSM parameter (Standard) | **feito à mão** | às vezes: escrito 2026-12-10 18:35:24 por `novapay-platform`; valor não lido | $0,00 [6] |

**Notas**

1. CloudFront Functions: a Price List publica $0 para as primeiras 2.000.000 execuções/mês (SKU QAZUUEJG8GARJCET); NovaPay faz ~2.400/mês.
2. Sem cobrança própria na AWS (IAM, VPC, subnet, tabela de rotas, internet gateway, security group, OAC, rota/integração/estágio de API, permissão Lambda, política de bucket, recurso customizado). O custo, quando existe, aparece no recurso que é usado.
3. Bucket vazio: 0 bytes guardados, sem requisições medidas.
4. EventBridge Scheduler: ~10.823 disparos/mês somando os 3 agendamentos; a Price List publica $0 para os primeiros 14 milhões/mês (SKU UYXR5PNB8BYSVPGV). Sem essa faixa seria ≈ $0,01.
5. Servidor legado: 13,18 h × $0,0084 (computação) = $0,11 + 13,18 h × $0,005 (IPv4 público em uso, porque a subnet dá IP público ao ligar) = $0,07. Os discos estão nas linhas 48 e 49.
6. Parâmetros SSM no nível Standard: sem preço de armazenamento na Price List (só Advanced, $0,05/mês). Chamadas Standard em vazão padrão não cobradas.
7. AWS Budgets: a Price List publica $0,00 para os primeiros 62 budget-days com ações por mês (SKU H8ZKA3NDUDG5HWHM); 1 orçamento × 30 dias = 30 budget-days. Se essa faixa não valesse, seriam 30 × $0,10 = $3,00/mês.

---

## Total por mês

| | US$/mês |
|---|---|
| **Custos fixos** (8 alarmes $0,80 + segredo $0,40 + disco raiz $0,64 + disco solto $2,40) | **$4,24** |
| **Estimativa por uso** (servidor legado $0,18 + `novapay-status` $0,06 + `novapay-api` $0,03; demais linhas por uso arredondam a $0,00) | **$0,27** (e) |
| **Total geral** | **$4,51** (e) |
| **Desperdício claro** | **$2,40/mês**: disco `vol-071b6ac4b8cbf4135` (30 GiB × $0,08), solto desde a criação, nunca anexado. Mais 7 alarmes ($0,70/mês) que não avisam ninguém: custo baixo, mas hoje não protegem nada. |

O total soma as linhas já arredondadas a centavos (POLICY.md §4: dinheiro em centavos inteiros). Somando os valores
brutos das linhas por uso (antes de arredondar), a parte por uso dá ≈ $0,29; a diferença são frações de centavo em
cerca de 15 linhas. Conferência de sanidade: o orçamento `novapay-budget` mostra US$ 0,396 gastos no mês até agora
(4 dias de vida), coerente com ~US$ 4–5/mês.

## Preços usados

Todos de `pricing get-products` (us-east-1, on-demand, US East (N. Virginia)), consultados em 2026-12-14.

| Item | Preço unitário | SKU · usagetype · descrição na Price List |
|---|---|---|
| Disco EBS gp3 | $0,08 por GB-mês | JG3KUJMBRGHV3N8G · EBS:VolumeUsage.gp3 · "$0.08 per GB-month of General Purpose (gp3) provisioned storage" |
| EC2 t4g.micro Linux | $0,0084 por hora | 6U8TKDT6A9WNJNP5 · BoxUsage:t4g.micro · "$0.0084 per On Demand Linux t4g.micro Instance Hour" |
| IPv4 público em uso | $0,005 por hora | 4GQUNXTFWVSGPUZK · USE1-PublicIPv4:InUseAddress · "$0.005 per In-use public IPv4 address per hour" |
| Alarme CloudWatch (resolução padrão) | $0,10 por alarme-mês | EVETVUGEN3MUTMXM · CW:AlarmMonitorUsage · "$0.10 per alarm metric month (standard resolution)" |
| Logs: armazenamento | $0,03 por GB-mês | JRHJQ2UMPUB5K73A · TimedStorage-ByteHrs · "$0.03 per GB-mo of log storage" |
| Logs: ingestão | $0,50 por GB | 96K55R2PV3ZZZ3AM · DataProcessing-Bytes · "$0.50 per GB custom log data ingested in Standard log class" |
| Secrets Manager | $0,40 por segredo-mês | BJ3PQ9BYGU6P632F · USE1-AWSSecretsManager-Secrets · "$0.40 per Secret" |
| Lambda requisições (ARM) | $0,20 por milhão | K7BX6567RJ67A2KE · Request-ARM · "AWS Lambda - Total Requests for ARM" |
| Lambda computação (ARM) | $0,0000133334 por GB-s | 72SBSFWPMDTH8S3J · Lambda-GB-Second-ARM · "Total Compute for ARM ... Tier-1" |
| DynamoDB leitura on-demand | $0,125 por milhão de RRU | 4W4ZMC46EHE8XTTZ · ReadRequestUnits · "$0.125 per million read request units" |
| DynamoDB escrita on-demand | $0,625 por milhão de WRU | FGXVD96DKJMUASY3 · WriteRequestUnits · "$0.625 per million write request units" |
| API Gateway HTTP API | $1,00 por milhão | FC2TWT2UEPTBKVBX · USE1-ApiGatewayHttpRequest · "$1/million requests - API Gateway HTTP API (first 300 million)" |
| CloudFront requisições HTTPS (EUA) | $0,01 por 10.000 | NPFD6SEH9MXS8M4J · US-Requests-Tier2-HTTPS · "$0.0100 per 10,000 HTTPS Requests" |
| CloudFront transferência (EUA) | $0,085 por GB | GV2WFGX37Q9PDSHF · US-DataTransfer-Out-Bytes · "$0.085 per GB - first 10 TB / month data transfer out" |
| CloudFront Functions | $0 até 2 milhões; depois $0,10/milhão | QAZUUEJG8GARJCET · Executions-CloudFrontFunctions |
| S3 Standard armazenamento | $0,023 por GB-mês | WP9ANXZGBYYSGJEA · TimedStorage-ByteHrs · "$0.023 per GB - first 50 TB / month" |
| S3 GET | $0,004 por 10.000 | ZWQ6Q48CRJXX4FXE · Requests-Tier2 (não medido: sem métricas de requisição no bucket) |
| S3 PUT/LIST | $0,005 por 1.000 | E9YHNFENF4XQBZR6 · Requests-Tier1 (não medido) |
| EventBridge eventos customizados | $1,00 por milhão | ZA92ERYNKX457AJD · USE1-Event-64K-Chunks · "$1.00 per million EventBridge custom events received" |
| EventBridge Scheduler | $0 até 14 milhões; depois $1,00/milhão | UYXR5PNB8BYSVPGV · USE1-ScheduledInvocation |
| AWS Budgets com ações | $0 até 62 budget-days; depois $0,10/budget-day | H8ZKA3NDUDG5HWHM · ActionEnabledBudgetsUsage |
| SSM Parameter Store Advanced (referência) | $0,05 por parâmetro-mês | 3XW4UVEQHA78KWS2 · USE1-PS-Advanced-Param-Tier1 (os nossos são Standard) |

---

## Surprises

> **Decision:** corrigir primeiro o bucket de recibos público, depois trazer toda a NovaPay
> para o nosso próprio Terraform, depois remover o disco esquecido, tudo por código no Módulo 2.
> **Decided by:** Lucas Araujo e Silva · 2026-12-14

Nada foi alterado. Cada item abaixo é uma recomendação para o humano decidir; a correção será feita **por Terraform**
a partir do Módulo 2, depois do `handover`, nunca à mão no console ou na CLI.

### 1. Recibos públicos na internet

**Prova**
- `s3api get-bucket-policy --bucket novapay-receipts-133258064520` → statement `Sid: PublicReceipts`,
  `Principal: "*"`, `Action: s3:GetObject`, `Resource: arn:aws:s3:::novapay-receipts-133258064520/receipts/*`.
- `s3api get-bucket-policy-status` → `IsPublic: True`.
- `s3api get-public-access-block` → `BlockPublicPolicy: False`, `RestrictPublicBuckets: False`
  (as duas travas que impediriam essa política estão desligadas; `BlockPublicAcls`/`IgnorePublicAcls` estão `True`).
- `HEAD` **anônimo** (sem assinatura, sem login) em `receipts/rcpt_…` → **HTTP 200**, `Content-Type: text/html; charset=utf-8`,
  `Content-Length: 1271`. Só os cabeçalhos foram lidos; o conteúdo do recibo não foi baixado.
- `ListObjectsV2` anônimo → `AccessDenied` (403): não dá para listar, mas qualquer pessoa com o link (ou que adivinhe o
  nome) abre o recibo. Há 495 recibos em `receipts/`.
- `cloudtrail lookup-events EventName=PutBucketPolicy` → 2026-12-10 18:35:23 por `novapay-platform`, depois da criação
  da stack: a política não está no modelo da stack.

**Risco:** recibos de pagamento de clientes (dados pessoais e financeiros) abertos a qualquer pessoa na internet.
Vazamento, exigência de notificação regulatória e dano de reputação para uma fintech.

**Recomendação:** remover o statement `PublicReceipts` e ligar `BlockPublicPolicy` e `RestrictPublicBuckets` no bucket;
se clientes precisam ver o recibo, servir pelo CloudFront com OAC (como o bucket web) ou por URL pré-assinada com
validade curta. Fazer no módulo Terraform do bucket de recibos (`aws_s3_bucket_policy` + `aws_s3_bucket_public_access_block`),
verificar com `get-bucket-policy-status` → `IsPublic: False` e o mesmo `HEAD` anônimo → 403.

**Quem aprova:** Sam Okafor, Head of Security (qualquer coisa pública); a mudança de infraestrutura passa por
Luis Ortega, Cloud & DevOps Lead.

### 2. Firewall do servidor legado aberto a 0.0.0.0/0 nas portas 22 e 8081

**Prova**
- `ec2 describe-security-groups` → `sg-05588897527143b9d` (`novapay-legacy-sg`, tag `managed-by=hand`):
  `IpPermissions`: `tcp 22-22 IpRanges ['0.0.0.0/0']` e `tcp 8081-8081 IpRanges ['0.0.0.0/0']`.
- `ec2 describe-instances` → `i-024b7dc6bf01c9710` usa esse grupo, está na `subnet-03de53f2efde4c175` com
  `MapPublicIpOnLaunch: True`: todo dia, das 23:55 às 00:21 UTC, ele recebe um IP público e fica exposto.
- `cloudtrail lookup-events EventName=CreateSecurityGroup / AuthorizeSecurityGroupIngress` → 2026-12-10 18:35:08–18:35:24
  por `novapay-platform`; não está na stack.

**Risco:** SSH (22) e a porta da aplicação de payouts (8081) acessíveis de qualquer lugar do mundo. Ataques de força
bruta e exploração de falhas num servidor que mexe com pagamentos; o disco raiz nem é criptografado.

**Recomendação:** retirar a regra 22 de 0.0.0.0/0 (usar SSM Session Manager, que o servidor já tem papel para usar) e
restringir a 8081 a quem realmente chama o serviço (ou nenhuma origem externa). Fazer no módulo Terraform do servidor
legado (`aws_security_group` / `aws_vpc_security_group_ingress_rule`), importado sem recriar, e verificar com
`describe-security-groups` sem `0.0.0.0/0`.

**Quem aprova:** Priya Raman, Head of Infra & Operations (servidor legado) junto com Sam Okafor, Head of Security
(acesso e exposição pública).

### 3. Disco de 30 GiB solto e sem criptografia

**Prova**
- `ec2 describe-volumes` → `vol-071b6ac4b8cbf4135` (`Name: novapay-payouts-data-old`, `managed-by=hand`):
  `Size: 30`, `VolumeType: gp3`, `State: available`, `Attachments: []`, `Encrypted: False`.
- `cloudtrail lookup-events ResourceName=vol-071b6ac4b8cbf4135` → só `CreateVolume` 2026-12-10 18:35 por
  `novapay-platform`; `EventName=AttachVolume` → 0 eventos. Nunca foi anexado a nenhum servidor.
- `ec2 describe-snapshots --owner-ids self` → nenhum snapshot (não há cópia de segurança dele).
- Custo: 30 GB × $0,08 = **$2,40/mês**, mais da metade da conta, sem uso.

**Risco:** paga-se todo mês por nada; e, se tiver dados antigos de payouts, eles estão parados sem criptografia e sem
dono claro (risco de segurança e de conformidade).

**Recomendação:** antes de qualquer coisa, decidir se os dados importam. Se sim: snapshot, cópia criptografada e
descarte do original. Se não: apagar. Em ambos os casos, pelo Terraform (importar o volume no módulo do servidor
legado e então remover ou substituir por `aws_ebs_volume` com `encrypted = true`), verificar com `describe-volumes`.
Vale também ligar a criptografia EBS por padrão na conta, que é decisão de conta e fica fora do que agentes podem tocar.

**Quem aprova:** Priya Raman, Head of Infra & Operations (servidor legado); se os dados forem de payouts, também
Mei Chen, Engineering Manager, Payments (mexe com dinheiro); a mudança de infraestrutura passa por Luis Ortega.

---

## O que não deu para verificar

- **Bloqueio público no nível da conta** (`s3control get-public-access-block`): AccessDenied.
- **Load balancers** (ELB/ELBv2), **chaves KMS** (`ListKeys`) e **IAM** (`ListUsers`, `GetRole`/`RoleLastUsed`,
  `GetPolicy`, `GetInstanceProfile`): AccessDenied. Por isso o "em uso" dos papéis IAM é deduzido do uso da função ou
  do servidor que os usa.
- **CloudTrail além de 90 dias:** `lookup-events` só guarda 90 dias (a conta tem 4 dias de NovaPay, então hoje cobre tudo).
- **Teste anônimo no bucket de backups:** está vazio, não há objeto para testar (a configuração está toda bloqueada).
- **Drift da stack** (diferença entre o modelo e a realidade): `detect-stack-drift` não é só leitura, ficou de fora.
- **Requisições S3** dos buckets: não há métricas de requisição ligadas; o custo ficou "≈ $0,00 (não medido)".
- **PutEvents por barramento:** a métrica de 303 PutEvents é da conta toda, sem dimensão de barramento; atribuída ao `novapay`.
- **Cost Explorer:** fora do escopo por pedido (o gasto do mês veio só do `describe-budgets`).
- **Histórico de uso real:** só ~4 dias de métricas; tudo que é "por mês" e por uso é extrapolação (× 7,42).
