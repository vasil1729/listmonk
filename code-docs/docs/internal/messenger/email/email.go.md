# internal/messenger/email/email.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/internal/messenger/email/email.go)**

Documentation for `internal/messenger/email/email.go`.

## Overview

The `email` package implements the `Messenger` interface for the SMTP protocol. It is responsible for the actual transmission of campaign emails, handling the complexities of SMTP connection management, authentication, and MIME construction.

## Architectural Analysis

### Connection Pooling

Sending emails one by one with a new TCP handshake for each is inefficient. This implementation uses `smtppool` to maintain persistent connections to the upstream SMTP server.

- **Reusability**: Connections are kept open and reused for subsequent messages, drastically reducing latency (no TCP/TLS handshake overhead per mail).
- **Resiliency**: If a connection dies, the pool handles reconnection automatically.

### Load Balancing

The `Emailer` struct supports multiple `Server` definitions.

- **Round-Robin (Random)**: In `Push()`, if multiple servers are configured, one is selected at random (`rand.Intn`). This acts as a client-side load balancer, allowing high-volume deployments to spread traffic across multiple SMTP accounts or IP addresses to avoid provider rate limits.

### Envelope Management

The implementation correctly distinguishes between **MIME Headers** and the **SMTP Envelope**.

- `Return-Path`: If present in the message headers, it is extracted and used as the `Sender` in the SMTP envelope. This is crucial for Bounce Processing, as bounces go to the Envelope Sender, not the "From" header.
- `Bcc`/`Cc`: These are stripped from the logical headers and applied to the envelope recipients list, protecting privacy (Bcc) and ensuring delivery.

## Security Controls

### Transport Security

- **Protocol Support**: Supports `TLS` (implicit) and `STARTTLS` (explicit upgrade).
- **Verification**: Configurable `TIlsSkipVerify` allows self-signed certs (useful for internal relays) but defaults to secure verification to prevent Man-in-the-Middle (MitM) attacks.

### Authentication

- **Mechanisms**: Supports `PLAIN`, `LOGIN`, and `CRAM-MD5`, covering the vast majority of SMTP providers. Credentials are passed securely to the underlying pool.

## Configurable Options

- `Timeout`: Network timeout settings to prevent hung connections.
- `MaxConns`: Limits the maximum number of concurrent connections to the SMTP server to respect provider limits.
