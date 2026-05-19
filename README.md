# Module 10 - Broadcast Chat

A chat app in Rust with a server and clients connected by websocket.

## How to run
- Terminal 1: `cargo run --bin server`
- Terminal 2, 3, 4: `cargo run --bin client`

## Experiment 2.1: Original code, and how it run

The project has two binaries: a server and a client. The server listens on
port 2000. When a client connects, the server adds them to a broadcast channel
so they receive every message sent by anyone.

The server uses `tokio::select!` to do two things at once: receive a new
message from a client, or send a broadcast message back to a client. The
client does the same thing in reverse: read user input from stdin, or print
messages coming from the server.

When I type in one client, the message shows up in all clients including the
sender, because the server sends every message to everyone.

Screenshot:
![img.png](Resources/img.png)
![img_1.png](Resources/img_1.png)
![img_2.png](Resources/img_2.png)
![img_3.png](Resources/img_3.png)

## Experiment 2.2: Modifying port

I changed the port from 2000 to 8080. Two lines needed updating: one in the
server (`TcpListener::bind`) and one in the client (`ClientBuilder::from_uri`).
They have to match because they are the two ends of the same connection. The
app works the same as before, just on a different port.

Screenshot:
![img_4.png](Resources/img_4.png)
![img_5.png](Resources/img_5.png)
![img_6.png](Resources/img_6.png)
![img_7.png](Resources/img_7.png)


## Experiment 2.3: Small changes, add IP and Port

I added one `format!` line in the server. Before broadcasting a message, the
server now adds the sender's IP and port to the front of the text. So everyone sees "127.0.0.1:49838: hi".

This is useful because there is no username system yet, so this is a simple
way to tell who sent what.

![img_8.png](Resources/img_8.png)
![img_9.png](Resources/img_9.png)
![img_10.png](Resources/img_10.png)
![img_11.png](Resources/img_11.png)

