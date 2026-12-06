---
type: study-note
tags: [rabbitmq, messaging, events, microservices]
---
# 🐇 RabbitMQ Interview Guide

## Core model
Producer publishes to an exchange. Exchange routes through bindings to queues. Consumers read and acknowledge messages.

~~~mermaid
flowchart LR
 P[Producer] --> E[Exchange]
 E -->|binding + key| Q1[Queue A]
 E --> Q2[Queue B]
 Q1 --> C1[Consumer A]
 Q2 --> C2[Consumer B]
~~~

| Term | Meaning |
|---|---|
| Exchange | Routes messages |
| Queue | Stores messages until consumed |
| Binding | Routing rule |
| Routing key | Value used by routing |
| Ack | Consumer confirms success |
| Nack/reject | Processing failed; may requeue/dead-letter |

## Exchange types
- Direct: exact routing-key match.
- Topic: wildcard routing; * matches one word, # matches zero or more.
- Fanout: broadcasts to bound queues.
- Headers: routes by message headers.

## Reliability
Durable queue preserves topology; persistent message requests persistence; publisher confirm confirms broker handling; manual ack confirms consumer processing; DLX/DLQ isolates rejected/expired messages; prefetch limits unacknowledged deliveries.

At-least-once allows duplicates. Exactly-once business effects usually require idempotency/deduplication and transaction design.

## Spring AMQP example

~~~java
@Configuration
class RabbitConfig {
    @Bean Queue orderQueue() {
        return QueueBuilder.durable("order.created").build();
    }
    @Bean DirectExchange orderExchange() {
        return new DirectExchange("orders");
    }
    @Bean Binding orderBinding(Queue q, DirectExchange e) {
        return BindingBuilder.bind(q).to(e).with("order.created");
    }
}

@Service
class Publisher {
    private final RabbitTemplate rabbit;
    Publisher(RabbitTemplate rabbit) { this.rabbit = rabbit; }
    void publish(OrderCreated event) {
        rabbit.convertAndSend("orders", "order.created", event);
    }
}

@Component
class Consumer {
    @RabbitListener(queues = "order.created")
    void receive(OrderCreated event) {
        // Validate and process idempotently.
    }
}
~~~

Use bounded retries with backoff for transient failures; route poison messages to DLQ. Never ack before business work is safely committed.

## Delivery and ordering
At-most-once may lose messages; at-least-once may redeliver; duplicate processing is possible. Multiple consumers increase throughput but can change completion order. Strict ordering needs deliberate queue/concurrency design.

## RabbitMQ vs Kafka

| RabbitMQ | Kafka |
|---|---|
| Broker with exchanges/queues | Distributed event log |
| Flexible routing/work queues | High-volume stream and replay |
| Acked messages usually removed | Retained by policy |
| Task distribution | Event history/stream processing |

## Interview questions
1. Exchange vs queue?
2. Topic vs fanout?
3. What if consumer crashes before ack?
4. Why duplicates?
5. What is a DLQ?
6. How prevent duplicate payment?
7. What does prefetch do?

## Quiz
1. Which exchange broadcasts? 2. Can at-least-once duplicate? 3. Why idempotent consumer?

<details><summary>Answers</summary>
1. Fanout. 2. Yes. 3. Broker may redeliver after uncertain processing/ack.
</details>
