# Simple Python Socket Chat (2-User)

A Python script demonstrating a basic TCP chat between two clients using sockets and threading.

## Features

- Simple socket-based chat: Two clients can send and receive messages via a central server.
- Server relays messages between clients.
- Uses threading for simultaneous sending and receiving.

## How It Works

1. **Server**: Waits for two clients to connect. Relays messages sent from one client to the other.
2. **Clients**: Each connects to the server, sends a series of messages, and displays any received messages.

## Usage

### Requirements

- Python 3.x

### Running the Server & Clients

1. Save the code in a file, for example: `simple_chat.py`.
2. Open a terminal and run the script:

    ```bash
    python simple_chat.py
    ```

3. The script will:
    - Start the server in a background thread.
    - Start two clients in separate threads.
    - Each client will send a list of messages and print received messages.

### Example Output

```
[Server] Started and waiting for clients...
[Server] Client connected from ('127.0.0.1', 56789)
[User1] Connected to server.
[Server] Client connected from ('127.0.0.1', 56790)
[User2] Connected to server.
[Server received]: User1: Hi
[User2 got]: User1: Hi
[Server received]: User1: How are you?
[User2 got]: User1: How are you?
[Server received]: User2: Hello
[User1 got]: User2: Hello
[Server received]: User2: I'm good, thanks!
[User1 got]: User2: I'm good, thanks!
```

## Notes

- This script is for educational/demo purposes only.
- The server only accepts two clients and relays their messages.
- All components (server and both clients) run in the same process and communicate on `localhost` and port `12345`.
- To see interactive chatting, you can modify the code to accept user input or run server/clients in separate scripts.