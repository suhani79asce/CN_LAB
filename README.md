# Computer Networks Lab

Start with Windows networking commands, then use Python to look up a domain name, exchange messages and transfer a file. You can run all five experiments on one computer.

## Choose an experiment

| Lab | What you'll do | Lab materials |
| --- | --- | --- |
| 1 | Identify network hardware and check connectivity | [Diagram and commands](EX1/) |
| 2 | Find the IPv4 addresses of a domain name | [DNS programs and sample output](EX2/) |
| 3 | Send a message using UDP and receive a reply | [UDP programs and sample output](EX3/) |
| 4 | Transfer a file using TCP and check the copy | [TCP programs and sample output](EX4/) |
| 5 | Compare TCP echo and chat | [Programs and screenshots](EX5/) |

## 1. Network hardware and troubleshooting

Open the [hardware diagram](EX1/) and identify the network card, switch, router and Ethernet cable. Then open **Command Prompt** on Windows and run these commands one at a time.

| Command | What to look for |
| --- | --- |
| `ipconfig` | Find the IPv4 address and default gateway of your active adapter. |
| `ping 127.0.0.1` | Replies show that your computer's local TCP/IP stack is responding. |
| `nslookup google.com` | Look for the IP addresses returned for the domain. |

## Before you run experiments 2–5

1. Download and extract the repository, or use your local copy.
2. Open **two Command Prompt windows** in the same experiment folder, such as `EX2`. In File Explorer, open the folder, type `cmd` in the address bar and press Enter. Repeat for the second window.
3. Run `python --version` to check that Python 3 is available. No extra packages are needed. If Windows recognizes `py` instead, use it in place of `python` below.

**Window 1 runs the server.** Start it first and leave it open. **Window 2 runs the client.** Enter your test input there. When you're finished, press **Ctrl+C** in the server window.

## 2. DNS lookup

The client sends a domain name to the server over TCP on port `5000`. The server looks up the domain and returns its IPv4 addresses.

| Window 1 · Server | Window 2 · Client |
| --- | --- |
| `python dns_server.py` | `python dns_client.py` |

At the domain prompt, enter `www.google.com` without `https://`.

**Check the result.** Look for `IP Address(es):` followed by one or more addresses. The addresses can vary. Run the client again to try another domain.

## 3. UDP messaging

The client sends a message to the server on UDP port `12345`.

| Window 1 · Server | Window 2 · Client |
| --- | --- |
| `python udp_server.py` | `python udp_client.py` |

Enter `Hello Server` in the client window.

**Check the result.** The server displays your message. The client should show this reply.

```text
Server Response: Message received by UDP Server
```

Send another message or type `exit` to close the client.

## 4. TCP file transfer

The client sends a file to the server on TCP port `5001`. The server saves a copy in `EX4/received_files/`.

> [!CAUTION]
> The server listens on all network interfaces. Run it only on a trusted network. A transfer overwrites any file with the same name in `received_files`.

1. In `EX4`, create a file named `sample.txt` and save a short sentence in it.
2. In window 1, run `python tcp_server.py`.
3. In window 2, run `python tcp_client.py`. When asked for the file path, enter `sample.txt`.

**Check the result.** Look for `Server: File received successfully`. Then compare both files in window 2.

```bat
fc /b sample.txt received_files\sample.txt
```

If Windows reports no differences, the two files match byte for byte.

## 5. TCP echo and chat

Open two Command Prompt windows in the same application folder. Start the server first. The client sends the first message in both applications.

| Folder | Server | Client |
| --- | --- | --- |
| [Echo](EX5/Echo_Application/) | `python echo_server.py` | `python echo_client.py` |
| [Chat](EX5/Chat_Application/) | `python chat_server.py` | `python chat_client.py` |

In Echo, the server automatically returns each message. In Chat, alternate between typing in the client and replying in the server. Enter `exit` in the client to end each session. [View all four screenshots](EX5/).

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Python can't find the script | Run `dir` and check that both Python files for your experiment are listed. |
| Connection refused or no UDP reply | Start the matching server first. Press Ctrl+C in the client window and run the client again. |
| Domain name could not be resolved | Check the spelling and try `nslookup www.google.com` to test DNS separately. |
| File not found | Check the filename with `dir` or enter the full path to the file. |
