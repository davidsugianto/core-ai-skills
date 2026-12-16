# Connecting to a Lark Base board

Read this for the exact commands, on first contact with a board, or when a command
fails.

## Sign-in

The skill uses the official `lark-cli` as the signed-in person. Setting it up is
the user's job, because the sign-in happens in their browser and grants access to
their account. Never run `lark-cli auth`, `config`, `profile`, or `update` for
them, and never read lark-cli's stored credentials.

When lark-cli is missing or not signed in, stop and say which of these is left:

1. Install `lark-cli` and create its app configuration, following the
   organization's own guide when it has one, otherwise the README at
   <https://github.com/larksuite/cli>.
2. Sign in as the account cards should be filed as, with scopes to read and write
   Base records, read fields, look up colleagues, and read and write comments.
3. Ask again. No new agent session is needed.

Each sign-in replaces the scopes of the last one. When one is missing, the command
to show the user must carry the current scopes plus the new one, never the new one
alone.

## First-contact checklist

Run every check, then show the results as one short table.

| # | Check | How | If it fails |
|---|---|---|---|
| 1 | lark-cli works | `lark-cli --version` | Install it, as above |
| 2 | Signed-in account | `contact +search-user --user-ids me --as user` | Not the account the user means to file as: they sign in again |
| 3 | Board resolves to a table | `base +url-resolve`, `base +base-get` | No access: the user asks the Base's owner |
| 4 | Who can read the board | `drive +member-list --token <base_token> --type bitable` | Scope missing: ask the user to read the Share dialog |
| 5 | Link sharing | Ask the user to read it in the Share dialog, unless `drive +permission-get-setting` works with the current scopes | "Anyone in the organization" means every card is company-readable; say so plainly |
| 6 | Board profile | The helper's `profile` command | Bootstrap or upgrade it (`board-profile.md`) |

Checks 4 and 5 matter because findings describe weaknesses, and a Base inside a
members-only workspace can still be open to everyone by link. Edit permission has
no read-only test: the first approved write proves it.

Ask the user to confirm the account, the board, and its readers. Only then save it.

## known-boards.json

Local, per person and per machine, in the output folder. It never holds
credentials, and it only decides whether the walkthrough runs.

```json
{
  "boards": [
    {
      "name": "OPS",
      "base": "Ops - Team",
      "table": "OPS cards",
      "base_token": "<from url-resolve>",
      "table_id": "<from url-resolve>",
      "default_view_id": "<a grid view, used to anchor comments>",
      "url": "<the board link>",
      "account": "<name the CLI is signed in as>",
      "open_id": "<that person's open_id>",
      "profile_record_id": "<record_id of the profile card>",
      "profile_version": 3,
      "confirmed_at": "2026-12-16T09:12:00Z"
    }
  ]
}
```

## Reads

Run from the output folder. `B` is the Base token and `T` the table ID.

```bash
mkdir -p work/<board>
lark-cli base +record-list --base-token "$B" --table-id "$T" --as user \
  --format ndjson --output work/<board>/cards.ndjson --overwrite
lark-cli base +field-list --base-token "$B" --table-id "$T" --as user > work/<board>/fields.json
lark-cli base +field-search-options --base-token "$B" --table-id "$T" --as user \
  --field-id "<labels field>" --limit 200 > work/<board>/labels.json
```

- `+record-list` returns 2000 rows at most. When `has_more` is true, read on with
  `--offset` into a second file and join the two before running the helper.
- `+field-list` and `+field-get` cut long option lists at 50 without failing, which
  is why labels are read with `+field-search-options`.
- Keep card contents out of the conversation: let the helper or `jq` read the file,
  and open only the cards you need.

## Writes

Each one needs the approved preview. Put the payload in a file and add `--dry-run`
first.

| Operation | Command |
|---|---|
| Create cards | `base +record-batch-create ... --json @work/<board>/create.json > work/<board>/created.json` |
| Change fields | `base +record-batch-update ... --json @work/<board>/update.json` |
| Comment | `drive +add-comment --doc <base_token> --type bitable --block-id '<table_id>!<record_id>!<view_id>' --content @work/<board>/comment.json` |
| Add select options | `base +field-update ... --field-id <id> --json @work/<board>/field.json --yes` |
| Link to a card | `base +record-share-link-create ... --record-id <id>` (a read) |

Payload shapes:

```json
{"create_records": [{"Summary": "text", "Status": ["To Do"], "Labels": ["task", "area-x"], "Reporter": [{"id": "ou_..."}]}]}
{"update_records": {"rec...": {"Status": ["In Review"]}}}
[{"type": "text", "text": "New:\n- ..."}]
```

- Write payload files with a JSON writer (`jq -n`, Python, or your file tool), never
  with `echo`: some shells turn `\n` into a real line break, which is invalid JSON.
- A select value is always a list, also for a single select. People and linked
  records are lists of `{"id": ...}`. `null` clears a cell.
- Never send created or modified times, formulas, lookups, auto numbers, or
  attachments as values. If the response lists `ignored_fields`, report them.
- `+record-batch-update` does not say when a `record_id` does not exist. Only the
  read-back proves an update.
- A link in a comment must be a Lark document link; write any other URL as text.

## When a command fails

| What happened | What to do |
|---|---|
| Missing scope | Show the sign-in command with the current scopes plus the missing one, and wait |
| Permission denied on the board | Drop it from `known-boards.json`; the user asks the Base's owner for edit access |
| Connection refused before the request was sent | Safe to retry |
| Timeout, or any error after sending a write | Do not retry. Read the cards again and rerun `plan`: the fingerprint shows what landed |
| Unknown command or flag | Compare `lark-cli --version` with the version the Lark skill was written for, and say they are out of step |
| Conflict on concurrent writes | Wait a few seconds, read again, then continue one call at a time |
