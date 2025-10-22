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

Field | Bytes | Notes
-- | -- | --
Protocol ID | 4 | ASCII 'TRTP' (0x54525450)
Error Code | 4 | 0 = OK, non‑zero = reject/close.

On error, both sides close the connection.

## Transactions (Framing & Parameters)

After the handshake, **everything** is a transaction. Each has a small header, followed by an optional parameter list. Large payloads can be split across multiple transaction parts.

### Transaction Header
Field | Bytes | Notes
-- | -- | --
Flags | 1 | Reserved; send 0.
Is Reply | 1 | 0 = request, 1 = reply.
Type | 2 | Operation code (see §5).
ID | 4 | Non‑zero client‑chosen transaction ID.
Error Code | 4 | Used in replies (0 = OK).
Total Size | 4 | Size of all data (all parts).
Data Size | 4 | Size of data in **this** part (supports splitting).

### Parameter List (Optional)

If a transaction carries parameters, the data section begins with:

Field | Bytes | Notes
-- | -- | --
Number of Parameters | 2 | Count of parameter records to follow.

Followed by **N** parameter records, each:

Field | Bytes | Notes
-- | -- | --
Field ID | 2 | See §4.
Field Size | 2 | Length of field data.
Field Data | ~ | Field bytes.

**Types**. Field data is one of: **Integer**, **String**, **Binary**. Integer fields are unsigned; values that fit in 16 bits are sent as 16‑bit, otherwise 32‑bit. Strings are 8‑bit ASCII.
