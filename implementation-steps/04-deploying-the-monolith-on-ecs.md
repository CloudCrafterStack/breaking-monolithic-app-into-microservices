## 04 – Deploying the Containerized Monolith on Amazon ECS

## Goal 
Deploy the monolith container to an **ECS cluster (EC2 launch type)** and expose it through an **Application Load Balancer**.

---

## 1. Create an ECS Cluster (EC2 Launch Type)

1. **Elastic Container Service** → **Clusters** → **Create cluster**.
2. Name: `mb-ecs-cluster`.
3. Infrastructure: **Fargate and Self-managed instances**.
4. EC2 section (managed instances):
   - Instance type: `t2.medium`
   - Desired capacity: `2` instances (min/max 2)
   - OS: Amazon Linux 2023
5. Network:
   - VPC: **Lab VPC**.
   - Subnets: select all public subnets.
   - Security group: `ECSSG`.
6. Create cluster and wait until 2 container instances are registered.

---

## 2. Create a Task Definition for the Monolith

1. ECS → **Task definitions** → **Create**.
2. Task definition family: `mb-task`.
3. Infrastructure requirements: **Amazon EC2 instances**.
4. Task size: CPU `0.5 vCPU`, Memory `1 GB`.
5. Task execution role: create/select an ECS task execution role.
6. Container definition:
   - Name: `mb-container`.
   - Image URI: `mb-repo` image URI from ECR.  
   - Port mappings: container port `3000`.
7. Create task definition.
![Architecture](screenshots/2A-create-task.png)
---

## 3. Create a Service + ALB for the Monolith

From `mb-task` page : **Deploy** → **Create service**:

1. Launch type: **EC2**.
2. Service name: `mb-ecs-service`.
3. Networking:
   - Security group: `ECSSG`.
![Architecture](screenshots/4A-mb-ecs-service.png)
4. Load balancing:
   - Type: **Application Load Balancer**.
   - ALB name: `mb-load-balancer`.
   - Target group name: `mb-target`.
![Architecture](screenshots/4B-mb-load-balancer.png)
5. Create service and wait until:
   - Service status: **ACTIVE**.
   - Desired = Running = 1.

---

## 4. Test the Monolith via ALB

1. On ECS service page, open **load balancer** link.
2. Copy DNS name, `mb-load-balancer-xxxx.region.elb.amazonaws.com`.
3. Test it:

```bash
curl http://<ALB_DNS>/
curl http://<ALB_DNS>/api
curl http://<ALB_DNS>/api/users
curl http://<ALB_DNS>/api/threads
curl http://<ALB_DNS>/api/posts/in-thread/2
```
![Architecture](screenshots/4C-test-monolith.png)

## Result 
**Containerized monolith** running on ECS with an ALB in front.


