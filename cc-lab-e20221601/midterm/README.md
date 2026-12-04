# Midterm Practical Exam — Variant 8 (One Load Balancer, Two Services: Path-Based Routing)

- **Student name: SOK KIMHENG**
- **Student ID: e20221601**
- **Learner Lab user name: SOK_KIMHENG**
- **Date completed: 12/4/2026**

## 1. Custom VPC & Routing

![route-vpc subnets and public route table](images/01-route-vpc-subnets.png)

## 2. Security Group Chaining

![svc-sg allows HTTP from edge-sg only](images/02-svc-sg-inbound.png)

## 3. Target Groups & Health Checks

![site-tg targets and api-tg health check](images/03-site-api-targets.png)

## 4. Listener Rules

![route-alb listener rules](images/04-listener-rules.png)

## 5. Routing Tests

![Site page through the ALB](images/05-browser-site-root.png)
![API JSON through the ALB](images/06-browser-api-json.png)
![Fixed 403 response for /admin](images/07-browser-admin-403.png)

## 6. No Direct Access

![Direct public IP times out](images/08-direct-ip-blocked.png)

## 7. README Question

**Why `/api/health` and not `/` for api-tg (1–3 sentences):**

api-tg must use /api/health because the API server has no index.html and only serves files under /api/, so a check on / returns an error and the load balancer would mark api-1 Unhealthy and never route traffic to it. /api/health returns 200 OK, so the target is correctly marked Healthy.

## Clean-Up Confirmation

- [x] `route-alb`, `site-tg`, `api-tg`, `site-a`, `site-b`, `api-1`, `svc-sg`, `edge-sg`, `route-igw`, and `route-vpc` deleted.
