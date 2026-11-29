# mailroom

Small Java email API with pluggable provider modules: the core library, HTTP helper, test kit and provider contract tests.

Your code sends through one small API. Each email provider (SMTP2GO, SendGrid, Resend, Microsoft 365, plain SMTP)
is a separate module with its own releases, found at runtime with `java.util.ServiceLoader`. An app can run several
providers at once, route messages between them and fail over when one is down. Adding a provider never needs a new
release of the core.

> **Status:** 0.1.0 is released: the Java 21 set (`mailroom-core`, `mailroom-test`, `mailroom-http`,
> `mailroom-tck`) and the Java 8 set (`mailroom-core-java8`, `mailroom-test-java8`, `mailroom-http-java8`,
> `mailroom-tck-java8`). The first transports,
> [mailroom-smtp2go](https://github.com/primelogiclabio/mailroom-smtp2go) and
> [mailroom-smtp](https://github.com/primelogiclabio/mailroom-smtp), are released with it. Snapshots of the next
> version are published from `main`.

## Modules

Every module comes in two sets with the same version, packages and API: unsuffixed artifacts compiled for Java 21,
and `-java8` twins compiled for Java 8. The Java 21 set implements the same API with records (`SendResult`,
`Attempt`, `Precheck`, `Capability`, `TransportCapabilities`, `SendContext`, `BatchItemResult`), a sealed
`MailroomException` hierarchy, virtual threads without reflection, and `java.net.http.HttpClient` as
`mailroom-http`'s built-in engine (the `HttpURLConnection` one stays available as `HttpEngines.urlConnection()`).

| Artifact | What it holds | Depends on |
| --- | --- | --- |
| `mailroom-core` (Java 21) | The same as `mailroom-core-java8` | JDK only |
| `mailroom-test` (Java 21) | The same as `mailroom-test-java8` | core |
| `mailroom-http` (Java 21) | The same as `mailroom-http-java8`, with the `HttpClient` engine built in | core, jackson-core 2.x |
| `mailroom-tck` (Java 21) | The same as `mailroom-tck-java8` | core, junit-jupiter-api |
| `mailroom-core-java8` | The `Email` model, the `Mailroom` sending API, the router and the provider SPI | JDK only |
| `mailroom-http-java8` | Shared HTTP and JSON plumbing for provider modules (for provider authors, not application API) | core, jackson-core 2.x |
| `mailroom-test-java8` | `InMemoryTransport` and `ScriptedTransport` for application tests | core |
| `mailroom-tck-java8` | Contract tests every transport module extends (mapping, failures, redaction, precheck; see [its README](mailroom-tck-java8/README.md)), and `StubHttpServer`, a local HTTP server that records requests and plays scripted responses, delays and dropped connections | core, junit-jupiter-api |

Provider modules live in their own repos, for example
[mailroom-smtp](https://github.com/primelogiclabio/mailroom-smtp) and
[mailroom-smtp2go](https://github.com/primelogiclabio/mailroom-smtp2go).

## Using it

> **New to mailroom?** [The guide](docs/guide.md) walks through everything an app needs: which jars, a first email
> through Mailpit, SMTP2GO and SMTP, configuration, failover, errors, async sending, logging and tests, with examples
> that compile against the current releases.

Build an `Email`, then send it through a `Mailroom` that knows your transports:

```java
Mailroom mailroom = Mailroom.builder()
    .defaultFrom("PrimeLogicLab <no-reply@primelogiclab.io>")
    .transport("primary", primaryTransport)     // from a provider module, such as mailroom-smtp2go
    .transport("backup", backupTransport)       // such as mailroom-smtp
    .build();

Email email = Email.builder()
    .to("player@example.com")
    .subject("Your tee time is confirmed")
    .text(textBody)
    .html(htmlBody)
    .tag("booking")
    .build();                                   // throws InvalidEmailException if anything is wrong

SendResult result = mailroom.send(email);       // primary, then backup if primary is down
mailroom.via("backup").send(email);             // only backup, for this call
mailroom.sendAsync(email);                      // on a virtual thread on Java 21+, a small pool on Java 8
```

Or configure it with properties; each provider module is found on the classpath by its `type`:

```properties
default-from=PrimeLogicLab <no-reply@primelogiclab.io>
transports.primary.type=smtp2go
transports.primary.api-key=...
transports.backup.type=smtp
transports.backup.host=smtp.example.com
routing.default=primary,backup
```

```java
Mailroom mailroom = Mailroom.fromProperties(properties);   // fails at startup on any unknown or missing key
```

Failures are sorted into one `FailureKind`: `UNAVAILABLE` is retried once and then fails over, `REJECTED` and
`AUTHENTICATION` fail over, `INVALID_MESSAGE` stops, and `UNKNOWN_OUTCOME` (the provider may already be delivering it)
stops unless you turn on `failoverOnUnknownOutcome`. For tests, `mailroom-test` has `InMemoryTransport` and
`ScriptedTransport`.

## Logging and metrics

mailroom logs through `java.util.logging` to one logger, `io.primelogiclab.mailroom`, so core has no logging
dependency. SLF4J and Log4j users route it with their JUL bridge (`jul-to-slf4j`, `log4j-jul`).

| Level | What |
|---|---|
| `INFO` | each sent email: transport, provider, attempt count and the provider's message id |
| `WARNING` | each failed send: its `FailureKind`, attempt count and the transports tried; a listener that threw |
| `FINE` | each attempt and what happens next (retry, next transport, stop); each skipped transport and why |

Log lines never contain a recipient (addresses are masked, such as `p***@example.com`), a subject, a body, a header,
a secret or an exception's cause.

For metrics or tracing, add a `MailroomListener`. Override only the events you need:

```java
Mailroom mailroom = Mailroom.builder()
    .transport("primary", primaryTransport)
    .listener(new MailroomListener() {
        @Override
        public void onAttempt(Email email, Attempt attempt) {
            registry.timer("mailroom.attempt", "transport", attempt.transportName(),
                    "outcome", attempt.succeeded() ? "sent" : attempt.failureKind().get().name())
                .record(attempt.duration());
        }
    })
    .build();

Mailroom fromProps = Mailroom.fromProperties(properties, listener);
```

Events are `onSkip`, `onAttempt`, `onSuccess` and `onFailure`, called in order on the sending thread, so keep
listeners quick and thread-safe. An exception from a listener is logged and never changes the send.

## Getting the artifacts

Artifacts are published to `https://repo.primelogiclab.io`, which can be read without signing in: releases to
`releases`, and snapshots of `main` to `snapshots`. Add:

```xml
<repositories>
    <repository>
        <id>primelogiclab-releases</id>
        <url>https://repo.primelogiclab.io/releases</url>
        <snapshots><enabled>false</enabled></snapshots>
    </repository>
    <repository>
        <id>primelogiclab-snapshots</id>
        <url>https://repo.primelogiclab.io/snapshots</url>
        <releases><enabled>false</enabled></releases>
        <snapshots><enabled>true</enabled></snapshots>
    </repository>
</repositories>
```

Coordinates: groupId `io.primelogiclab.mailroom`, artifactIds as above, version `0.1.0`. Only the `releases`
repository is needed for a release.

## Building

Requires Maven 3.9 or newer (or the included wrapper) and JDK 21 or newer to build:

```
./mvnw verify
```

The `-java8` jars are Java 8 bytecode; each one has a `java8-set` file, which tells mailroom-parent 0.3.0 to build it
for Java 8 and run its tests on JDK 8. Tests that both sets share live in `shared-tests/<core|http|test|tck>`, added to each module's tests;
tests of one set's implementation stay in that module. Each set is tested on its own JDKs: the Java 21 set on 21 and 25,
the Java 8 set on 8 only, so a build that runs the tests needs JDK 8 in `~/.m2/toolchains.xml` (see
[mailroom-parent](https://github.com/primelogiclabio/mailroom-parent#running-the-tests-on-another-jdk)). A plain
`./mvnw verify` tests the Java 21 set on Maven's JDK and the Java 8 set on JDK 8; to test one JDK, pass its version,
which skips the other set's tests:

```
./mvnw verify -Dtest.jdk=8
./mvnw verify -Dtest.jdk=25
```

CI runs the Java 8 set's tests on JDK 8 and the Java 21 set's on JDK 21 and 25.

`mailroom-api-check`, a test-only module that is never published, compares the two sets' public API module pair by
module pair: every public type outside `internal` packages and its public and protected members, with their generic
signatures. It fails on any difference not listed in
[`api-differences.txt`](mailroom-api-check/src/test/resources/api-differences.txt), and on listed ones that no longer
occur. When it fails it prints the exact lines; make the sets match, or add the line with a comment saying why.

## Compatibility

| mailroom | Runs on | Built with |
| --- | --- | --- |
| 0.1.x | Java 21, 25 | Maven 3.9+, JDK 21+ and a JDK 8 toolchain, [mailroom-parent](https://github.com/primelogiclabio/mailroom-parent) 0.3.0 |
| 0.1.x, `-java8` set | Java 8 | The same |

## License

[Apache License 2.0](LICENSE)
