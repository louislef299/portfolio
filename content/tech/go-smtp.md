---
title: "Go SMTP"
date: 2026-11-01T13:02:22-06:00
draft: false
tags:
  - go
  - smtp
---

Recently, I've been asked to start ingesting email into a software system I own
by monitoring emails using [Microsoft Graph APIs][]. Easy enough, but it made me
realize I really don't know a whole lot about [SMTP][], and figured it will be
important to understand before implementing the different abstraction layers
within the ingestion subsystem. Hoping to keep this one quick.

## What is SMTP?

It is a message _transfer_ protocol to either move messages along a destination
route (relay) or to deliver finished (complete) messages mostly in [MIME
format][].

Originator, Delivery, Relay, and Gateway Systems

[Microsoft Graph APIs]:
  https://learn.microsoft.com/en-us/graph/outlook-get-mime-message
[MIME format]: https://en.wikipedia.org/wiki/MIME
[SMTP]: https://www.rfc-editor.org/rfc/rfc5321.html
