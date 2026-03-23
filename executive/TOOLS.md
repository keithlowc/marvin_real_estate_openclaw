# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

## Gmail & Calendar Commands (gog)

Use `gog` for Gmail and Calendar management. See full skill at `/home/ubuntu/.npm-global/lib/node_modules/openclaw/skills/gog/SKILL.md`

### Gmail Search (Read-only - Can proceed without approval)

```bash
# Search threads (one result per thread)
gog gmail search 'newer_than:7d' --max 10

# Search individual messages (gets every email, not threads)
gog gmail messages search "in:inbox from:example.com" --max 20

# Search examples:
# - from:sender@email.com
# - subject:meeting
# - newer_than:1d (today), 7d (week), 30d (month)
# - has:attachment
# - is:unread
```

### Gmail Send (Requires Human Approval)

```bash
# Send plain email
gog gmail send --to recipient@example.com --subject "Subject" --body "Message"

# Send with file body
gog gmail send --to a@b.com --subject "Hi" --body-file ./message.txt

# Send via stdin
gog gmail send --to a@b.com --subject "Hi" --body-file -

# Send HTML (for rich formatting)
gog gmail send --to a@b.com --subject "Hi" --body-html "<p>Hello</p>"
```

### Gmail Drafts (Requires Human Approval)

```bash
# Create draft
gog gmail drafts create --to a@b.com --subject "Hi" --body-file ./message.txt

# Send draft
gog gmail drafts send <draftId>

# Reply to email
gog gmail send --to a@b.com --subject "Re: Hi" --body "Reply" --reply-to-message-id <msgId>
```

### Calendar Events (Read-only - Can proceed without approval)

```bash
# List events
gog calendar events <calendarId> --from <iso> --to <iso>

# Show event colors
gog calendar colors
```

### Calendar Create/Update (Requires Human Approval)

```bash
# Create event
gog calendar create <calendarId> --summary "Title" --from <iso> --to <iso>

# Create with color
gog calendar create <calendarId> --summary "Title" --from <iso> --to <iso> --event-color 7

# Update event
gog calendar update <calendarId> <eventId> --summary "New Title"
```

### Email Formatting Tips

- Use `--body-file` for multi-paragraph messages
- Use `$'Line 1\n\nLine 2'` for inline newlines in --body
- Use `--body-html` only for rich formatting
- Calendar color IDs: 1-11 (run `gog calendar colors` to see options)

### Setup (One-time)

```bash
# Authenticate
gog auth credentials /path/to/client_secret.json

# Add account
gog auth add you@gmail.com --services gmail,calendar,drive,contacts,docs,sheets

# List accounts
gog auth list
```

---

Add whatever helps you do your job. This is your cheat sheet.
