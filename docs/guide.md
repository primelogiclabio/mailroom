# Sending email with mailroom

*Guide · mailroom 0.1.0, mailroom-smtp 0.2.0 · Java 8 and Java 21+ · Updated 29 November 2026*

This guide is for Java developers adding mailroom to an app. It covers picking the jars for your Java version, sending
through SMTP2GO or any SMTP server, failing over between them, and testing all of it without a mail server.

- **One API, any provider.** Your code builds an `Email` and calls `mailroom.send(email)`. Each provider is a separate
  module found on the classpath.
- **Failover built in.** Give mailroom two transports and it moves to the second when the first is down, refuses
  the login or rejects the email.
- **Two sets of jars.** The unsuffixed artifacts are for Java 21 and newer; the `-java8` twins are for Java 8 to 20.
  Both have the same API.
- **Released:** mailroom and mailroom-smtp2go 0.1.0, and mailroom-smtp 0.2.0. Every example below compiles and runs
  against them on Java 8 and Java 21.

---

## Contents

1. [What you need](#what-you-need)
2. [Which artifacts](#which-artifacts)
3. [Quick start](#quick-start)
4. [Building an email](#building-an-email)
5. [Transports](#transports)
6. [Configuration](#configuration)
7. [Routing and failover](#routing-and-failover)
8. [Results and errors](#results-and-errors)
9. [Sending asynchronously](#sending-asynchronously)
10. [Logging and metrics](#logging-and-metrics)
11. [Testing your app](#testing-your-app)
12. [Lifecycle](#lifecycle)
13. [Versions](#versions)
14. [Links](#links)

---

## What you need

- **Java 8 or newer.** Use the Java 21 set on Java 21 and newer, and the `-java8` set on Java 8 to 20.
- **Maven or Gradle.** The artifacts are published to `https://repo.primelogiclab.io/releases`, which anyone can read
  without signing in.
- **Somewhere to send through.** Either:
  - an SMTP2GO account, with a verified sender and an API key; or
  - an SMTP server: its host, its port and security, and a login if it asks for one.
- **To try it out:** Docker or Podman, to run [Mailpit](https://mailpit.axllent.org/), a local SMTP server that
  catches every email and shows it in a web page.

## Which artifacts

Add the transports you send through. Each one brings `mailroom-core` with it. Add `mailroom-test` for your tests.
The group id is `io.primelogiclab.mailroom`. The versions are `0.2.0` for mailroom-smtp and `0.1.0` for the others.

| You want | Java 21+ | Java 8 to 20 | It also brings |
| --- | --- | --- | --- |
| SMTP2GO | `mailroom-smtp2go` | `mailroom-smtp2go-java8` | `mailroom-core`, `mailroom-http`, jackson-core 2.x |
| Any SMTP server | `mailroom-smtp` | `mailroom-smtp-java8` | `mailroom-core`, Jakarta Mail API 2.1, Angus Mail 2.0 |
| Test transports | `mailroom-test` | `mailroom-test-java8` | `mailroom-core` |

Use one set throughout. The two sets hold the same packages, so an app that mixes `mailroom-smtp` with
`mailroom-smtp2go-java8` ends up with two copies of `mailroom-core` on its classpath. The `-java8` jars run on newer
JDKs too, but an app on Java 21 or newer should use the Java 21 set. It has records, a sealed exception hierarchy and
virtual threads without reflection.

`mailroom-http` and `mailroom-tck` are for people writing a transport. An app never adds them itself.

## Quick start

### 1. Add the repository and the dependency

Maven:

```xml
<repositories>
    <repository>
        <id>primelogiclab-releases</id>
        <url>https://repo.primelogiclab.io/releases</url>
        <snapshots><enabled>false</enabled></snapshots>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>io.primelogiclab.mailroom</groupId>
        <artifactId>mailroom-smtp</artifactId>          <!-- or mailroom-smtp-java8 -->
        <version>0.2.0</version>
    </dependency>
    <dependency>
        <groupId>io.primelogiclab.mailroom</groupId>
        <artifactId>mailroom-smtp2go</artifactId>       <!-- or mailroom-smtp2go-java8 -->
        <version>0.1.0</version>
    </dependency>
    <dependency>
        <groupId>io.primelogiclab.mailroom</groupId>
        <artifactId>mailroom-test</artifactId>          <!-- or mailroom-test-java8 -->
        <version>0.1.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Gradle (Kotlin DSL):

```kotlin
repositories {
    maven("https://repo.primelogiclab.io/releases")
    mavenCentral()
}

dependencies {
    implementation("io.primelogiclab.mailroom:mailroom-smtp:0.2.0")      // or mailroom-smtp-java8
    implementation("io.primelogiclab.mailroom:mailroom-smtp2go:0.1.0")   // or mailroom-smtp2go-java8
    testImplementation("io.primelogiclab.mailroom:mailroom-test:0.1.0")  // or mailroom-test-java8
}
```

Snapshots of the next version are in `https://repo.primelogiclab.io/snapshots`. A release needs only `releases`.

### 2. Start Mailpit

```
docker run -d --rm --name mailpit -p 127.0.0.1:1025:1025 -p 127.0.0.1:8025:8025 axllent/mailpit:v1.34.0
```

Podman takes the same arguments. Mailpit takes SMTP on port 1025 and shows what it caught at
`http://localhost:8025`.

### 3. Send an email

Every example in this guide is written in Java 8 syntax, so it works with both sets.

```java
import io.primelogiclab.mailroom.Email;
import io.primelogiclab.mailroom.Mailroom;
import io.primelogiclab.mailroom.SendResult;
import io.primelogiclab.mailroom.smtp.SmtpSecurity;
import io.primelogiclab.mailroom.smtp.SmtpTransport;

public class QuickStart {

    public static void main(String[] args) {
        SmtpTransport mailpit = SmtpTransport.builder()
                .host("localhost")
                .port(1025)
                .security(SmtpSecurity.NONE)          // plain SMTP: only for a local server like Mailpit
                .build();

        try (Mailroom mailroom = Mailroom.builder()
                .defaultFrom("Example App <no-reply@example.com>")
                .transport(mailpit)                    // named "smtp"
                .build()) {

            Email email = Email.builder()
                    .to("someone@example.com")
                    .subject("Hello from mailroom")
                    .text("If you can read this, mailroom works.")
                    .build();

            SendResult result = mailroom.send(email);
            System.out.println("Sent through " + result.transportName()
                    + " as " + result.providerMessageId().orElse("(no id)"));
        }
    }
}
```

It prints a line such as `Sent through smtp as <40d4e223…dfce2b.mx2961f5@example.com>`, and the email shows up in
Mailpit's inbox. `send` blocks until the server has taken the email. If it can't be sent, `send` throws an unchecked
`SendFailedException`; see [Results and errors](#results-and-errors).

### 4. The same through SMTP2GO

Only the transport changes:

```java
import io.primelogiclab.mailroom.Secret;
import io.primelogiclab.mailroom.smtp2go.Smtp2GoRegion;
import io.primelogiclab.mailroom.smtp2go.Smtp2GoTransport;

Smtp2GoTransport smtp2go = Smtp2GoTransport.builder()
        .apiKey(Secret.env("SMTP2GO_API_KEY"))   // read at each send, never logged
        .region(Smtp2GoRegion.GLOBAL)            // or US, EU, AU
        .build();

try (Mailroom mailroom = Mailroom.builder()
        .defaultFrom("Example App <no-reply@example.com>")   // a sender verified at SMTP2GO
        .transport(smtp2go)                                   // named "smtp2go"
        .build()) {
    SendResult result = mailroom.send(email);
    System.out.println("SMTP2GO email_id: " + result.providerMessageId().orElse("(none)"));
}
```

## Building an email

`Email.builder()` collects everything, and `build()` checks it. An `Email` can't be changed once built; to make
another like it, start from `email.toBuilder()`.

```java
import io.primelogiclab.mailroom.Address;
import io.primelogiclab.mailroom.Attachment;
import io.primelogiclab.mailroom.Email;

Email receipt = Email.builder()
        .from("Example Shop <shop@example.com>")
        .replyTo("support@example.com")
        .to(Address.of("Ann Lee", "ann@example.com"))
        .cc("orders@example.com")
        .bcc("archive@example.com")
        .subject("Your order #1042")
        .text("Thanks for your order. Your receipt is attached.")
        .html("<p>Thanks for your order.</p><p><img src=\"cid:logo\" alt=\"Example Shop\"></p>")
        .attach(Attachment.inline("logo", "image/png", logoPng))
        .attach(Attachment.of("receipt-1042.pdf", "application/pdf", receiptPdf))
        .header("X-Order-Id", "1042")
        .tag("order", "receipt")
        .metadata("order_id", "1042")
        .build();
```

- **Addresses.** Pass a string, such as `"ann@example.com"` or `"Ann Lee <ann@example.com>"`, or an `Address` from
  `Address.of(address)` or `Address.of(displayName, address)`. A string is parsed when you add it, so a bad one
  throws `InvalidEmailException` at that call.
  - The local part must be ASCII, and quoted local parts aren't accepted.
  - A domain with non-ASCII letters must be given in its punycode form (`java.net.IDN.toASCII`).
  - A display name may be any text without line breaks or other control characters.
- **Sender.** `from` can be left out when the `Mailroom` has a `defaultFrom`.
- **Recipients.** `to`, `cc` and `bcc` add addresses (several at once, or a collection). An email needs at least one
  recipient across them. Bcc addresses never appear in a header.
- **Content.** A subject is required, and so is a text body, an HTML body or both. Send both when you can: clients
  that can't show HTML show the text.
- **Attachments.** Attachments take bytes.
  - `Attachment.of(filename, contentType, bytes)` adds a file.
  - `Attachment.inline(contentId, contentType, bytes)` adds an image the HTML shows with `cid:<contentId>`. Give the
    id without angle brackets (`logo`, not `<logo>`).
  - An inline image needs an HTML body.
- **Headers.** `header(name, value)` adds your own header, and setting the same name again replaces it. mailroom
  refuses the names it writes itself: From, Sender, Reply-To, To, Cc, Bcc, Subject, Date, Message-ID, MIME-Version,
  the Content-* headers, Return-Path, and anything starting with `X-Mailroom-`.
- **Tags and metadata.** These are labels for your own tracking. Tags and metadata keys are 1 to 64 characters from
  `A-Z a-z 0-9 _ -`. Both transports carry them as the headers `X-Mailroom-Tags: order, receipt` and
  `X-Mailroom-Metadata: {"order_id":"1042"}`, which must fit on one line (998 characters).
- **Not used yet.** The builder also takes `idempotencyKey(...)` and `sendAt(Instant)`, but neither transport
  uses them yet.
  - An idempotency key is accepted and ignored.
  - An email with `sendAt` needs a transport that can schedule, so with these two `send` throws
    `NoEligibleTransportException` ("doesn't support scheduling").

`build()` checks everything at once and throws one `InvalidEmailException`. Its `problems()` lists each problem, and
never repeats a value:

```java
try {
    Email.builder().to("ann@example.com").subject(" ").tag("not a tag").build();
} catch (InvalidEmailException e) {
    for (String problem : e.problems()) {
        System.out.println(problem);
    }
}
```

```
a subject is required
a text body, an HTML body or both are required
tag 1 must be 1 to 64 ASCII letters, digits, '_' or '-'
```

Emails and addresses are safe to log. `Address.toString()` is masked as `a***@example.com`, and `Email.toString()`
shows only counts, such as `Email[to=1, cc=1, bcc=1, attachments=2, tags=2, extensions=0]`.

## Transports

A transport sends through one provider. Build it with its builder and hand it to `Mailroom.builder().transport(...)`,
or let `Mailroom.fromProperties` create it (see [Configuration](#configuration)). The `Mailroom` closes its transports
when it closes.

### SMTP2GO

> mailroom-smtp2go is unofficial: it is not affiliated with, endorsed by or supported by SMTP2GO. "SMTP2GO" is a
> trademark of its owner and is used here only to say which service the module works with.

It sends through SMTP2GO's HTTP API (`POST /v3/email/send`). To set it up:

- **A verified sender.** SMTP2GO sends only from a verified sender domain or single sender address. Any other from
  address fails as `REJECTED`.
- **An API key** with the `/email/send` endpoint enabled. Keep it in an environment variable, such as
  `SMTP2GO_API_KEY`, or a secret store, not in code or config files. A key SMTP2GO doesn't know shows only when you
  send: that send fails as `AUTHENTICATION`.
- **Your account's region:** `GLOBAL` (the default), `US`, `EU` or `AU`.

| Builder method | Property key | Default |
| --- | --- | --- |
| `apiKey(Secret)` | `api-key` | required |
| `region(Smtp2GoRegion)` | `region` (`global`, `us`, `eu`, `au`) | `GLOBAL` |
| `connectTimeout(Duration)` | `connect-timeout` | 10 s |
| `readTimeout(Duration)` | `read-timeout` | 30 s |
| `name(String)` | (the `transports.<name>` part) | `smtp2go` |

**Templates.** To send a template stored at SMTP2GO, attach `Smtp2GoOptions`. The template supplies the subject and
bodies, so the email needs none.

```java
import io.primelogiclab.mailroom.smtp2go.Smtp2GoOptions;

Email welcome = Email.builder()
        .to("ann@example.com")
        .with(Smtp2GoOptions.builder()
                .templateId("welcome")          // the template's id at SMTP2GO
                .templateData("name", "Ann")    // fills {{ name }}
                .build())
        .build();                               // no subject or body: the template has them
```

A template email goes only through SMTP2GO transports. If none is in the route, `send` throws
`NoEligibleTransportException` ("smtp: doesn't understand Smtp2GoOptions (essential)"), so the email is never sent
empty through another provider.

**Limits** are checked before sending, so mailroom can try another transport instead:

- at most 100 addresses in each of To, Cc and Bcc;
- at most 50,000,000 bytes once encoded (attachments grow by a third in base64);
- a from address and at least one To recipient;
- a subject and a body, unless a template supplies them.

The send result's message id is SMTP2GO's `email_id`. The
[mailroom-smtp2go README](https://github.com/primelogiclabio/mailroom-smtp2go#errors-and-limits) has its full error
table.

### SMTP

mailroom-smtp sends through any SMTP server. Examples are an on-premises relay, a provider's SMTP service, or Mailpit
while you develop. It is built on the Jakarta Mail 2.1 API, with Eclipse Angus Mail as the implementation.

| Builder method | Property key | Default |
| --- | --- | --- |
| `host(String)` | `host` | required |
| `security(SmtpSecurity)` | `security` (`starttls`, `smtps`, `none`) | `STARTTLS` |
| `port(int)` | `port` | 587 for STARTTLS, 465 for SMTPS, 25 for none |
| `username(String)` and `password(Secret)` | `username`, `password` | none; give both or neither |
| `connectTimeout(Duration)` | `connect-timeout` | 10 s |
| `readTimeout(Duration)` | `read-timeout` | 30 s, for each reply and each write |
| `messagesPerConnection(int)` | `messages-per-connection` | 100, for batches |
| `name(String)` | (the `transports.<name>` part) | `smtp` |

```java
SmtpTransport relay = SmtpTransport.builder()
        .host("smtp.example.com")                   // STARTTLS on port 587
        .username("apps@example.com")
        .password(Secret.env("SMTP_PASSWORD"))
        .build();
```

**Security.**

| `security` | What happens |
| --- | --- |
| `STARTTLS` (default) | Plain SMTP that must switch to TLS before the login and the message. A server that doesn't offer `STARTTLS` fails the send as `UNAVAILABLE`; it never carries on unencrypted. |
| `SMTPS` | TLS from the first byte. |
| `NONE` | No encryption. A username and password are refused unless the host is `localhost`, `127.0.0.1` or `::1`. |

With TLS, the server's certificate must chain to the JVM's trust store and name the host you connect to. Neither check
can be turned off. For a relay with a certificate from a private CA, add the CA to the trust store the JVM uses
(`javax.net.ssl.trustStore`).

**What it sends.** It sends one MIME message per email, with text and HTML as alternatives, inline images beside the
HTML, and attachments around both. Text goes as UTF-8 and binary parts as base64. The transport writes its own
`Message-ID`, which is 128 random bits, the time and the from address's domain, so it never shows your host name.
That header value, angle brackets included, is the send result's message id.

**Limits.** Before sending it checks for the following, and the server enforces its own size and recipient limits:

- a from address;
- a text or HTML body, which rules out a template email from another provider;
- an HTML body to show any inline images;
- a metadata header that fits on one line.

**Batches.** `SmtpTransport.sendBatch` sends a list over one connection with one login, and returns one result per
email, in order. `Mailroom` has no batch method in 0.1.0, so you call the transport directly. Since no `Mailroom` is
involved, there is no default sender either: set `from` on each email.

```java
import io.primelogiclab.mailroom.spi.BatchItemResult;
import io.primelogiclab.mailroom.spi.SendContext;

try (SmtpTransport smtp = SmtpTransport.builder()
        .host("localhost")
        .port(1025)
        .security(SmtpSecurity.NONE)
        .messagesPerConnection(100)                       // the default
        .build()) {
    List<BatchItemResult> results = smtp.sendBatch(emails, SendContext.builder().build());
    for (int i = 0; i < results.size(); i++) {
        BatchItemResult item = results.get(i);
        System.out.println("email " + (i + 1) + ": "
                + (item.succeeded() ? "sent" : "failed, " + item.failure().get().kind()));
    }
}
```

- After a failed email, the next one gets a new connection. The failed email isn't sent again, since it may have
  gone out.
- After `messages-per-connection` messages, the transport opens a new connection.
- If the connection or the login fails, every remaining email fails the same way.

**Errors.** Each SMTP reply maps to its kind:

| The server answers | Kind |
| --- | --- |
| 535, 534, 538 or another 5xx to the login; 530 (a login is required); or the password can't be read | `AUTHENTICATION` |
| A 4xx with enhanced code 4.7.28, or text about a rate limit | `RATE_LIMITED` |
| Any other 4xx, such as 421 or 451, and 454 to the login | `UNAVAILABLE` |
| A 5xx about the email itself: 552, x.3.4, x.2.3, x.6.x, x.1.3, 501 to `MAIL` or `RCPT` | `INVALID_MESSAGE` |
| Any other 5xx, such as an unknown recipient (5.1.1), a refused sender or relay, or spam (5.7.x) | `REJECTED` |
| No reply, before the end-of-data dot: refused, timed out, TLS failed, no `STARTTLS`, connection lost | `UNAVAILABLE` |
| No reply, after the dot | `UNKNOWN_OUTCOME` |

`statusCode()` holds the reply code, and `providerCode()` the enhanced status code, such as `5.1.1`. The server's
reply text, which can quote addresses, is never kept. SMTP has no `Retry-After`, so a rate limit always fails over.

mailroom-smtp 0.1.0 sorted failures only by when they happened, so a refused recipient or any other 5xx was
`UNKNOWN_OUTCOME` and stopped the send. Use 0.2.0.

**Virtual threads.** On Java 21 to 23, Angus Mail holds a lock while it talks to the server, so a send on a virtual
thread keeps its carrier thread busy until it finishes. From Java 24 it doesn't. This matters only if you send a lot
in parallel with `sendAsync` on Java 21 to 23.

## Configuration

There are two ways to set mailroom up. The builder (as above) suits code and frameworks that wire objects
themselves. `Mailroom.fromProperties` suits a config file: each transport is created from its `type`, by the module
that registered that type, which it finds on the classpath.

```properties
# mailroom.properties
default-from=Example App <no-reply@example.com>
routing.default=smtp2go,relay

transports.smtp2go.type=smtp2go
transports.smtp2go.region=global

transports.relay.type=smtp
transports.relay.host=smtp.example.com
transports.relay.username=apps@example.com
```

`fromProperties` takes a `Map<String, String>`. Load the file, then add the secrets from the environment so they
stay out of it:

```java
import io.primelogiclab.mailroom.Mailroom;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.Reader;
import java.nio.charset.StandardCharsets;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;

public final class MailroomFactory {

    /** Reads mailroom.properties from the classpath and adds the secrets from the environment. */
    public static Mailroom create() throws IOException {
        Properties file = new Properties();
        try (InputStream raw = MailroomFactory.class.getResourceAsStream("/mailroom.properties");
             Reader in = new InputStreamReader(raw, StandardCharsets.UTF_8)) {
            file.load(in);
        }
        Map<String, String> properties = new HashMap<String, String>();
        for (String name : file.stringPropertyNames()) {
            properties.put(name, file.getProperty(name));
        }
        putIfSet(properties, "transports.smtp2go.api-key", System.getenv("SMTP2GO_API_KEY"));
        putIfSet(properties, "transports.relay.password", System.getenv("SMTP_PASSWORD"));

        return Mailroom.fromProperties(properties);   // InvalidConfigException lists every problem
    }

    private static void putIfSet(Map<String, String> properties, String key, String value) {
        if (value != null) {
            properties.put(key, value);
        }
    }
}
```

The configuration is checked when `fromProperties` runs, not at the first send. A missing key, a misspelt one, or a
username without a password throws one `InvalidConfigException`, whose `problems()` lists every problem across all
transports. Values are never repeated, so the message is safe to log. With neither environment variable set, the
example above gives:

```
transport 'relay': 'username' needs 'password'
transport 'smtp2go': 'api-key' is required
```

A misspelt key names the keys it expected:

```
mailroom: unknown key 'retry-backof' (known keys: default-from, failover-on-unknown-outcome, max-inline-wait, retry-backoff, routing.default, transports.<name>.*)
transport 'relay': unknown key 'timeout' (known keys: connect-timeout, host, messages-per-connection, password, port, read-timeout, security, username)
```

**Keys for the whole mailroom:**

| Key | Builder method | Default | Meaning |
| --- | --- | --- | --- |
| `default-from` | `defaultFrom` | none | Sender for emails that don't set one |
| `routing.default` | `defaultRoute` | every transport, see below | Transport names to try, in order, comma-separated |
| `retry-backoff` | `retryBackoff` | `250ms` | Pause before the one retry after `UNAVAILABLE` |
| `max-inline-wait` | `maxInlineWait` | `0` | Longest `Retry-After` mailroom waits out on the same transport |
| `failover-on-unknown-outcome` | `failoverOnUnknownOutcome` | `false` | Try the next transport even when the email may have gone out |
| `transports.<name>.type` | `transport(name, ...)` | | The transport's type: `smtp2go` or `smtp` |
| `transports.<name>.<key>` | the transport's builder | | That transport's own keys, listed in [Transports](#transports) |

- **Names and durations.** Transport names use `A-Z a-z 0-9 _ -`. A duration is a number with `ms`, `s`, `m`, `h`
  or `d` (`500ms`, `30s`, `2m`), or an ISO-8601 duration such as `PT30S`. A blank value counts as not set.
- **Set `routing.default` whenever you have more than one transport.** Without it, `fromProperties` tries the
  transports in alphabetical order of their names, so `backup` would come before `primary`. With the builder, the
  default is the order you added them.

**Secrets.** Every credential is a `Secret`, which shows as `Secret[******]` when printed or logged.

- `Secret.env("NAME")` reads an environment variable at each send, so a rotated value is picked up without a
  restart. A missing variable fails that send as `AUTHENTICATION`.
- `Secret.of(supplier)` asks your own code at each send, for example a call to a secret store.
- `Secret.of(value)` holds a fixed value.

## Routing and failover

When you call `send`, mailroom:

1. **Takes the route:** the default route, or the names given to `via(...)` for this call only.
2. **Drops transports that can't carry the email.** A transport is dropped when it lacks something the email needs:
   - HTML or text bodies;
   - attachments or inline images;
   - custom headers;
   - scheduling, for `sendAt`;
   - an extension marked essential, such as an SMTP2GO template.

   It is also dropped when the email is over one of its limits, or its own precheck refuses the email. If no
   transport is left, `send` throws `NoEligibleTransportException`.
3. **Tries the rest in order**, at most twice each. After each failure, its `FailureKind` decides what happens next:

| Kind | Meaning | What mailroom does |
| --- | --- | --- |
| `UNAVAILABLE` | The provider couldn't be reached or is down, and the email wasn't taken | Retries once after `retry-backoff` (jittered between 0.5× and 1.5×), then the next transport |
| `RATE_LIMITED` | The provider is throttling you | Retries once if the provider gave a `Retry-After` no longer than `max-inline-wait`, otherwise the next transport |
| `AUTHENTICATION` | The key or login was refused, or the secret couldn't be read | The next transport |
| `REJECTED` | This provider won't send it, such as an unverified sender or a refused recipient | The next transport |
| `INVALID_MESSAGE` | The email itself is wrong, and no provider would take it | Stops |
| `UNKNOWN_OUTCOME` | The provider may already be sending it, such as after a timeout once the email was sent | Stops, unless `failover-on-unknown-outcome` is on |

- `max-inline-wait` is 0 by default, so a rate limit fails over at once. SMTP has no `Retry-After`. SMTP2GO's 429
  gives one, or a minute if it doesn't.
- `UNKNOWN_OUTCOME` stops because a second transport could deliver the email twice. Turn
  `failover-on-unknown-outcome` on only if a duplicate is better than a lost email.
- An unexpected exception from a transport counts as `UNKNOWN_OUTCOME`.
- In 0.1.0 mailroom keeps no state between sends. Every send starts at the top of its route, even when the first
  transport failed a moment ago.

A primary and a backup:

```java
Smtp2GoTransport smtp2go = Smtp2GoTransport.builder()
        .apiKey(Secret.env("SMTP2GO_API_KEY"))
        .build();
SmtpTransport relay = SmtpTransport.builder()
        .host("smtp.example.com")
        .username("apps@example.com")
        .password(Secret.env("SMTP_PASSWORD"))
        .build();

Mailroom mailroom = Mailroom.builder()
        .defaultFrom("Example App <no-reply@example.com>")
        .transport("primary", smtp2go)
        .transport("backup", relay)
        .defaultRoute("primary", "backup")      // the default: the order they were added
        .retryBackoff(Duration.ofMillis(250))   // the default pause before the one retry
        .maxInlineWait(Duration.ofSeconds(2))   // wait out a Retry-After of up to 2 s (default 0)
        .failoverOnUnknownOutcome(false)        // the default: never risk sending twice
        .build();

mailroom.send(email);                           // primary, then backup if primary fails
mailroom.via("backup").send(email);             // only backup, for this call
```

The names you give with `transport(name, ...)` appear in results, exceptions and logs.

## Results and errors

`send` returns a `SendResult`:

| Method | What |
| --- | --- |
| `transportName()` | The transport that took the email |
| `providerId()` | Its provider, such as `smtp2go` or `smtp` |
| `providerMessageId()` | The provider's id for the email: SMTP2GO's `email_id`, or the SMTP `Message-ID` |
| `status()` | `ACCEPTED` (or `SCHEDULED` for a scheduled send). Accepted means the provider took it, not that it was delivered |
| `acceptedAt()` | When |
| `attempts()` | Every attempt, failed ones first, each with its transport, duration, kind and codes |

Everything mailroom throws is unchecked, and extends `MailroomException`:

| Exception | When | What it holds |
| --- | --- | --- |
| `SendFailedException` | The transports tried all failed, or a failure stopped the route | `kind()`, `transportName()`, `providerId()`, `statusCode()`, `providerCode()`, `retryAfter()`, `attempts()` |
| `NoEligibleTransportException` | No transport in the route can carry the email | `skipReasons()`: each transport's reason |
| `InvalidEmailException` | `build()`, a bad address, or no sender and no `defaultFrom` | `problems()` |
| `InvalidConfigException` | `fromProperties` with a missing or unknown key | `problems()` |

`send` on a closed `Mailroom` throws `IllegalStateException`. If several transports failed, the
`SendFailedException` describes the last failure, and `attempts()` has them all.

A typical way to handle a send:

```java
try {
    SendResult result = mailroom.send(email);
    System.out.println("Sent through " + result.transportName()
            + " after " + result.attempts().size() + " attempt(s)");
} catch (SendFailedException e) {
    switch (e.kind()) {
        case INVALID_MESSAGE:
            // The email itself is wrong: fix it, don't retry.
            System.out.println("Refused as invalid: " + e.getMessage());
            break;
        case UNKNOWN_OUTCOME:
            // It may have been sent: don't resend blindly.
            System.out.println("Outcome unknown: " + e.getMessage());
            break;
        default:
            // Every transport tried failed: try again later, for example from a queue.
            System.out.println("Not sent: " + e.kind() + " after " + e.attempts().size() + " attempt(s)");
    }
} catch (NoEligibleTransportException e) {
    // No transport can carry this email at all.
    for (Map.Entry<String, String> skipped : e.skipReasons().entrySet()) {
        System.out.println(skipped.getKey() + " skipped: " + skipped.getValue());
    }
}
```

Exception messages start with the kind, such as `UNKNOWN_OUTCOME via primary: ...`. Addresses in them are masked,
and a provider's own error text, which can quote addresses, is never kept.

## Sending asynchronously

`sendAsync` returns at once with a `CompletableFuture<SendResult>`, and the send runs on mailroom's executor:

```java
CompletableFuture<SendResult> future = mailroom.sendAsync(email);
future.whenComplete((result, failure) -> {
    if (failure == null) {
        System.out.println("Sent through " + result.transportName());
        return;
    }
    Throwable cause = failure instanceof CompletionException ? failure.getCause() : failure;
    if (cause instanceof SendFailedException) {
        System.out.println("Not sent: " + ((SendFailedException) cause).kind());
    } else {
        System.out.println("Not sent: " + cause);
    }
});
```

- **Failures arrive through the future.** Every failure, a missing sender included, completes the future. In
  `whenComplete`, `exceptionally` and `join()` it is wrapped in a `CompletionException`, and `get()` wraps it in an
  `ExecutionException`. The `SendFailedException` is the cause.
- **The default executor.** On Java 21 and newer, each send gets a virtual thread, with either set. On older JVMs it
  runs on a pool of 2 to 8 daemon threads named `mailroom-send-N`, with a queue of 1000. When the queue is full,
  `sendAsync` sends on the calling thread.
- **Your own executor.** Pass one with `Mailroom.builder().executor(...)`. mailroom never shuts down an executor you
  gave it.

## Logging and metrics

mailroom logs through `java.util.logging`, so core has no logging dependency. It uses one logger,
`io.primelogiclab.mailroom`. With SLF4J or Log4j, route it there with their JUL bridge (`jul-to-slf4j` or
`log4j-jul`).

| Level | What |
| --- | --- |
| `INFO` | Each sent email: transport, provider, attempts and the message id |
| `WARNING` | Each failed send: its kind, attempts and the transports tried; and a listener that threw |
| `FINE` | Each attempt and what happens next; each skipped transport and why |

```
INFO: sent via backup (in-memory) after 3 attempts, messageId in-memory-1
WARNING: send failed: UNAVAILABLE after 3 attempts (primary, backup)
```

Log lines never contain a full address (they're masked), a subject, a body, a header, a secret or a provider's
error text.

Angus Mail, under mailroom-smtp, logs the whole SMTP conversation at `FINE` and below, addresses and message
included, and logs the transport's own part of it under `io.primelogiclab.mailroom.smtp.internal`. So the transport
pins the `org.eclipse.angus.mail`, `jakarta.mail` and `io.primelogiclab.mailroom.smtp.internal` loggers to `INFO`, as
long as you haven't set their levels. That way a debug level set for everything doesn't show the conversation. If
you set them to `FINE` yourself, they stay there, with one warning, and the login is still never logged.

**Metrics.** For metrics or tracing, add a `MailroomListener` and override only the events you need:

- `onSkip(email, transportName, reason)`
- `onAttempt(email, attempt)`
- `onSuccess(email, result)`
- `onFailure(email, failure)`

```java
import io.primelogiclab.mailroom.Attempt;
import io.primelogiclab.mailroom.Email;
import io.primelogiclab.mailroom.MailroomListener;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

/** Counts attempts per transport and outcome, such as "primary.sent" or "primary.UNAVAILABLE". */
public final class SendCounters implements MailroomListener {

    private final Map<String, LongAdder> counts = new ConcurrentHashMap<String, LongAdder>();

    @Override
    public void onAttempt(Email email, Attempt attempt) {
        String outcome = attempt.succeeded() ? "sent" : attempt.failureKind().get().name();
        count(attempt.transportName() + "." + outcome);
    }

    @Override
    public void onSkip(Email email, String transportName, String reason) {
        count(transportName + ".skipped");
    }

    private void count(String key) {
        counts.computeIfAbsent(key, k -> new LongAdder()).increment();
    }

    public long get(String key) {
        LongAdder adder = counts.get(key);
        return adder == null ? 0 : adder.sum();
    }
}
```

- Add a listener with `Mailroom.builder().listener(...)`, which you can call more than once, or with
  `Mailroom.fromProperties(properties, listener)`.
- Listeners run in order, on the thread doing the send, so keep them quick and thread-safe.
- An exception from a listener is logged and never changes the send.
- `Attempt.duration()` gives each attempt's time, for a timer.

## Testing your app

`mailroom-test` has two transports that plug in like any other. They let your tests check what was sent and how
failures are handled, with no server.

Code that sends email should depend only on the `Mailroom`, never on a provider:

```java
public class WelcomeMailer {

    private final Mailroom mailroom;

    public WelcomeMailer(Mailroom mailroom) {
        this.mailroom = mailroom;
    }

    public void welcome(String address, String name) {
        mailroom.send(Email.builder()
                .to(address)
                .subject("Welcome, " + name)
                .text("Thanks for signing up, " + name + ".")
                .tag("welcome")
                .build());
    }
}
```

**`InMemoryTransport`** takes every email and keeps it:

```java
import io.primelogiclab.mailroom.test.InMemoryTransport;

@Test
void sendsOneWelcomeEmail() {
    InMemoryTransport outbox = InMemoryTransport.named("outbox");
    try (Mailroom mailroom = Mailroom.builder()
            .defaultFrom("Example App <no-reply@example.com>")
            .transport(outbox)
            .build()) {

        new WelcomeMailer(mailroom).welcome("ann@example.com", "Ann");

        Email sent = outbox.assertSentOne("ann@example.com", "welcome");
        assertEquals("Welcome, Ann", sent.subject().get());
    }
}
```

- To read what was sent: `sent()`, `sentCount()`, `lastSent()`, `sentTo(address)`, `sentWithTag(tag)` and `clear()`.
- The assertions throw `AssertionError`, so they work with any test framework: `assertSentOne(to)`,
  `assertSentOne(to, tag)`, `assertSentCount(n)` and `assertNothingSent()`.

**`ScriptedTransport`** plays a script, one step per call. Use it to test failover and error handling:

```java
import io.primelogiclab.mailroom.test.ScriptedTransport;

@Test
void failsOverWhenThePrimaryIsDown() {
    ScriptedTransport primary = ScriptedTransport.builder("primary")
            .thenAlwaysFail(FailureKind.UNAVAILABLE)
            .build();
    InMemoryTransport backup = InMemoryTransport.named("backup");

    try (Mailroom mailroom = Mailroom.builder()
            .defaultFrom("Example App <no-reply@example.com>")
            .transport(primary)
            .transport(backup)
            .retryBackoff(Duration.ZERO)            // no pause in tests
            .build()) {

        SendResult result = mailroom.send(email);

        assertEquals("backup", result.transportName());
        assertEquals(3, result.attempts().size());  // primary, primary again, backup
        primary.assertCalls(2);
        backup.assertSentOne("ann@example.com");
    }
}
```

- **Steps:** `succeed()`, `fail(kind)`, `fail(kind, status)`, `rateLimited(retryAfter)`, `succeedAfter(delay)` and
  `failAfter(delay, kind)`.
- **After the script runs out:** `thenAlwaysSucceed()`, which is the default, or `thenAlwaysFail(kind)`.
- **Skipping:** `rejectPrecheck(reason)` makes mailroom skip the transport.
- **Checking:** `calls()`, `received()` and `assertCalls(n)`.

`UNAVAILABLE` is retried once on the same transport, so it takes two failing steps to move a send to the next
transport.

**Against a real server.** For an integration test of the SMTP path, point an `SmtpTransport` at Mailpit, as in the
[quick start](#quick-start). Mailpit's API (`GET http://localhost:8025/api/v1/messages`) shows what arrived.

## Lifecycle

- **One per app.** Build one `Mailroom` and share it: it is thread-safe. Build the transports once too.
- **Close it when the app stops.** `close()` waits up to 10 seconds for sends still running on the executor mailroom
  created, then closes every transport. After that, `send` throws `IllegalStateException`.
- **Views.** `via(...)` returns a view that shares the mailroom. Closing a view does nothing.
- **Frameworks.** In a framework, register the `Mailroom` as a single shared bean with `close` as its shutdown
  method. Spring, for one, calls a bean's `close()` at shutdown on its own.

## Versions

| Module | Version | Runs on |
| --- | --- | --- |
| mailroom (`mailroom-core`, `mailroom-test`) | 0.1.0 | Java 21+ ; `-java8` set: Java 8 |
| mailroom-smtp2go | 0.1.0 | The same, on mailroom 0.1.x |
| mailroom-smtp | 0.2.0 | The same, on mailroom 0.1.x, with Jakarta Mail API 2.1.5 and Angus Mail 2.0.5 |

Not there yet:

- a batch method on `Mailroom`;
- remembering that a transport is down between sends.

The version is 0.x, so a minor version may still change the API. Each repository's changelog says what changed.

## Links

- [mailroom](https://github.com/primelogiclabio/mailroom): core, the test kit, and the [changelog](../CHANGELOG.md)
- [mailroom-smtp2go](https://github.com/primelogiclabio/mailroom-smtp2go): the SMTP2GO transport, with its full error
  table and limits
- [mailroom-smtp](https://github.com/primelogiclabio/mailroom-smtp): the SMTP transport, with its security and error
  details
- [Mailpit](https://mailpit.axllent.org/): the local SMTP server used in this guide

---

*mailroom is licensed under the Apache License 2.0.*
