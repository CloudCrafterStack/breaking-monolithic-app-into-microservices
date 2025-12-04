# Breaking a Monolithic Node.js Application into Microservices (AWS ECS)

This project takes a monolithic Node.js message-board application and evolves it into
a set of independently deployed microservices running on Amazon ECS (EC2 launch type),
fronted by an Application Load Balancer (ALB) with path-based routing.

---

## High-Level Architecture

![Architecture Diagram](architecture-diagram.png)

**Workflow**

1. Develop and build Docker images in **AWS Cloud9**.
2. Push images to **Amazon ECR** (one repo for the monolith, three repos for microservices).
3. Deploy containers to an **ECS cluster (EC2 launch type)**.
4. Front the services with an **Application Load Balancer**:
   - `/api/users*`  → Users service  
   - `/api/posts*`  → Posts service  
   - `/api/threads*` → Threads service  


---

## What the project demonstrates

- Running a Node.js REST API on a plain EC2/Cloud9 instance.
- Containerizing a Node.js app with Docker.
- Pushing images to **Amazon ECR**.
- Creating an **ECS cluster (EC2)**, task definitions, and services.
- Deploying a **containerized monolith** behind an ALB.
- Refactoring into **microservices** (users, posts, threads).
- Using an **ALB with path-based routing** to route to different ECS services.


---

## Project Outcomes

* Designing and deploying a production-style architecture on AWS ECS.
* Moving from a monolithic application to a microservices-based design.
* Working confidently with Docker, ECR, ECS, and ALB together.
