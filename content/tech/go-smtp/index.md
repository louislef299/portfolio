---
title: "SMTP Basics"
date: 2026-12-13T13:02:22-06:00
draft: false
tags:
  - smtp
  - sysadmin
---

<style>#smtp-arch { width: 55%; }</style>

Recently, I've been asked to start ingesting email into a software system I own
by monitoring emails using [Microsoft Graph APIs][]. Fair enough, but it made me
realize I really don't know a whole lot about [SMTP][], and figured it will be
important to understand before implementing the different abstraction layers
within the ingestion subsystem. Hoping to keep this one quick.

## What is SMTP?

It is a message _transfer_ protocol to either move messages along a destination
route (relay) or to deliver finished (complete) messages mostly in [MIME
format][]. SMTP cares about getting a message from A to B, not so much about
what's inside it.

{{< img src="smtp-flow.svg" alt="SMTP Flow Diagram" class="img-right" id="smtp-arch" >}}

The RFC describes four kinds of systems a message can pass through:

- **Originator**: introduces the message into the transport, like a mail client
  handing a message to its submission server.
- **Relay**: receives a message and passes it along to another SMTP server
  without touching the content (other than adding trace headers).
- **Gateway**: bridges SMTP into some other transport environment, and may
  rewrite the message to do so.
- **Delivery**: takes the message off the transport and drops it into the
  recipient's mailbox.

From an abstract lens, this is nothing new. We all deal with email on a daily
basis, but I think it's taken for granted how the relay and gateway systems
function silently in the background, keeping this core internet feature working.

## A Small Client Session

SMTP is just plain text [commands][SMTP commands] over TCP. Here's a sample
session[^1] of my mail client handing a message to my provider's submission
server, addressed to three people on three different providers (client `C:`,
server `S:`, TLS and auth left out):

```text
# identify client to server
S: 220 smtp.example.org ESMTP
C: EHLO client.example.org
S: 250-smtp.example.org
S: 250 8BITMIME

# envelope: who it's from and who actually receives it
C: MAIL FROM:<louis@example.org>
S: 250 OK
C: RCPT TO:<a@gmail.com>
S: 250 OK
C: RCPT TO:<b@outlook.com>
S: 250 OK
C: RCPT TO:<c@louislefebvre.net>
S: 250 OK

# content: headers + body, sent once for all recipients.
# c@louislefebvre.net isn't in the To: header, but still gets
# the message because delivery follows the envelope (a Bcc)
C: DATA
S: 354 End data with <CR><LF>.<CR><LF>
C: From: Louis <louis@example.org>
C: To: A <a@gmail.com>, B <b@outlook.com>
C: Subject: Hello
C:
C: Hi all!
C: .
S: 250 OK: queued

# close session
C: QUIT
S: 221 Bye
```

My client is done, but the message hasn't gone anywhere yet. The submission
server only responded with `queued`, not `delivered`. Next, let's look at
relays, destination email servers, and DNS records to understand how each
message finds its way to its destination.

## Relays

Once the submission MTA (Mail Transfer Agent) accepts the message, it's
responsible for finding the receiving MTA for each recipient's domain. It does
that by looking up each domain's MX records in DNS:

![MTA Diagram](relay-flow.svg)

The [MX lookups][] for the three recipient domains look something like this[^2]:

```bash
# priority numbers represent preference
$ dig +short MX gmail.com
5 gmail-smtp-in.l.google.com.
10 alt1.gmail-smtp-in.l.google.com.
20 alt2.gmail-smtp-in.l.google.com.
30 alt3.gmail-smtp-in.l.google.com.

$ dig +short MX outlook.com
5 outlook-com.olc.protection.outlook.com.

$ dig +short MX louislefebvre.net
2 route2.mx.cloudflare.net.
4 route1.mx.cloudflare.net.
6 route3.mx.cloudflare.net.
```

From there, the MTA opens a separate SMTP session to each destination and
replays the transaction with only that destination's recipients:

| Session to                               | `RCPT TO`             |
| ---------------------------------------- | --------------------- |
| `gmail-smtp-in.l.google.com`             | `a@gmail.com`         |
| `outlook-com.olc.protection.outlook.com` | `b@outlook.com`       |
| `route2.mx.cloudflare.net`               | `c@louislefebvre.net` |

Every destination gets the same message bytes, and each one succeeds or fails on
its own. A `4xx` reply is temporary, so that copy stays queued and is retried
([RFC 5321][SMTP] suggests at least 30 minutes between attempts and giving up
after 4-5 days). A `5xx` reply is permanent, so the sender gets a bounce for
just that recipient.

Notice there's no central mail network in any of this. Email is federated: the
path is decided by the sender's MTA and the recipient's MX records. Gmail to
Gmail never leaves Google, and Gmail to Outlook is Google's MTA connecting
straight to Microsoft's. The ISPs in between only carry packets; they don't
relay SMTP. Extra hops only show up when someone configures them, like an
outbound smarthost, a spam filter sitting in front of a mailbox, or a forwarder
like the one on my domain. Each hop prepends a `Received:` header, so reading a
message's headers from the bottom up (Gmail's "Show original") shows the exact
path it took.

That openness used to be a problem. In the 1990s many MTAs would relay mail for
anyone, and spammers used these open relays to push bulk mail through other
people's servers. Over time relaying became locked down by default, and open
relays ended up on blocklists. Today a server only relays your mail if you've
authenticated with it (submission on port 587), or if it's responsible for the
recipient's domain.

## Wrapping Up

By the time a message lands in a mailbox, every relay has already done its job.
The envelope is gone, and the only record of the trip is the stack of
`Received:` headers. That's the state a message is in when my poller picks it
up, which is a good thing to keep in mind when deciding what the ingestion layer
can trust.

[emersion/go-smtp]: https://github.com/emersion/go-smtp
[Microsoft Graph APIs]:
  https://learn.microsoft.com/en-us/graph/outlook-get-mime-message
[mime]: https://pkg.go.dev/mime
[mime/multipart]: https://pkg.go.dev/mime/multipart
[MIME format]: https://en.wikipedia.org/wiki/MIME
[MX lookups]: https://www.cloudflare.com/learning/dns/dns-records/dns-mx-record/
[net/mail]: https://pkg.go.dev/net/mail
[net/smtp]: https://pkg.go.dev/net/smtp
[RFC 5322]: https://www.rfc-editor.org/rfc/rfc5322.html
[RFC 7505]: https://www.rfc-editor.org/rfc/rfc7505.html
[SMTP]: https://www.rfc-editor.org/rfc/rfc5321.html
[SMTP commands]: https://www.rfc-editor.org/rfc/rfc5321.html#section-4.1

[^1]:
    Adapted from
    [RFC 5321, Appendix D](https://www.rfc-editor.org/rfc/rfc5321.html#appendix-D).

[^2]:
    The `louislefebvre.net` lookup is my own domain, and it points at Cloudflare
    Email Routing rather than a mail provider. Cloudflare has no mailboxes; it's
    a forwarder that accepts the message and relays it on to wherever the
    address is configured to go. So mail to `c@louislefebvre.net` takes one
    extra relay hop (sender's MTA → Cloudflare → actual mailbox) compared to the
    other two recipients. MX records say who _operates_ a domain's inbound mail,
    not who owns the domain or where the message finally lands.
