# QueueProcessor

**Processamento Assíncrono de Mensagens | Asynchronous Message Processing**

[Português](#português) | [English](#english)

> **Status:** Em desenvolvimento | In development

---

# Português

## Sobre o projeto

QueueProcessor é um projeto backend de estudo sobre processamento assíncrono e comunicação baseada em mensagens. A proposta é receber mensagens de uma fila, processá-las por workers Python e tratar falhas de forma controlada.

O projeto será desenvolvido com foco em confiabilidade, resiliência, rastreabilidade e tolerância a falhas, utilizando Amazon SQS e Dead Letter Queue (DLQ).

Este repositório complementa o FinanceHub API: enquanto o FinanceHub concentra o hub financeiro e suas regras de negócio, o QueueProcessor concentra os componentes e padrões de mensageria.

## Objetivos

- Implementar consumidores de mensagens (workers).
- Integrar filas Amazon SQS.
- Configurar Dead Letter Queue (DLQ).
- Implementar políticas de novas tentativas (retry).
- Tratar mensagens inválidas ou que excedam o limite de tentativas.
- Demonstrar processamento idempotente.
- Registrar logs e informações para rastreabilidade.
- Automatizar testes dos cenários de sucesso e falha.

## Tecnologias planejadas

- Python 3.13
- boto3
- Amazon SQS e DLQ
- LocalStack para desenvolvimento local
- Docker e Docker Compose
- Pytest
- GitHub Actions

> As tecnologias e funcionalidades listadas como planejadas ainda não devem ser consideradas implementadas. O repositório será atualizado à medida que cada etapa for concluída e testada.

## Fluxo proposto

```text
Producer
   |
   v
Amazon SQS - Main Queue
   |
   v
Python Worker
   |
   +---- Sucesso --------------------> Excluir mensagem
   |
   +---- Falha temporária ----------> Retry
   |
   +---- Limite de tentativas ------> Dead Letter Queue
                                      |
                                      v
                              Análise e reprocessamento
```

## Estrutura planejada

```text
queue-processor/
├── app/
│   ├── config/
│   ├── messaging/
│   │   ├── sqs_client.py
│   │   └── producer.py
│   ├── workers/
│   │   └── message_worker.py
│   ├── services/
│   └── main.py
├── tests/
├── docker/
├── docs/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

A estrutura poderá evoluir conforme a implementação.

## Execução

As instruções de instalação e execução serão adicionadas após a primeira versão executável do worker e da infraestrutura local.

A configuração local utilizará variáveis de ambiente. Credenciais reais da AWS nunca devem ser versionadas.

## Funcionalidades

### Planejadas

- [ ] Configuração da fila principal e da DLQ.
- [ ] Publicação de mensagens.
- [ ] Consumo de mensagens com worker Python.
- [ ] Política de retry e limite de tentativas.
- [ ] Tratamento de mensagens na DLQ.
- [ ] Idempotência no processamento.
- [ ] Logs estruturados e correlação de mensagens.
- [ ] Testes automatizados com Pytest.
- [ ] Ambiente local com Docker e LocalStack.
- [ ] Integração com AWS SQS.

## Relação com o FinanceHub

O FinanceHub poderá publicar eventos de lançamentos financeiros em uma fila. O QueueProcessor demonstrará o consumo e o processamento assíncrono dessas mensagens, mantendo as responsabilidades de mensageria separadas das regras de negócio financeiras.

## Objetivo de aprendizado

Praticar conceitos utilizados em sistemas distribuídos e ambientes backend corporativos, especialmente mensageria, resiliência, processamento assíncrono e observabilidade.

---

# English

## About the project

QueueProcessor is a backend learning project focused on asynchronous message processing and message-driven communication. It is designed to receive messages from a queue, process them through Python workers, and handle failures in a controlled way.

The project will focus on reliability, resilience, traceability, and fault tolerance using Amazon SQS and a Dead Letter Queue (DLQ).

This repository complements FinanceHub API: FinanceHub focuses on the financial integration hub and its business rules, while QueueProcessor focuses on messaging components and patterns.

## Goals

- Implement message consumers (workers).
- Integrate Amazon SQS queues.
- Configure a Dead Letter Queue (DLQ).
- Implement retry policies.
- Handle invalid messages and messages exceeding the retry limit.
- Demonstrate idempotent processing.
- Add structured logs and traceability information.
- Automate success and failure scenario tests.

## Planned technologies

- Python 3.13
- boto3
- Amazon SQS and DLQ
- LocalStack for local development
- Docker and Docker Compose
- Pytest
- GitHub Actions

> Technologies and features marked as planned are not yet implemented. This repository will be updated as each feature is completed and tested.

## Proposed workflow

```text
Producer
   |
   v
Amazon SQS - Main Queue
   |
   v
Python Worker
   |
   +---- Success -------------------> Delete message
   |
   +---- Temporary failure ---------> Retry
   |
   +---- Retry limit reached -------> Dead Letter Queue
                                      |
                                      v
                                Review and replay
```

## Planned project structure

```text
queue-processor/
├── app/
│   ├── config/
│   ├── messaging/
│   │   ├── sqs_client.py
│   │   └── producer.py
│   ├── workers/
│   │   └── message_worker.py
│   ├── services/
│   └── main.py
├── tests/
├── docker/
├── docs/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

The structure may evolve as implementation progresses.

## Running the project

Installation and execution instructions will be added after the first runnable worker and local infrastructure are available.

Local configuration will use environment variables. Real AWS credentials must never be committed to this repository.

## Features

### Planned

- [ ] Main queue and DLQ configuration.
- [ ] Message publishing.
- [ ] Message consumption with a Python worker.
- [ ] Retry policy and maximum receive count.
- [ ] Dead Letter Queue handling.
- [ ] Processing idempotency.
- [ ] Structured logs and message correlation.
- [ ] Automated tests with Pytest.
- [ ] Local environment with Docker and LocalStack.
- [ ] Amazon SQS integration.

## Relationship with FinanceHub

FinanceHub may publish financial transaction events to a queue. QueueProcessor will demonstrate asynchronous message consumption and processing, keeping messaging responsibilities separate from financial business rules.

## Learning goals

Practice concepts used in distributed systems and enterprise backend environments, especially messaging, resilience, asynchronous processing, and observability.

---

**Author:** Luciano Ferreira

**GitHub:** [LucianoSF1992](https://github.com/LucianoSF1992)
