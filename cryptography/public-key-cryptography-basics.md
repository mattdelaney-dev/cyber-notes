# Public Key Cryptography Basics

**Platform:** TryHackMe | **Path:** Cyber Security 101, Cryptography | **Difficulty:** Easy | **Time:** ~60 min

## Overview

This room covers asymmetric (public key) cryptography: how two parties can talk securely without sharing a secret first. It goes through RSA, Diffie-Hellman key exchange, SSH keys, digital signatures and certificates, and PGP/GPG.

Symmetric encryption mostly protects **confidentiality**. Public key cryptography is what gives us **authentication**, **authenticity** and **integrity** as well.

## What I covered

### Why asymmetric encryption is used
- Asymmetric encryption is slow, so it's mostly used once to agree on a key. After that, the two sides use faster symmetric encryption.
- A locked-box analogy helped: anyone can seal something for you, but only you can open it.

### RSA
- Its security rests on the fact that multiplying two large primes is easy, but factoring their product is very hard.
- Key variables: `p`, `q` (primes), `n = p × q`, `φ(n) = (p − 1)(q − 1)`, `e`, `d`, `m` (message), `c` (ciphertext).
- Public key is `(n, e)`, private key is `(n, d)`.
- Encrypt: `c = m^e mod n`. Decrypt: `m = c^d mod n`.
- Real keys use primes of 300+ digits. RSA comes up in CTFs, and RsaCtfTool is a common tool.

### Diffie-Hellman key exchange
- Lets two parties agree on a shared secret over an insecure channel.
- Public values: a prime `p` and a generator `g`. Private values: `a` (Alice) and `b` (Bob).
- Public keys: `A = g^a mod p` and `B = g^b mod p`.
- Shared secret: Alice computes `B^a mod p`, Bob computes `A^b mod p`. Both get the same number.
- Diffie-Hellman agrees on keys. RSA handles signatures and authentication. They're used together.

### SSH
- **Server authentication:** the "authenticity of host" prompt shows the server's key fingerprint, which protects against man-in-the-middle attacks.
- **Client authentication:** key pairs instead of passwords, made with `ssh-keygen -t ed25519`.
- The private key must never be shared, and its permissions must be `600` or stricter.
- A passphrase only decrypts the private key on my own machine. It's never sent to the server.
- The server's `~/.ssh/authorized_keys` lists the public keys allowed in.

### Digital signatures and certificates
- A signature is a hash of the document encrypted with the private key. Anyone can check it with the public key, which proves who signed it and that it wasn't changed.
- Certificates prove a server's identity through a chain of trust, from the server up to a root CA that the browser already trusts.

### PGP and GPG
- GPG is the open-source implementation of the OpenPGP standard, used to encrypt and sign files and email.
- Basic flow: `gpg --full-gen-key`, `gpg --import KEYFILE`, `gpg --decrypt FILE`.
- Passphrase-protected GPG keys can be attacked with `gpg2john` and John the Ripper, like SSH keys.

## Commands I'd reach for

```
python3 -c "print(pow(base, exp, mod))"   # modular exponentiation, exact
ssh-keygen -t ed25519                       # generate an SSH key pair
ssh -i keyfile user@host                    # log in with a specific key
chmod 600 keyfile                           # fix private key permissions
gpg --import KEYFILE
gpg --decrypt FILE
```

## Key takeaways

- Never share a private key, and treat it like a password.
- A calculator rounds large powers, so the remainder comes out wrong. Use `pow(base, exp, mod)` in Python.
- Use the same modulus `p` for every step of a Diffie-Hellman calculation. I used the wrong modulus once, and the answer was wrong.
- Brute force tries every possibility. A dictionary attack tries likely words first.

## Connections to earlier rooms

- **TCP handshake and TLS:** certificates are how a browser knows the HTTPS server is real. This follows on from the Networking rooms.
- **Nmap and SSH:** a port scan that finds port 22 open leads straight into the SSH material here.

## Blue-team angle

- Unexpected changes to `authorized_keys` can mean an attacker left a backdoor, so a SOC analyst would watch for that.
- Expired or invalid certificates show up as errors and are worth investigating.
- A host key that suddenly changes can mean something is intercepting the connection.

## Still shaky / to revisit

- The maths behind RSA key generation (`e`, `d`, `φ(n)`). I followed the numbers but couldn't do it from scratch.
- Doing modular exponentiation by hand. I rely on `pow()` for now.
- Redo the Diffie-Hellman questions with different numbers, with no notes.

## Next

Hashing Basics, the last room in the Cryptography module.