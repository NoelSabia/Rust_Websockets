# Rust_Websockets
Doing this project just for the fun of it. Websockets in Rust to learn Rust and more about Websockets. 

# What are websockets actually
Websockets are basically a tcp connection that can send traffic in both directions from client to server and back for example.
Advantage over a normal http connection is that the client doesn't need to send something to get a response but can just send things to the client.

# How does a websocket connection lifecycle look like
1. The client sends over http a request to upgrade to websockets. All important informations are in the header. Key components are
    1. Upgrade: websocket <- here the client asks for the specific upgrade to websockets
    2. Connection: upgrade <- here the client asks for the upgrade
    3. Sec-WebSocket-Key:<base64_encoded_key> <- a secure key encoded in base64
    4. Sec-WebSocket-Version:<version_of_socket_used> <- tell which version of sockets to use. (13 is the current one)

```bash
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com 
```

2. If the server supports websockets it will resond with a msg like this
    1. HTTP/1.1 101 Switching Protocols <- the server, in this case, will respond with a 101 informational http code
    2. Upgrade: websocket <- the server will echo this back aswell
    3. Connection: upgrade <- the server will echo this back aswell
    4. Sec-WebSocket-Accept:<base64_encoded_key> <- the secure key hashed back to the client, which is used to prove the server understands websocket protocol
```bash
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

3. If this handshake worked, both parties can send messages now in so called frames. One msg consists of one or more frames. Think of it like normal packages.
    - **FIN bit**: Indicates if this is the final frame in a message
    - **Opcode**: Specifies the frame type (text, binary, close, ping, pong)
    - **Mask bit**: Client-to-server frames must be masked for security
    - **Payload length**: Size of the message data
    - **Payload data**: The actual message content

A frame is a list of bytes, not text. The first bytes say what the rest is, the last bytes are the message. A client sending `Hello` puts this on the wire:

```text
81 85 37 FA 21 3D 7F 9F 4D 51 58
```

Byte 1 says what kind of frame it is:

```text
0x81 = 1 0 0 0 0 0 0 1
       ^ ^^^ ^^^^^^^^^
       |  |      +-- opcode: 0001 text, 0010 binary, 1000 close, 1001 ping, 1010 pong
       |  +--------- RSV: reserved, 000
       +------------ FIN: 1 = this is the whole message, 0 = more frames follow
```

Byte 2 says how long the payload is and whether it is masked:

```text
0x85 = 1 0 0 0 0 1 0 1
       ^ ^^^^^^^^^^^^^
       |      +-- length: 5 bytes
       +--------- MASK: 1 = masked (clients must, servers must not)
```

If MASK is 1, the next 4 bytes are the masking key (`37 FA 21 3D`), then comes the payload. Here the payload is `7F 9F 4D 51 58`, which is `Hello` XOR'd with that key.

XOR gives `1` where two bits differ, and doing it twice with the same key restores the original:

```text
0x48 'H' ^ 0x37 = 0x7F    sender puts this on the wire
0x7F     ^ 0x37 = 0x48    receiver XORs again and has 'H' back
```

The key is 4 bytes and repeats, so the 5th payload byte uses the 1st key byte. To rebuild the message, the receiver reads byte 1 (text, complete), byte 2 (5 bytes, masked), takes 4 key bytes, takes 5 payload bytes, XORs them, and decodes `48 65 6C 6C 6F` as UTF-8: `Hello`.

Masking is not encryption. It stops an old proxy from mistaking the payload for an HTTP request.

4. Maintain and closing the connection is the last step. Generally websocket connections are open indefinitely. 
    1. To maintain them and check if they still are existent a ping, pong message is standard in websockets.
    2. If you want to close the connection you need to send a closing frame. (Common close codes include 1000 (normal), 1001 (going away), 1002 (protocol error), and 1006 (abnormal closure))

A closing frame (server to client, so unmasked; a client sends the same payload masked):

```bash
88 02 03 E8   # FIN=1, opcode 0x8 (close), length 2, close code 1000 (normal)
```

## Complete flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: 1. Handshake (HTTP upgrade)
    C->>S: GET /chat HTTP/1.1 · Upgrade: websocket · Sec-WebSocket-Key
    S-->>C: 101 Switching Protocols · Sec-WebSocket-Accept

    Note over C,S: 2. Messages (frames, client→server masked)
    C->>S: text frame FIN=1: "Hello"
    S-->>C: text frame FIN=1: "Hi"
    C->>S: text frame FIN=0: "Hel"
    C->>S: continuation FIN=1: "lo"
    Note over S: reassemble until FIN=1

    Note over C,S: 3. Keep-alive
    S-->>C: ping (0x9)
    C->>S: pong (0xA)

    Note over C,S: 4. Close
    C->>S: close frame, code 1000
    S-->>C: close frame, code 1000
    Note over C,S: TCP connection closed
```

## When to fail the connection

```mermaid
flowchart TD
    Start([Handshake or frame arrives]) --> Check{Is it valid?}

    Check -->|"Bad HTTP request, missing/invalid key or Upgrade header"| H400["HTTP 400, reject upgrade"]
    Check -->|"Unsupported Sec-WebSocket-Version"| H426["HTTP 426 + Sec-WebSocket-Version: 13"]
    Check -->|"Client: non-101 response or wrong Sec-WebSocket-Accept"| HFail["Abort, not a WebSocket"]

    Check -->|"RSV set without extension / unknown opcode"| E1002["Close 1002 protocol error"]
    Check -->|"Control frame fragmented or payload over 125 bytes"| E1002
    Check -->|"Unmasked client frame / masked server frame"| E1002
    Check -->|"Continuation with no open message / new data frame mid-message"| E1002
    Check -->|"Non-minimal length / 1-byte close payload / bad close code"| E1002

    Check -->|"Invalid UTF-8 in text message or close reason"| E1007["Close 1007 invalid payload"]
    Check -->|"Frame exceeds size limit"| E1009["Close 1009 message too big"]
    Check -->|"Unexpected internal error"| E1011["Close 1011 internal error"]

    Check -->|"Valid"| OK["Process frame"]

    E1002 --> Done["Send close frame, then close TCP"]
    E1007 --> Done
    E1009 --> Done
    E1011 --> Done
    H400 --> Done
    H426 --> Done
    HFail --> Done
```

Close code `1006` is never sent in a frame. It is what you report locally when the peer disappears without sending a close frame.

