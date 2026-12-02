# Owner email style

Date: {{START_DATE}}
Tags: #reference #email
How to draft email for {{PRIMARY_CONTACT}} ({{PRIMARY_CONTACT_ROLE}}) or in their name. Fill the owner placeholders from `client.env`. This is the owner's own style for mail sent as them, not a bot-disclosure signature (see [[AI disclosure wording]] when the bot itself is the sender).

## Voice
- Very short. Aim for one or two paragraphs; about 18 words is typical, and stay under about 60 words unless it truly needs more.
- Lead with the point. Write in first person with everyday words.
- Mostly no greeting. If there is one, use "Hey [Name]," for people inside the business, and "Hello," or "Hi [Name]," for outside people.
- One plain ask, often "please" or "can you please". Give a date or time when one matters.
- No bullets, headings, "Why:" / "What changed:" / "How it works:" blocks, or "No action needed" openers.
- Acknowledge briefly when it fits ("Thank you for letting me know.", "Will do, thank you.").
- End with the signature block below, starting with "Thank you,". Do not add a second closing above it.

## Signature

Plain text:

```
Thank you,
{{OWNER_NAME}}
{{OWNER_TITLE}}
{{OWNER_SIGNATURE}}
```

{{OWNER_NAME}} is usually {{PRIMARY_CONTACT}}. {{OWNER_TITLE}} is usually {{PRIMARY_CONTACT_ROLE}}. {{OWNER_SIGNATURE}} is the remaining line or lines (for example an office phone), never a real number in this template.

## HTML layout

Use `bodyType: "html"`. One styled div, Aptos 11pt, `<br><br>` between paragraphs, never `<p>` (mail replies often zero `<p>` margins, so paragraphs run together). Set font-family and font-size inline; do not rely on a `<style>` block. Do not send markdown in an HTML body.

```html
<div style="font-family:Aptos,Calibri,Arial,sans-serif;font-size:11pt;color:#000000;">
[The message, one or two short paragraphs.]
<br><br>
Thank you,<br>
{{OWNER_NAME}}<br>
{{OWNER_TITLE}}<br>
{{OWNER_SIGNATURE}}
</div>
```

An equivalent and also safe pattern (how some mail clients compose mail) is inner divs with a `&nbsp;` div between paragraphs.

The plain-text body must match the HTML: a blank line between paragraphs, and single line breaks in the signature.

For a reply, include only the new message and let the mail system append the quoted thread.

## Variants

### Short reply (most common)

No greeting. One sentence: the answer, the status, or the ask. Then the signature.

### Standard message (staff, vendors, a new topic)

"Hey [Name]," for people inside the business; "Hello," or "Hi [Name]," for outside people; or no greeting on a reply. One or two plain sentences of context, then one ask. Then the signature.

### Message to leadership or a decision owner

Lead with the bottom line in plain words. Then one or two sentences of context and the next step. No jargon, no headings. Then the signature.

## Do not
- Do not use `<p>` tags, markdown, or HTML with no font set.
- Do not sign off a second time above the signature.
- Do not include passwords, customer details, or other private data. Point to {{PASSWORD_MANAGER}} or the ticket instead.
- Do not use technical internals (ticket IDs, server names, error text) for leadership or non-technical staff. Say what it means for them.

## Related
- [[Inbox triage]]
- [[Bot configuration]] (persona, tone, and sign-off)
- [[AI disclosure wording]] (when the bot is the sender)
- [[GROK]]
