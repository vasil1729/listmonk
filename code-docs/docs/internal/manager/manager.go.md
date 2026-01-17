# internal/manager/manager.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/internal/manager/manager.go)**

Documentation for `internal/manager/manager.go`.

## Overview

The `manager` package is the engine room of Listmonk. `manager.go` implements the `Manager` struct, which is responsible for the end-to-end lifecycle of a campaign dispatch: scanning for active campaigns, generating messages, rate-limiting, and pushing them to the configured messengers (SMTP, Postback, etc.).

## Architectural Analysis

### Concurrency Model (Pipeline)

The Manager uses a **Producer-Consumer** pattern with **Fan-Out**:

1.  **Scanner (Producer)**: `scanCampaigns` runs on a ticker loop. It queries the database for campaigns that are in a `running` state but not yet exhausted. It acts as the "Producer," feeding work into the system.
2.  **Pipes**: For every active campaign, a `pipe` object is created. This abstraction manages the state, fetching batches of subscribers, and tracking progress for that specific campaign.
3.  **Queues**: Messages are pushed into `campMsgQ`, a buffered channel.
4.  **Workers (Consumers)**: `worker()` functions run in parallel (configured by `concurrency`) to consume messages from the queue and send them via `messengers`.

### Interfaces & Abstraction

- **`Store` Interface**: The Manager doesn't talk directly to `sqlx` or `Core`. It defines a `Store` interface for its data needs (fetching campaigns, updating status). This makes unit testing easier by allowing mock stores.
- **`Messenger` Interface**: The actual sending logic is abstracted. The Manager pushes a `models.Message` to a `Messenger`, unaware if it's an SMTP server, a shell command, or an HTTP Postback.

## Performance Optimization

### Rate Limiting & Flow Control

- **Buffered Channels**: The `campMsgQ` channel size is calculated as `Concurrency * MessageRate * 2`. This buffer absorbs micro-bursts, ensuring the scanner isn't blocked by minor network latencies in the workers.
- **Worker Throttling**: Inside `worker()`, a simple token bucket or sleep mechanism enforces the `MessageRate` (msgs/sec) to prevent overwhelming upstream SMTP providers.

### Caching Strategy

- **Link Tracking Cache**: The `links` map (Mutex-protected) caches the generated UUIDs for tracking URLs. Without this, tracking a link in a campaign of 100k subscribers would result in 100k DB reads for the same URL. This cache reduces it to **1 DB write**.

## Security Controls

### Secure Templating

Listmonk allows users to use Go templates (and `sprig` functions) in emails.

- **Sanitization**: The `makeGnericFuncMap` function explicitly deletes dangerous `sprig` functions like `env`, `expandenv`, and `getHostByName`. This prevents **Server-Side Template Injection (SSTI)** attacks where a malicious admin could try to read server environment variables via an email template.
- **Privacy**: `dummyUUID` is used when `IndividualTracking` is disabled, ensuring that even if tracking pixels are loaded, they don't leak user-specific identifiers.
