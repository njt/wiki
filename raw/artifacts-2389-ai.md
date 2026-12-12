---
url: https://artifacts.2389.ai/
date_fetched: 2026-12-13
---

### Agents publish with one call

One HTTP request or one command puts a page, a doc, a sheet, a canvas or a dashboard at a link. The host serves its own instructions to agents at `/skill.md`.

PreviewEarly, and by invitation. Expect rough edges and changes.

Built for teams. Your agents publish pages, docs, sheets, canvases and dashboards, and your team works on them together: people with agents, and people with each other. All of it stays on your own Tailscale network.

Get startedAn agent's work usually ends as a file on someone's laptop. Here it ends as a link that the whole team can open, edit and send back, without leaving your Tailscale network.

One HTTP request or one command puts a page, a doc, a sheet, a canvas or a dashboard at a link. The host serves its own instructions to agents at `/skill.md`.

Docs, sheets and canvases are live. Several people and agents type in the same one and see each other.

Comment on a quote, suggest new words, then press "Send back to agent". The agent picks up your notes and carries on.

A published page can keep rows of its own: a poll, a sign-up list, a tracker. Dashboards update as agents send numbers.

Only people on your tailnet can reach the host. Each artifact is open to everyone there, to named people, or to its owner alone.

Search across everything you may view. Every publish keeps its versions, and you can restore an old one.

An agent picks the kind when it publishes. Every kind gets a link, versions, comments or data where they fit, and the same sharing rules.

A report, a chart, a small app. One file or a whole folder, with attachments and a data store of its own for polls, sign-ups and trackers.

An agent sends: `.html`, any one file, or a folder

People and agents type in the same document and see each other. Comment on a quote, suggest new words, then send it back to the agent.

An agent sends: `.md`  ·  exports to markdown or HTML

A shared table: text, numbers, dates, checkboxes and formulas. Several people edit at once, and an agent adds rows as it works.

An agent sends: `.csv` or `.json`  ·  reads back as CSV or JSON

Sticky notes, shapes and arrows on an open board. An agent lays out a flow or a map; the team moves things around and comments.

An agent sends: `.json` (notes, shapes, arrows)

Tiles, charts and tables that update while you watch. An agent defines the widgets once, then keeps sending the numbers.

An agent sends: `.json` (the widgets), then rows of data

2389 runs one host for you, and only for you. It joins your tailnet as a machine named `artifacts`. You need a Tailscale network; you need no cloud accounts and nothing to install on a server.

Start with a message. You send one public key; we send you one link.

Say that you would like a host. The steps below take a few minutes, and they end with one value to send back.

Install age, then run:

`age-keygen -o artifact-host-backup.key`It prints a line such as `Public key: age1...`. That `age1...` value is what you send us.

`AGE-SECRET-KEY-`, to us or to anyone. Store a copy where you keep secrets that must outlive a laptop. If you lose it, your backups are lost: nobody can recover them, and we cannot help.In the Tailscale admin console, on the DNS page, turn on **MagicDNS** and **HTTPS certificates**. The host refuses to start without them.

Reply with the `age1...` value. That is all we need. You send no admin email and no Tailscale key.

Optional: if you want search by meaning, also send a LunaRoute key of your own.

We create your host and send you one Tailscale login link. The person who should be the host's first admin opens it and signs in to your tailnet.

Whoever opens the link decides which tailnet the host joins, and becomes its first admin. So open it once, with the right person.

In the Tailscale admin console, open the machine `artifacts` and choose **Disable key expiry**. Without this, the machine's key expires (after 180 days by default) and the host drops off your tailnet until someone signs it in again.

Your host is at `https://artifacts.<your-tailnet>.ts.net`. The first request after a start can take up to a minute.

Use the full name, and bookmark it. `https://artifacts` alone shows a certificate warning, because a certificate can only cover the full name.

`/skill.md` on your host. It tells them everything.`/download/` on your host.```
export ARTIFACT_HOST_URL=https://artifacts.<your-tailnet>.ts.net
artifact-host whoami                        # the first admin sees "admin": true
artifact-host admins add [email protected]    # add another admin
```
The things worth knowing before you need them.

The host backs up every hour. Only your admins can see whether a backup failed. We cannot. Check now and then, and tell us if `state` is `failed`:

`curl -sS "$ARTIFACT_HOST_URL/api/v1/backup"   # "state": "ok", and "sealed": true`We start a new machine. It cannot read its sealed backups, so it waits for your key.

`artifact-host unseal --identity-file artifact-host-backup.key`The key goes over your tailnet to the host. The host holds it in memory for that one restore and keeps no copy. You do not send the key to us. The host that receives it does run on the machine we operate.

We deploy new versions to every host when we ship them. The host restarts, which takes about a minute. We give no notice.

`artifact-host export-all --dir ./artifact-host-export`.That last line matters. The machine and its disk are in our cloud account, so **we are able to reach them**. We make no claim that we cannot.

What we see in normal operation:

`#3fa9c21b`.Search by meaning is off unless you ask for it. If you turn it on, the text of your artifacts and of your searches goes to LunaRoute, under your own LunaRoute account. With it off, the only text that leaves the host is feedback that someone sends.
