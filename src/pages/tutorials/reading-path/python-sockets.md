---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "Send and receive with Python sockets"
description: "Run two public examples on loopback and compare what Python does for UDP and TCP."
collection: "reading-path"
chapter: 2
nextPath: "tutorials/reading-path/transport-services/"
nextLabel: "Next · Transport services and ports"
---

## Before you start

You need Python 3 and a terminal. Run `python3 --version` on macOS or Linux. On Windows, run `py --version` if you installed the Python launcher. If your command is missing, see [Your first Python program](../../first-program/python/). For each lab, open the folder where you saved the example before running it.

## UDP · Deliver a message to a port

Download <a href="../../../examples/udp/hello.py" download>hello.py</a> and run `python3 hello.py` or `py hello.py`. One process opens two UDP sockets on your computer. **Bind** attaches the server socket to a local address and port. `sendto()` takes message bytes and a destination. `recvfrom()` returns a datagram's data and its sender's address, which the server can use for a reply.

The first two lines should say `Server received PING from port 40001` and `Client received PONG from port 5002`. The last line reports that the server received `BYE` and sent no reply. Compare these messages with the [UDP Wireshark lab](../../../labs/wireshark/udp/).

## TCP · Open a connection and read a stream

Follow the [two-terminal TCP lab](../../../labs/tcp-file-transfer/) to download the public teaching scripts, start the server, and send a synthetic file. On the server, `bind()` selects the local address and port, `listen()` makes the socket ready for connections, and `accept()` returns a separate connected socket. The client calls `connect()`. The peers use the connected sockets to exchange bytes.

| Python operation               | What to expect                                                                                                                                                          |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sendto(data, address)` on UDP | Send one datagram to the given peer.                                                                                                                                    |
| `recvfrom(size)` on UDP        | Read data from one datagram and get its sender. Provide a large enough buffer to retain all of that datagram.                                                           |
| `sendall(data)` on TCP         | Try to send the entire buffer. A successful return does not tell you that the receiver's program saved it.                                                              |
| `recv(size)` on TCP            | Read up to that many bytes from the stream. An empty result on a read with a nonzero limit means the peer closed its sending side and there is no further data to read. |

### Predict

The client calls `sendall()` once with 20 bytes. The server calls `recv(20)`. Does the first read always return 20 bytes?

<details>
<summary>Show the reasoning</summary>
<p>No. A successful read might return 6 bytes, leaving 14 for one or more later reads. TCP keeps the byte order. The application must decide how long its message is and keep reading until it has that much data or the connection ends early.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §2.6 introduction and §§2.6.1–2.6.2 · [Python socket reference](https://docs.python.org/3/library/socket.html).
