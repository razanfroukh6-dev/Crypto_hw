secure Communication Protocol (AES, RSA, Diffie-Hellman)

This project implements a secure communication protocol in two phases, combining symmetric and asymmetric cryptography to ensure confidentiality, authentication, and secure key exchange.

Features
Secure message encryption using AES-128 (CBC mode)
PKCS#7 padding for block alignment
Random IV generation for each message
RSA-based authentication using digital signatures
Diffie-Hellman key exchange for session key generation
Forward secrecy using dynamic session keys
Network traffic verification using Wireshark
_Project Phases
Phase I – Symmetric Encryption
AES-128 encryption in CBC mode
Key derived from Student ID using MD5
PKCS#7 padding implementation
Random IV for each message
Ensures confidentiality over an untrusted channel
Phase II – Key Exchange & Authentication
RSA key pair generation for identity verification
Digital signatures for message authentication
Diffie-Hellman protocol for secure key exchange
Session key derived using SHA-256
Provides perfect forward secrecy
_How It Works
Client encrypts messages using AES-CBC
Messages are transmitted with IV
In Phase II:
RSA keys are generated
Diffie-Hellman exchange is performed
Session key is derived
Receiver verifies identity and decrypts messages
Communication continues using secure session key
_Verification
Terminal Output: Verified correct encryption/decryption and matching session keys
Wireshark Analysis:
No plaintext data visible in network traffic
Proper handshake messages (RSA + DH)
Correct use of session encryption
_Ports Used
Phase I: TCP 9000 (encrypted communication)
Phase II: TCP 12345 (key exchange & authentication)
