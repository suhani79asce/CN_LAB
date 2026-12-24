# Experiment 5 · TCP echo and chat

Both programs use Python 3 and the loopback address `127.0.0.1`. Open two terminals in the application folder. Run the server first and the client second.

## Echo · port 12345

In [Echo_Application](Echo_Application/), run `python echo_server.py` and `python echo_client.py`. Enter `hello server`, `TCP is reliable` and `exit` in the client. The server repeats each message automatically.

![Echo server](Echo_Application/echo_server.png)
![Echo client](Echo_Application/echo_client.png)

## Chat · port 12346

In [Chat_Application](Chat_Application/), run `python chat_server.py` and `python chat_client.py`. Send a message from the client, then type the reply on the server. Continue taking turns or enter `exit` to disconnect.

![Chat server](Chat_Application/chat_server.png)
![Chat client](Chat_Application/chat_client.png)
