Rabbit Message Queueing

<details>

<summary>Key Concepts</summary>

- Producer: A microservice application that sends information
- Consumer: A microservice application that receives information
- Message: The information that is sent
- Queue: A list of messages
- Exchange: The component that gets a message from the producer and deliver to the corresponding queue
- Routing: Exchange's getting a message and deciding which queue it belongs to. Exchange uses *routing key* for that.
- Binding: A link between a queue and exchange


</details>

- Flow of message:
Producer -> Exchange -> Queue(RabbitMQ Broker) -> Consumer
Here producer and consumer are microservice applications.

A message is sent from producer to RabbitMQ message broker. It decides which queue to deliver that message. Then the consumers consume from their respective queues.
A message queue enables asynchronous communication between producer and consumer, meaning the producer may send the message and continue with some other tasks, instead of waiting for a response like "i got your message"
RabbitMQ implements advanced message queueing protocol (AMQP). 

Producer signs a message with a routing key. Exchange uses that key to determine corresponding queue. So the binding between exchange and queues must be done by routing key.