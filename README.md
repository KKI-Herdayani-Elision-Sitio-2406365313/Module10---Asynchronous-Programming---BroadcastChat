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

