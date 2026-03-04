# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content.

---

## Question 1: Server Basics

What does it mean for a server to be "listening"? In your answer, explain the roles of **host**, **port**, and **localhost**.

**Your answer here**:
When a server is listening, it means it is actively waiting for incoming network requests from clients and is ready to respond to them. The host refers to the network address where the server is running, which can be an IP address or a domain name. The port is a specific numbered channel on that host that directs traffic to a particular process, allowing multiple services to run on the same machine without conflict. Localhost is a special hostname that refers to your own computer, meaning the server is only accessible from your local machine and not from external devices.

## Question 2: req and res

In the callback passed to `http.createServer((req, res) => { ... })`, what are `req` and `res`? Give at least one example of a property or method from each, and explain what it does.

**Your answer here**:
In the callback passed to http.createServer((req, res) => { ... }), req is the IncomingMessage object that represents the client’s HTTP request, and res is the ServerResponse object that represents the server’s response back to the client. For example, req.method is a property that tells you the HTTP method used in the request, such as "GET" or "POST", and req.url shows the path the client is requesting. On the response side, res.write() is a method that sends data back to the client, and res.end() finishes the response and tells the server to send everything to the browser. Another important method is res.setHeader(), which allows you to set HTTP headers like "Content-Type" before sending the response.

## Question 3: Routing

What is **routing** in the context of a server, and how do you implement it using `node:http`? Why is it important to use `return` after calling `res.end()`?

**Your answer here**:

Routing in the context of a server is the process of determining how the server responds based on the incoming request’s URL and HTTP method. In node:http, you implement routing by checking properties like req.url and req.method inside the http.createServer callback and using conditional statements (such as if or switch) to send different responses for different paths. For example, you might check if req.url === "/" to send a homepage response, and if req.url === "/about" to send a different response.

It is important to use return after calling res.end() because res.end() finishes the response, and you do not want the rest of the function to continue executing. Without return, the server might try to send another response or modify headers after the response has already been sent, which can cause errors like “Cannot set headers after they are sent.” Using return ensures the function exits immediately after completing that route’s response.
