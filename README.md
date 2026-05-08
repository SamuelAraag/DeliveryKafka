# DeliveryKafka — Event-Driven Order Management

Aplicação de gestão de pedidos baseada em **arquitetura orientada a eventos**, utilizando **Apache Kafka** para orquestração de processos assíncronos e .NET Core para implementação de serviços resilientes.

## Descrição do Projeto

O DeliveryKafka demonstra uma arquitetura profissional e escalável para sistemas de gestão de pedidos com desacoplamento entre produtor e consumidor através de mensageria. A aplicação foi estruturada em **Clean Architecture** com separação clara de responsabilidades:

- **API Produtora (DeliveryKafka.Order.Api):** Responsável por criar e atualizar pedidos, publicando eventos em um tópico Kafka
- **Notificador (DeliveryKafka.Order.Notifier):** Consumidor que processa eventos de pedidos em background, com padrão BackgroundService
- **Domínio Compartilhado (DeliveryKafka.Order.Domain):** Camada de domínio com entidades, serviços e repositórios

## Stack Tecnológico

- **.NET 8:** Runtime moderno com suporte a async/await e performance otimizada
- **Apache Kafka 6.2:** Plataforma de streaming e mensageria distribuída
- **Confluent Kafka Client:** Driver .NET para integração com Kafka
- **Docker Compose:** Orquestração de Zookeeper, Kafka e Kafdrop
- **Swagger/OpenAPI:** Documentação interativa de APIs

## Arquitetura e Fluxo de Eventos

```
┌─────────────────────────────────────────────────────────────┐
│ DeliveryKafka.Order.Api (Produtor)                          │
├─────────────────────────────────────────────────────────────┤
│ POST /api/order/create-order          → Cria pedido         │
│ PUT  /api/order/update-order-situation → Atualiza status   │
│ GET  /api/order/get-all-orders-to-delivery → Lista pedidos │
└────────────────────┬────────────────────────────────────────┘
                     │ PublishMessageToTopic()
                     │
         ┌───────────▼───────────┐
         │   Kafka Topic: tp-order
         │   (Zookeeper Managed)
         └───────────┬───────────┘
                     │ ConsumerBuilder<Ignore, string>()
                     │
┌────────────────────▼─────────────────────────────────────────┐
│ DeliveryKafka.Order.Notifier (Consumidor BackgroundService) │
├──────────────────────────────────────────────────────────────┤
│ Processa eventos contínuamente em background                │
│ Aplicação de lógica de notificação e processamento           │
└──────────────────────────────────────────────────────────────┘
```

## Estrutura de Projetos

```
DeliveryKafka/
├── DeliveryKafka.Order.Api/              # ASP.NET Core API (Produtor)
│   ├── Controllers/
│   │   └── OrderController.cs            # Endpoints de pedidos
│   ├── Startup.cs                        # Configuração de DI e Swagger
│   └── Program.cs                        # Entrada da aplicação
├── DeliveryKafka.Order.Domain/           # Camada de Domínio compartilhada
│   ├── Entities/
│   │   ├── Order.cs
│   │   ├── Customer.cs
│   │   └── OrderSituation.cs
│   ├── Services/
│   │   ├── IOrderService.cs
│   │   └── OrderService.cs              # Orquestração de eventos
│   └── Infrastructure/Repositories/
│       └── IOrderRepository.cs           # Abstrações de persistência
├── DeliveryKafka.Order.Notifier/        # Worker Service (Consumidor)
│   ├── Worker.cs                         # BackgroundService que consome Kafka
│   └── Program.cs                        # Host configuration
├── docker-compose.yml                    # Orquestração: Kafka, Zookeeper, Kafdrop
└── DeliveryKafka.sln                    # Solução .NET

```

## Como Executar o Projeto

### Pré-requisitos

- Docker e Docker Compose instalados
- .NET SDK 8.0+
- Git

### Passo 1: Clone o Repositório

```bash
git clone https://github.com/SamuelAraag/DeliveryKafka.git
cd DeliveryKafka
```

### Passo 2: Inicie a Infraestrutura (Kafka + Zookeeper + Kafdrop)

```bash
docker-compose up -d
```

Isso iniciará:

- **Zookeeper** (porta 22181)
- **Kafka** (porta 9092)
- **Kafdrop** (UI de monitoramento em http://localhost:9007)

### Passo 3: Configure e Execute a API

```bash
cd DeliveryKafka.Order.Api
dotnet restore
dotnet run
```

A API estará disponível em `http://localhost:5000`

Acesse a documentação Swagger: `http://localhost:5000/swagger`

### Passo 4: Configure e Execute o Notificador

Em outro terminal:

```bash
cd DeliveryKafka.Order.Notifier
dotnet restore
dotnet run
```

O Notificador iniciará e começará a consumir eventos de pedidos do tópico Kafka.

## Endpoints da API

### Criar Pedido

```http
POST /api/order/create-order
Content-Type: application/x-www-form-urlencoded

items=item1&items=item2&customer.name=João&customer.email=joao@email.com
```

**Exemplo com cURL:**

```bash
curl -X POST http://localhost:5000/api/order/create-order \
  -F "items=Produto A" \
  -F "items=Produto B" \
  -F "customer.name=João Silva" \
  -F "customer.email=joao@example.com"
```

### Atualizar Status do Pedido

```http
PUT /api/order/update-order-situation
Content-Type: application/x-www-form-urlencoded

orderId=12345&orderSituation=IN_PROGRESS
```

### Listar Pedidos para Entrega

```http
GET /api/order/get-all-orders-to-delivery
```

## Configuração do Kafka

### Propriedades de Conexão

As configurações do Kafka estão em `appsettings.json`:

```json
{
  "OrderSettings": {
    "KafkaBootstrapServer": "localhost:9092",
    "OrderTopicName": "tp-order",
    "NotifierConsumeGroupName": "notifier-group"
  }
}
```

### Monitorar Tópicos

Acesse Kafdrop em `http://localhost:9007` para visualizar:

- Mensagens publicadas
- Lag de consumo
- Grupos de consumo ativos
- Histórico de offsets

## Padrões Arquiteturais

### 1. Clean Architecture

A solução é organizada em camadas independentes, facilitando testes e manutenção:

- **Entities:** Representam o domínio
- **Services:** Lógica de orquestração
- **Repositories:** Abstrações de dados

### 2. Event-Driven (Orientado a Eventos)

- Desacoplamento total entre produtor e consumidor
- Escalabilidade horizontal: múltiplos consumidores podem processar o mesmo tópico
- Resiliência: falhas em um consumidor não afetam a API

### 3. Dependency Injection

Utiliza o container nativo do .NET Core para gerenciar dependências de forma automática.

### 4. BackgroundService

O consumidor Kafka executa como serviço em background, permitindo processamento contínuo sem bloquear a aplicação.

## Fluxo de Negócio

1. **Cliente faz requisição:** POST para criar um pedido
2. **API valida dados:** OrderService recebe a requisição
3. **Pedido é armazenado:** OrderRepository persiste em memória (pode ser expandido para BD)
4. **Evento é publicado:** Mensagem é enviada ao tópico `tp-order` no Kafka
5. **Notificador consome:** Worker service lê a mensagem contínuamente
6. **Lógica de negócio:** Notificador processa o evento (envio de notificação, atualização de status, etc.)

## Considerações de Produção

- **Persistência:** Implementar Entity Framework ou repositório real em BD (SQL/NoSQL)
- **Logging:** Adicionar Serilog ou Application Insights
- **Tratamento de Erros:** Implementar Dead Letter Queues (DLQ) para mensagens com falha
- **Autenticação:** Integrar JWT ou OAuth2
- **Health Checks:** Adicionar endpoints de saúde para monitoramento
- **Versionamento de Mensagens:** Estratégia para evolução do esquema Kafka

## Troubleshooting

### Kafka não conecta

```bash
docker-compose logs kafka
```

### Tópico não é criado automaticamente

Criar manualmente via Kafdrop ou linha de comando dentro do container Kafka

### Notificador não consome mensagens

Verificar grupo de consumo e offsets em Kafdrop

## Referências

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Confluent Kafka .NET Client](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html)
- [Clean Architecture in .NET](https://docs.microsoft.com/en-us/archive/msdn-magazine/2017/december/csharp-a-detailed-explanation-of-c-architectures)

## Licença

ISC
