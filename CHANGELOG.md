# Changelog

## 0.2.0

- **Works with Hermes 0.22.5 and later, checked on 0.23.4.** The plugin no longer assumes a Hermes version. It checks what the gateway offers and adapts, so new Hermes releases don't need a plugin update.
- **Signed requests:** the phone now signs each request with the bridge token instead of sending the token, and the bridge signs its reply so the phone can tell it's talking to the right PC. Clanker 1.3.0-beta.8 and later require this. Older Clanker versions keep working. Pairing is unchanged.
- **Prompts:**
  - Questions from the agent reach the phone with their choices.
  - Approval requests show the description and the command.
  - A question or approval answered in Hermes Desktop now clears on the phone instead of waiting there.
- **Effort levels:** the `ultra` level, and any new level a future Hermes catalogue offers, can be chosen.
- **Reliability:** after a gateway restart the bridge falls back to polling a turn's status instead of reporting a connection error. Malformed or unknown events are ignored.
- **Optional fixes:** the settings page says when this Hermes doesn't stream the model's reasoning or usage meters, and the README explains the optional fixes that add them. The fixes detect a Hermes that already does this and change nothing there.
- **Hardening:**
  - Requests naming unknown sessions or runs are refused.
  - Event streams, request time and header time are capped.
  - Downloads are served as attachments.
  - On Windows, `pairing.json` (which holds the token) is readable only by you.
- **Performance:**
  - While a reply streams, saves are batched.
  - Finished turns are slimmed, and turns older than 30 days are pruned. Their files stay downloadable.
  - Unchanged workspace files aren't read again, and dependency folders such as `node_modules` and `.git` are skipped.

## 0.1.2

- Fix the bridge not starting with the gateway: Hermes can load plugins before the gateway marks itself (`_HERMES_GATEWAY`), so the plugin took the gateway for another process. It now also recognises the gateway's command line (`gateway run`), and otherwise waits up to two minutes for the mark.

## 0.1.1

- Fix the bridge not starting after a gateway restart: Hermes loads a plugin several times as the gateway starts, and a newer copy gave up while an older one still held the profile's lock. It now waits and takes over when the older copy unloads.
- Retry status and pairing writes that Windows refuses while the settings page is reading them.

## 0.1.0

- Run the Clanker bridge as a Hermes plugin: the gateway starts it on Hermes's own Node, keeps it running and stops it with itself. Only one gateway per profile runs it.
- Read Hermes's API server address and key from Hermes; the phone gets its own bridge token, created on first start.
- Show the pairing QR code, addresses and token in Hermes Desktop under Settings → Plugins → Clanker bridge, and in a private `pairing.html`.
- Take over a bridge run from a Clanker checkout (`import_from`), keeping its token, chats and files.
- A chat can switch to any of Hermes's models after it starts.
