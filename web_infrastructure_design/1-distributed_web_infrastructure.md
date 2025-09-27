# Distributed web infrastructure (www.foobar.com)

This document describes the web infrastructure architecture for ```www.foobar.com```. The goal is to maximize performance and availability.

## 1 Architectural Diagram

![Distributed web infrastructure ](../images/task-1.png)

#### explanation of the illustration

This diagram illustrates the layout of the key components: the load balancer (HAProxy) and two servers (```Server 1``` and ```Server 2```) containing the necessary elements (```Web Server```, ```App Server```, ```Code``` and ```Database```). This diagram represents the round-robin algorithm in the load balancer, and the response method used in this diagram is DSR.


## 2 Infrastructure Specifics

#### For every additional element, why you are adding it?

|element|reason for incorporation|
|:--- | ---:|
|load-balancer| It is added to distribute traffic making the flow more balanced.|
|2 server|They are added to ensure high availability (HA). If one server fails, the other takes over the entire load, avoiding service interruptions.|
|Primary-Replica DB Cluster|They are added to improve the flow in the databases, using the master as the disk for writing and the slave (the replica of the master) for writing, thus avoiding an overload of tasks.|

#### What distribution algorithm your load balancer is configured with and how it works?

In this diagram, the load balancer is configured with round-robin (as I mentioned above). I wondered why we used it in one of our projects.
This algorithm directs a request to each server to distribute the load/demand across the servers.

#### Is your load-balancer enabling an Active-Active or Active-Passive setup, explain the difference between both?

In this case, my load balancer enables the Active-Active configuration, allowing both servers to respond to requests.
The difference with the other configuration is that ```server 2``` remains inactive until ```server 1``` fails.


#### How a database Primary-Replica (Master-Slave) cluster works?

The way it works is by delegating tasks so as not to overload either one with too many requests. Since there are two servers with the same components and code, either server can communicate with either database. It involves having one database ```Master```, which is the only one that allows writing, meaning the data is contained within it, which also allows us to read. The database ```Slave``` is an asynchronous replica of the ```Master```, used only for reading. This frees the ```Master``` from read requests and balances the workload of each database.

#### What is the difference between the Primary node and the Replica node in regard to the application?

If you want to make a post or create a user, the application uses ```Master```, but if you want to search for a profile or post, the application will use ```Slave```. And this is what I tried to explain in the previous question.


## 3 Infrastructure Failures and Problems 

#### Where are SPOF?
The first SPOF is the load balancer, as it is the only gateway to the system; a failure there would disable the entire service.

Another SPOF is the Master database, as a failure in the only write access would disable some of the service's key functions.

Another failure could be the round-robin algorithm itself, as its way of operating is to send a request to each server without estimating anything, which could generate an overload on one of the servers (e.g., a heavy load, a light one, and so on).

#### Security issues (no firewall, no HTTPS)

**no firewall:** There is no layer of defense that filters traffic at the network level, the servers have all ports exposed to external attacks.

**no HTTPS:** Data traffic between the client and the load balancer is not encrypted, which creates vulnerability to man-in-the-middle attacks.

#### Sin monitorización

Without the installation of monitoring agents it is impossible to obtain real-time data (CPU usage, application errors, slow database queries) which would lead us to discover failures only when the site crashes, without the possibility of detecting possible failures before they happen.




