---
title: "Self Attestation"
author: [ "Richard Cheney" ]
draft: true
weight: 100
menu:
  side:
    parent: pal
    identifier: pal-attestation
---

I have created a Bash script, [pal_attestation.sh](https://gist.github.com/richeney/60f487bf788cfd52c89cfd7800d5adef), that you are free to use if it helps you to display information about Partner Admin Link. This is useful if you need to copy and paste the output to prove that a link is in place for that customer context. You can copy and paste the output, pipe it through to jq, or redirect to a file.

You first need to authenticate and ensure that you are in the correct customer context.

```bash
curl -sSL https://aka.ms/pal/attestation | bash
```
