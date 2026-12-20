# Experiment 2

Develop a DNS-based client-server application that accepts domain name queries, resolves them to IP addresses, and returns the results to clients using socket communication.

## Sample output from the manual

Server

```text
DNS Server is running...
Waiting for client connection...
Connected to: ('127.0.0.1', 54321)
Received domain: www.google.com
Response sent: IP Address(es): <resolved IPv4 address>
```

Client

```text
Enter domain name: www.google.com

DNS Resolution Result:
IP Address(es): <resolved IPv4 address>
```
