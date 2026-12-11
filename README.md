<h1 align="center">Medigo</h1>
️
<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?logo=spring&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Spring%20Cloud-Microservices-6DB33F?logo=spring&logoColor=white" alt="Spring Cloud">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React">
</p>

An event-driven, microservices-based platform where patients browse doctors, book appointments, pay online, and leave
reviews. Doctors manage their profiles, clinics, and schedules, and admins verify doctors and manage the platform.

![architecture](/public/diagrams/system-design.png)

**Features:**

- Designed 8 domain microservices and 3 infrastructure services (Config Server, Eureka, API Gateway) using Spring Boot
  and Spring Cloud.
- Prevented double-booking of the same slot under concurrent requests using Redis distributed locks and optimistic
  concurrency control.
- Implemented the Saga pattern over RabbitMQ to coordinate payments, cancellations, refunds, and notifications across
  services.
- Built automated slot generation from doctors' weekly schedules, plus WebSocket-based in-app notifications and a
  ratings and reviews system.
- Integrated Razorpay and Stripe payment behind a strategy pattern, with payment verification and automatic refunds on
  cancellation.
- Secured the system with RSA-signed JWT authentication, Redis-based token blacklisting, and rate limiting at the
  gateway.
- Added resilience with Resilience4j (circuit breaker, retry) for inter-service calls.
- Set up observability with Prometheus, Grafana, Loki, and OpenTelemetry tracing.
- Containerised all microservices with Docker and deployed them on Kubernetes.