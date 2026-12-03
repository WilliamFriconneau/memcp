# Pensine

Pensine stores notes and files for assistants over MCP. Each Home Assistant user
has their own account and grants access to spaces through connections.

## First start

1. Start the add-on and open **Pensine** from the Home Assistant sidebar.
2. Open the add-on log. If it shows a Tailscale approval URL, open it and approve
   the node. A Tailscale auth key can replace this step.
3. Enable Funnel for the node in your tailnet. If the log says Funnel could not
   start, follow the setup link it shows, then restart the add-on.
4. Once the public address appears in the log, set your account's MCP alias on
   the Pensine page. Use `https://<node>.<tailnet>.ts.net/mcp/<alias>` as the
   connector address.

Funnel uses HTTPS on port 443 for MCP and OAuth. Open the Pensine admin page
through Home Assistant ingress.

## Connecting an assistant

For an OAuth connector, generate a one-time code on the Pensine page. Enter it
when the connector asks you to sign in, then choose the spaces and permissions
to grant.

An assistant that registers itself can only send the person back to this machine or to the
hosts of well-known assistants (claude.ai, claude.com, chatgpt.com, chat.openai.com,
platform.openai.com). If your assistant is refused with `invalid_redirect_uri`, add its host to
`oauth_redirect_hosts` (a host name, `*.domain`, or `*` for any host). The consent page always
shows the host the person is sent back to.

For a client that accepts bearer keys, create a connection on the Pensine page.
Copy the key when it appears and set it as the client's bearer token.

For one key per assistant, use the command line (`pensine key create`): a grant can
be read, write (`SPACE:rw`) or deposit (`SPACE:deposit`, add notes and read nothing),
on a space name or on a prefix such as `team*`. The author of every note is the name
of the key.

## Guarding spaces against personal data

Set `content_guard_spaces` to the spaces (or prefixes such as `work*`) that must not hold
personal data of other people. Each entry may end with `:warn` or `:refuse` to set its own
mode (for example `work*:refuse`); `content_guard_mode` is the mode of the others: `warn` (the note is written and the
answer carries `warnings`) or `refuse`. The guard looks for email addresses, French phone
numbers, social security numbers, IBANs and dates of birth in notes written with `remember`,
`remember_many` and `supersede`. It is a safety net, not a proof. An admin key can pass
`allow_personal: true` to write anyway. Empty by default: no guard.

## Options

| Option | Meaning |
|---|---|
| `tailscale` | Starts an independent Tailscale node and Funnel. On by default. |
| `tailscale_hostname` | The node name in your tailnet. Defaults to `pensine`. |
| `tailscale_authkey` | Optional key for joining the tailnet without manual approval. |
| `allow_plain_http` | Allows a non-loopback HTTP listener when Tailscale is off. Off by default. |
| `public_url` | HTTPS origin of your own proxy when Tailscale is off. |

With Tailscale off, set `allow_plain_http: true`, enable port 8791 in the
add-on's Network tab, and put a TLS proxy in front of it. The option defaults
to false and keeps Pensine on loopback. Tokens travel in clear on port 8791.

## Backups

Home Assistant stops the add-on for a cold backup. The backup includes the
accounts, notes, files, and Tailscale node state under `/data`.
