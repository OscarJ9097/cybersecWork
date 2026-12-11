# Attacks

<!--
Complete one block per attack. Replace every ___ and every <...> with your own
answer. 

Each attack must target a DIFFERENT security requirement (SR1-SR5), and must
run in both modes:
  python3 <your_attack>.py              (normal mode: the attack should FAIL)
  python3 <your_attack>.py --insecure   (insecure mode: the attack should SUCCEED)

Running against --insecure is how you show the defence is doing the work: the
same attack that fails normally succeeds once the defence is weakened. Your
script should print clearly whether the attack succeeded or failed.
-->

---

## Attack 1: <imposter attack>

| | |
|---|---|
| Security requirement targeted | SR2  |
| What the attacker achieves | Mallory sends a request to the server pretending to be Alice. Bob will recieve a msg from Mallory that he wont be able to distinguish from a real one sent by Alice |
| What the attacker can do (under the threat model) | Network Attacker, Malicious client |

**Running the attack**

```
py "attack_1 secure.py"
py "attack_1 insecure.py"
```

Any set-up (which programs to start first, and in what order), or "None": ___

None

**Expected output**
- Normal mode (attack fails): Authenication Error
- Insecure mode (attack succeeds): [client] [from [mallory's ID]] Hello Bob, this is Alice.

**Defence**

| | |
|---|---|
| What stops the attack in normal mode? | In normal mode, two things stop the attack; the server uses signatures to confirm that the request has come from the client with the provided client_id. Furthermore, Bob will fail to decrypt the message when he tries to use his and Alice's shared secret, as the msg was encrypted with a different key. |
| Where (file, function, lines) | (messaging_server.py, get_caller, lines 214-260), (messaging_client.py, unprotect_message, lines 597-607) |
| What `--insecure` changes to let the attack through | Server no longer authenicates requests using signatures; does not check the signature on the request is valid and does not check that the client Id is derived from its public key. The clients no longer encrypt their messages using a shared secret |

---

## Attack 2: <Eavesdropping attack>

| | |
|---|---|
| Security requirement targeted | <which SR (SR1-SR5), and what it requires> |
| What the attacker achieves | ___ |
| What the attacker can do (under the threat model) | ___ |

**Running the attack**

```
<command to run the attack in normal mode>
<command to run the attack in insecure mode>
```

Any set-up (which programs to start first, and in what order), or "None": ___

**Expected output**
- Normal mode (attack fails): ___
- Insecure mode (attack succeeds): ___

**Defence**

| | |
|---|---|
| What stops the attack in normal mode? | ___ |
| Where (file, function, lines) | ___ |
| What `--insecure` changes to let the attack through | ___ |
