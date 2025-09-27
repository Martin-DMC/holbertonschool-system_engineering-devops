# Scale up
---

## 1 Architectural Diagram
![Scale up](../images/task-3.png)

#### explanation of the illustration
We added a new backup load balancer to be ready in case the master load balancer fails. We also decoupled the entire server, creating independence between components.

## 2 Infrastructure Specifics
|element|reason for incorporation|
|:--- | ---:|
|app server|It is incorporated to achieve Horizontal Scalability and redundancy in the business logic layer|
|load-balancer|Added to create a High Availability (HA) Cluster|
|component separation|Avoid Resource Contention since components now consume their own resources and independent scalability since it is now easier to modify components individually.