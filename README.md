# Computer Networks Lab

[Experiment 1](EX1/) covers network hardware and Windows troubleshooting commands.

For experiments 2–4, open two terminals in the experiment folder. Run the server first, then start the client in the second terminal. Use Python 3. Stop the server with Ctrl+C.

| Experiment | Server | Client | Client input |
|---|---|---|---|
| [2. DNS lookup](EX2/) | `python dns_server.py` | `python dns_client.py` | `www.google.com` |
| [3. UDP messages](EX3/) | `python udp_server.py` | `python udp_client.py` | `Hello Server`, then `exit` |
| [4. TCP file transfer](EX4/) | `python tcp_server.py` | `python tcp_client.py` | Path to a test file |

The TCP file server listens on all interfaces. Use a trusted network and an empty received_files folder because a matching filename will be overwritten.
