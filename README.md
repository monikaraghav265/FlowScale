# FlowScale

FlowScale is a high-performance, fault-tolerant workflow engine designed to execute long-running distributed processes with durability, retries, saga compensation, and scheduling. It tackles the challenges of distributed coordination and asynchronous state execution natively in Go.

## Core Capabilities

- **Durable State Machine**: Workflows can run for seconds or weeks, surviving process restarts or crashes.
- **Horizontal Scalability**: RabbitMQ message broker distributes tasks across independent Worker nodes. Add as many workers as needed.
- **Resilience**: Configurable retries with exponential backoffs, Dead Letter Queues (DLQ) for manual intervention, and automated Saga Compensations for distributed transactions.
- **Cron Scheduling**: Execute recurring workflows on fixed schedules automatically.
- **Multi-Interface**: Interact via a beautiful React web dashboard, a fast Terminal UI (TUI), or a comprehensive REST API.

## Technologies

- **Backend Engine & Workers**: Go (Golang)
- **Web Dashboard**: React, TypeScript, Vite, TailwindCSS
- **Terminal UI**: BubbleTea (Charm)
- **Data Persistence**: PostgreSQL
- **Message Broker**: RabbitMQ
