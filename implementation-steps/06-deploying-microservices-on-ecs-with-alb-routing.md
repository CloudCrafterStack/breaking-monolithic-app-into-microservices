## 06 – Deploying Microservices on ECS with ALB Path-Based Routing

## Goal 
Deploy each microservice as an ECS service and configure the ALB
to route requests to the right service based on the URL path.

---

## 1. Create Task Definitions for Each Microservice

**Users task definition**

1. ECS → **Task definitions** → **Create**.
2. Family: `mb-users-task`.
3. Infrastructure: **Amazon EC2 instances**.
4. CPU: `0.5 vCPU`, Memory: `1 GB`.
5. Container:
   - Name: `mb-users-container`.
   - Image URI: `<AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-users-repo:latest`.
   - Port mappings: container port `3000`.
6. Create.

![Architecture](screenshots/6A-user-task-definition.png)

Similarly for :
- **Posts:** `mb-posts-task` → container `mb-posts-container` → posts image URI.
- **Threads:** `mb-threads-task` → container `mb-threads-container` → threads image URI.

---

## 2. Create ECS Services + Target Groups (Users, Posts, Threads)

→`mb-ecs-cluster` → **Services** → **Create**.

![Architecture](screenshots/6B-mb-ecs-cluster.png)

### Users service

- Launch type: **EC2**.
- Family: `mb-users-task`.
- Service name: `mb-users-service`.
- Security group: existing ECS SG (the one that allows traffic from the ALB).
- Load balancing:
  - Type: **Application Load Balancer**. 
  - Use existing ALB: `mb-load-balancer`. 
  - Listener: `HTTP : 80`. 
  - Target group: **Create new**:
    - Name: `mb-users-target`.
    - Path pattern: `/api/users*`.
    - Evaluation order: `1`.
- Create and wait for 1 task **Running**.

### Posts service

Create another service:

- Family: `mb-posts-task`.
- Service name: `mb-posts-service`.
- Target group: `mb-posts-target`.
- Path pattern: `/api/posts*`.
- Evaluation order: `2`.

### Threads service

Create another service:

- Family: `mb-threads-task`.
- Service name: `mb-threads-service`.
- Target group: `mb-threads-target`.
- Path pattern: `/api/threads*`.
- Evaluation order: `3`.

![Architecture](screenshots/6C-services.png)

---

## 3. Adjust Default ALB Rule (Optional)

On the ALB:

1. EC2 → **Load Balancers** → `mb-load-balancer` → **Listeners** → `HTTP : 80`.
2. Edit rules.
3. Optionally change the **default rule** to forward to `mb-users-target`
   or return a fixed “Invalid request” response.

---    
   
## 4. Stop the Monolithic ECS Service

To avoid double-serving traffic:

1. ECS → `mb-ecs-cluster` → **Services**.
2. Select `mb-ecs-service`.
3. Choose **Update** → **Desired tasks = 0** → **Update**.

Now only the microservices handle traffic.

---

## 5. Validate the Microservices Deployment

The same ALB DNS name as before:

```bash
ALB_DNS=<your-alb-dns-name>

curl http://$ALB_DNS/
curl http://$ALB_DNS/api
curl http://$ALB_DNS/api/users
curl http://$ALB_DNS/api/users/2
curl http://$ALB_DNS/api/threads
curl http://$ALB_DNS/api/posts/in-thread/2
curl http://$ALB_DNS/xxx
```

![Architecture](screenshots/6D-validation-1.png)

![Architecture](screenshots/6E-validation-2.png)


Expected behavior:

* `/` → “Ready to receive requests.”
* `/api` → “API ready to receive requests.”
* `/api/users*` → served by **users** microservice.
* `/api/posts*` → served by **posts** microservice.
* `/api/threads*` → served by **threads** microservice.
* `/xxx` → “Invalid request” (depending on your default rule).


## Result 
A fully working **microservices architecture** on AWS ECS with
path-based routing and independently deployed services.

