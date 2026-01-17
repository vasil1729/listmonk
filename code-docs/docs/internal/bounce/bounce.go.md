# internal/bounce/bounce.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/internal/bounce/bounce.go)**

Documentation for `internal/bounce/bounce.go`.

## Overview

The `bounce` package manages the processing of returned emails (bounces). Maintaining a clean list by pruning bouncing addresses is critical for sender reputation (deliverability). The `Manager` struct unifies different bounce sources (POP3 mailboxes and HTTP Webhooks) into a single processing pipeline.

## Architectural Analysis

### Unified Pipeline

The Manager implements a **Fan-In** pattern:

- **Sources**:
  1.  **Mailbox Scanner**: A background goroutine that polls a POP3 server for bounce emails.
  2.  **Webhooks**: HTTP handlers (SES, SendGrid, Postmark) that receive push notifications.
- **Normalization**: Both sources convert their provider-specific data into a generic `models.Bounce` struct.
- **Queue**: All normalized events are pushed into a central buffered channel (`m.queue`).
- **Processor**: The `Run()` loop acts as the single consumer, executing the `RecordBounceCB` callback to update the database. This serialization ensures that bounce recording is thread-safe and doesn't overwhelm the DB.

### Pluggable Providers

The Manager uses a modular approach for webhooks. Each provider (SES, Sendgrid, etc.) is initialized only if enabled in the config. This allows the application to remain lightweight, not loading logic for unused providers.

## Performance Optimization

### Buffered Channels

The `queue` has a buffer of 1000. This is important for Webhooks: if a campaign causes a massive simultaneous bounce wave (e.g., blocked by a major ISP), thousands of webhook events might arrive in seconds. The buffer allows the HTTP handlers to accept these requests quickly without waiting for the database write to complete.

### Polling Backpressure

The `runMailboxScanner` loop respects a configurable `ScanInterval`. This prevents the application from being banned by the POP3 server for excessive login attempts (rate limiting).

## Security Controls

### Webhook Verification

While the verification logic resides in the sub-packages (`webhooks/`), the initialization here passes necessary secrets (e.g., `SendgridKey`, `Postmark` credentials). This implies that webhook endpoints are authenticated, preventing malicious actors from artificially flooding the system with fake bounce events to unsubscribe valid users (DoS against the mailing list).
