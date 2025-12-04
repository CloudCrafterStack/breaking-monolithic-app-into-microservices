## 05 – Refactoring into Microservices and Pushing Images to ECR

## Goal
Split the monolith into three microservices and create separate Docker images and ECR repositories for each.

---

## 1. Review Microservices Code

```bash
cd ~/environment/3-containerized-microservices
ls
# posts/ threads/ users/
```

Each folder (`posts`, `threads`, `users`) contains:

* `server.js` – only the routes for that resource.
* `db.json`, `package.json`, `Dockerfile` – mostly identical to the monolith.

---

## 2. Create ECR Repositories

ECR console, create three **private** repositories:

* `mb-users-repo`
* `mb-threads-repo`
* `mb-posts-repo`

---

## 3. Authenticate Docker to ECR

```bash
aws ecr get-login-password --region <REGION> \
| docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com
```

---

## 4. Build, Tag, and Push – Users Microservice

```bash
cd ~/environment/3-containerized-microservices/users

docker build -t mb-users-repo .

docker tag mb-users-repo:latest \
  <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-users-repo:latest

docker push \
  <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-users-repo:latest
```

---

## 5. Build, Tag, and Push – Threads Microservice

```bash
cd ~/environment/3-containerized-microservices/threads

docker build -t mb-threads-repo .

docker tag mb-threads-repo:latest \
  <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-threads-repo:latest

docker push \
  <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-threads-repo:latest
```

---

## 6. Build, Tag, and Push – Posts Microservice

```bash
cd ~/environment/3-containerized-microservices/posts

docker build -t mb-posts-repo .

docker tag mb-posts-repo:latest \
  <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-posts-repo:latest

docker push \
  <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-posts-repo:latest
```


## Result 
You now have one image per microservice, each stored in its own ECR repository.


![Architecture](screenshots/5A-ECR-repositories.png)
