# Secure Messaging System: README

<!--
HOW TO COMPLETE THIS FILE
- Replace every ___ with your own answer. 
- Keep answers short: one or two sentences is usually enough.
- "Where" means the file, the function, and the line numbers, e.g. messaging_client.py, protect_message, lines 120-138
  Check the line numbers are correct in the version you submit.
- If you have not fully met a requirement, say so and explain what is missing.
-->

---

## 1. Keys

List every key or key pair your system uses, one per row. The first row is a
worked example showing the level of detail expected; replace it with your own.

| Key | Algorithm | Long-term or short-term? | Held by | Used for | Created in (file, function, lines) |
|---|---|---|---|---|---|

| Message Encryption Key pair | X25519 | Long-term | Client holds private key, server holds public key in the user's public infomation | Creating a shared secret used to derive a shared key with another user | 292-293 |
| Shared Key | HKDF,SHA256 | Long Term | Client | Each client stores a shared key for each other client they have communciated with, used to encrypt and decrypt eachothers msgs | 509-519 |
| Signing Keys | Ed25519 | Long-Term | Client holds private key, server holds public key in the user's public infomation | Signing both messages and public info stored in the server so integrity and identities can be validated | 294-295 |

---

## 2. Security requirements

For each requirement, explain in one or two sentences how your design meets it, then point to the code that does it. 
If you did not fully meet it, say what is missing instead.

### SR1: Secure channel to the server
> Traffic between a client and the server is confidential and cannot be modified undetected, and a client can tell it is talking to the genuine server rather than an impostor.

| | |
|---|---|
| How your design meets this | The server has a self issued cert and wraps the socket to ensure traffic isnt edited undetected. The client will check the servers cert to ensure it isnt talking to an imposter |
| Where (file, function, lines) | (messaging_server.py, setup_server_security, lines 214-260) and (messaging_client.py, server_options, line 379) | 

### SR2: The server can authenticate a client
> A user cannot make requests as another user.

| | |
|---|---|
| How your design meets this | The server both checks that the clientID is derived from their public signature key and also verifies that their msg is signed using that key |
| Where (file, function, lines) | (messaging_server.py, get_caller, lines 214-260) |

### SR3: Two clients establish a shared secret key
> Two clients can establish a shared secret key that the server, and anyone else, cannot learn.

| | |
|---|---|
| How your design meets this | The client obtains its own private key and its peers public key from their infomation on the server. It inputs these into the exchange function, creating a shared secret. This is passed to HKDF function, which uses SHA256 to create a shared key  |
| Where (file, function, lines) | (messaging_client.py, agree_key, line 509-519) |

### SR4: Two clients can authenticate each other
> Each client can verify the identity of the other.

| | |
|---|---|
| How your design meets this | Infomation, for example a peer's public key, obtained from the server is signed and the client will verify it using a peer's public signature key. It will also check that a peer's clientID is derived from that key. Futhermore, all msgs are encrypted using the senders shared key, so the client knows it came from the peer they created the key with|
| Where (file, function, lines) | (messaging_client.py, verify_contact_keys, line 482-497) and (messaging_client.py, unprotect_message, line 584-604)|

### SR5: Message confidentiality and integrity
> Message contents are confidential and their integrity is protected against both a network attacker and a curious server. Only the two clients, and not the server, can read or alter the message contents undetected.

| | |
|---|---|
| How your design meets this | msgs are encrypted using AESGCM, a nonce and the shared key that each client agreed on at the start of the conversation. Only the two clients communicating know the shared secret and thus shared key derived from it that is used to encrypt their msgs, so the server cannot read them. The AESGCM also includes tamper detection, and envelopes with tampered text are rejected. The clients communicated via a wrapped and protected concection that also ensures a network attacker cannot tamper without detection |
| Where (file, function, lines) | (messaging_server.py, setup_server_security, lines 214-260) and (messaging_client.py, unprotect_message, line 599-602) and (messaging_client.py, send_message, line 545-553)|

---
