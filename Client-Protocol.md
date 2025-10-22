This document describes how a Hotline client talks to a Hotline server: connection, handshake, transaction framing, common fields, transaction set, file transfer, and HTTP tunneling. All multi‑byte integers are **network byte order** (big‑endian). The "base port" is the server port you connect to for regular transactions; file transfers use **base+1**. When using HTTP tunneling, regular transactions use **base+2**, and transfers use **base+3**.

## Connect

Open a **TCP** connection to the server’s **base port**.


## Session Handshake

After TCP connect, the client and server exchange short "hello" records to assert protocol compatibility. If either side dislikes what it sees, it drops the connection.

### Client → Server (Hello)

| Field | Bytes | Notes |
|-------|-------|-------|
| Protocol ID | 4 | ASCII 'TRTP' (0x54525450) |
| Sub‑protocol ID | 4 | User‑defined |
| Version | 2 | Currently 1 |
| Sub‑version | 2 | User-defined |

### Server → Client (Hello)

| Field | Bytes | Notes |
|-------|-------|-------|
| Protocol ID | 4 | ASCII 'TRTP' (0x54525450) |
| Error Code | 4 | 0 = OK, non‑zero = reject/close. |
