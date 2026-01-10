# Task-Orchestrator
A production-style Spring Boot service that manages and executes asynchronous compute tasks through a RESTful API. The system is designed with a focus on reliability, observability, and operational simplicity, including task lifecycle management, metrics, and structured logging.

### Early thoughts on System Design & Architecture:

Control and Compute will be divided to handle queue and then task execution in separate planes. Executor, API, and persistence layers can be further modified as the system scales. 

![Task Orchestrator](/Architecture/arch.png)