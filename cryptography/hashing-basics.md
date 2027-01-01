# Hashing Basics

**Platform:** TryHackMe | **Path:** Cyber Security 101, Cryptography | **Difficulty:** Easy | **Time:** ~75 min

## Overview

This room covers hash functions and what they're used for: storing passwords safely, spotting and cracking stored hashes, and checking that files haven't changed. It's the third and last room in the Cryptography module, after Cryptography Basics and Public Key Cryptography Basics.

## What I covered

### Hash functions
- A hash function takes input of any size and produces a fixed-size output (a digest).
- There's no key, and it's meant to be practically impossible to reverse.
- The same input always gives the same output. Changing even a single bit of the input should change the output completely.
- Tools: `md5sum`, `sha1sum`, `sha256sum`, `sha512sum`. Output is usually shown in hex.
- **Collisions:** two different inputs giving the same output. They're unavoidable in theory (the pigeonhole effect: more inputs than possible outputs), but a good hash makes them negligible.
- MD5 and SHA-1 have been attacked and shouldn't be trusted for passwords or data integrity.

### Insecure password storage
Three bad practices, each shown by a real breach:
1. **Plaintext:** the RockYou breach, which is where `rockyou.txt` comes from.
2. **Weak or reversible encryption:** the Adobe breach.
3. **Unsalted weak hash:** the LinkedIn breach, which used SHA-1 with no salt.

### Secure password storage
- Store a hash, not the password, using a slow, purpose-built function like Argon2, scrypt, bcrypt or PBKDF2.
- Add a unique random **salt** to each password before hashing, and store it alongside the hash. Salts don't need to be secret.
- A salt defeats **rainbow tables** (lookup tables of hash to password) and stops two users with the same password from having the same hash.
- Encryption is the wrong tool for this. It needs a key, and anyone who gets the key can decrypt every password at once.

### Recognising hashes
- Linux stores hashes in `/etc/shadow`, in the format `$prefix$options$salt$hash`. The prefix says which algorithm (for example `$y$` yescrypt, `$2b$` bcrypt, `$6$` sha512crypt, `$1$` md5crypt).
- Windows stores NTLM hashes in the SAM. They look like MD4/MD5, so context matters.
- Automated identifiers like hashID are unreliable when there's no prefix. Use length, prefix and where the hash came from.
- The Hashcat example hashes page lists the mode number for each type.

### Cracking hashes
- You can't "decrypt" a hash. You hash many guesses (a wordlist like `rockyou.txt`) and compare.
- Hashcat: `hashcat -m <mode> -a 0 hashfile wordlist`. Use `--show` to print cracked results from the potfile.
- John the Ripper: `john --format=... --wordlist=... file`, then `john --show file`.
- GPUs are very fast at this, except against algorithms like bcrypt that are designed to resist them.
- VMs usually can't use the host's GPU, so Hashcat runs best on the host.

### Integrity checking
- Compare a file's hash with the published one to confirm it's identical and untampered.
- Matching hashes can also find duplicate files.
- **HMAC** adds a secret key to the hash, so it proves both integrity and authenticity.

### Hashing vs encoding vs encryption
- **Hashing:** one-way, no key, can't be reversed.
- **Encoding** (for example base64): reversible by anyone, gives no confidentiality.
- **Encryption:** reversible only with the key, protects confidentiality.

## Commands I'd reach for

```
sha256sum file                                   # hash a file
hashcat -m 0 -a 0 hash.txt rockyou.txt           # crack an MD5 hash
hashcat -m 1400 hash.txt --show                  # show a cracked result
john --format=sha512crypt --wordlist=rockyou.txt hash.txt
john --show hash.txt
base64 -d file.txt                               # decode base64
```

## Key takeaways

- Hashing is one-way, encryption is reversible, and encoding isn't security at all.
- Salt plus a slow hash is the right way to store passwords.
- The stored hash format tells you a lot. Learn to read the prefix.
- Published checksums are only trustworthy if the checksum file itself is trusted (the Fedora one was PGP signed).

## Connections to earlier rooms

- **Digital signatures (previous room):** a signature is a hash of the document encrypted with a private key, so hashing sits underneath it.
- **Linux fundamentals:** `/etc/shadow` and file permissions come up again here.

## Blue-team angle

- Analysts check file hashes against known-bad lists to decide whether a file is malware.
- File integrity monitoring works by comparing hashes over time, and a changed hash on a system file is an alert.
- Tools like mimikatz dump hashes from the SAM, so credential-dumping activity is something a SOC looks for.
- Knowing how fast hashes crack explains why password policies and slow hashes matter.

## Still shaky / to revisit

- How HMAC is built (the inner and outer pad steps).
- Picking the right Hashcat mode number quickly without looking it up.
- Reading all the parts of a `$prefix$options$salt$hash` string.

## Next

John the Ripper, the next room in the path.