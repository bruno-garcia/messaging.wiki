The goal is to provide a library decoupled from the serialization and infrastructure of message delivery (i.e.: Redis, Kafka, ActiveMQ, etc).

What the library is expected to provide is:
1. Simple API to publish and subscribe to messages.
2. Simply map of Message type to topic name.
3. Decouple messaging logic from external library/middleware.
4. Single line configuration of serialization framework.
5. No message header is required.
5. Persisted/Guaranteed delivery is an implementation detailed and not part of the contract