# Socket Programming (Updated)

This is the second version of my Communication Networks (NETWB301) socket project. It's a multi-threaded TCP client and server in Python, written to match the Milestone 1 spec. The first version is in [Socket-Programming](https://github.com/PyTch18/Socket-Programming).

## What it does

- The server handles any number of clients at once, with one thread per client.
- Each client gets a unique ID (Client 1, Client 2, ...) and the server keeps track of its socket.
- Whatever a client sends, the server replies with the same text in capital letters.
- A client can type `CLOSE SOCKET` to end its connection. The server keeps running after that, so a new client can connect at any time.
- Anything typed in the server window is broadcast to all connected clients.

## Running it

You need Python 3. No extra packages are required.

1. Start the server:
   ```
   python server.py
   ```
   It listens on `localhost:56040`. To accept clients from other devices, change `host` in `server.py` to `0.0.0.0` (or the machine's IP).
2. In another terminal (or on another machine), run:
   ```
   python client.py
   ```
   Enter the server IP (`localhost` or `127.0.0.1` when testing on one machine), then type `CONNECT`.
3. Send messages, and type `CLOSE SOCKET` when you're done.

## Files

- `server.py`: the server
- `client.py`: the client
- `Milestone_0_Description.pdf`, `Milestone_1_Description.pdf`: the course briefs
- `Screenshots/`: test runs with one and two clients
