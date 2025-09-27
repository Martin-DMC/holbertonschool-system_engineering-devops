# Simple web stack (www.foobar.com)

## 1 User Access Flow
---
![Simple web stack](../images/task-0.png)

#### explanation of the illustration
The process begins with the user trying to access ```www.foobar.com```.
The ```DNS Lookup```, which is the user's browser/client, asks the ```DNS``` (Domain Name System) for the ```IP``` address of that route.
If everything goes well, there is an ```IP Resolution``` the ```DNS``` responds with the ```numeric IP``` of the site, in this case 8.8.8.8.
After that, the client connects using that ```IP``` to establish a direct TCP connection with the server.
It reaches the server, which ```processes the request``` through the web server (which can respond with static content or continue to the database to respond with dynamic content). In this illustration, the request is passed on until it reaches the database and returns to the web server, which then ```responds``` with the HTML response to the user's browser/client.

## 2 Infrastructure Specifics

#### What is a server?
A server is a physical or virtual machine that runs software specialized in providing services or resources to other computers (clients) over a network. It's essentially a powerful computer designed to handle requests and deliver data.

#### What is the role of the domain name?
The domain name (www.foobar.com) acts as an easy-to-remember alias for the server's numerical IP address. Its role is to make the website accessible to humans without needing to memorize the IP address (8.8.8.8).

#### What type of DNS record is www?
The www in www.foobar.com is typically configured as an A Record (Address Record) that directly maps the domain name to the server's IPv4 address (8.8.8.8). Alternatively, it could be a CNAME Record (Canonical Name), which points to another domain name.

#### What is the role of the web server?
The Web Server (Nginx) is the client-facing component. It handles incoming HTTP requests, serves static content (images, CSS, JS) directly, and acts as a reverse proxy, forwarding requests for dynamic content to the Application Server.

#### What is the role of the application server?
The Application Server executes the application logic (the code). It processes dynamic requests, performs computations, and interacts with the database to retrieve or store data based on the user's request.

#### What is the role of the database?
The Database (MySQL) is responsible for the persistent storage, organization, and retrieval of the website's data (e.g., user information, posts, configurations).

#### What is the server using to communicate?
On this case the server uses the HTTP protocol to format the data and communicate with the user's computer (the client). This communication is routed over the TCP/IP network protocol stack.

## 3 Issues with this Infrastructure

##### Single Point of Failure (SPOF)

The entire website is reliant on a single physical server. If this server fails (due to hardware failure, operating system crash, or network outage), the website will become 100% inaccessible. There is no backup or redundancy.

#### Downtime During Maintenance

Any time the core components require maintenance (e.g., updating the database, deploying new application code, or restarting the web server), the server must be temporarily taken offline. This results in planned downtime, meaning the website is unavailable to users, even if the maintenance is brief.

#### Cannot Scale (Traffic Bottleneck)

The server's resources (CPU, RAM, Network I/O) are shared by all components (Web Server, Application, and Database). As the volume of incoming traffic increases, the server will quickly reach its maximum capacity, leading to slow response times, errors, and ultimately, a crash. The only way to "scale" is to replace the entire server with a larger one (vertical scaling), which is expensive and requires downtime.
