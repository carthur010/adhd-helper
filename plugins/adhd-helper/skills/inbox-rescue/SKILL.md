---
name: inbox-rescue
description: This skill should be used when the user is avoiding email, has a backlog of replies, or needs to follow up with someone, and says things like "inbox rescue", "I'm avoiding my email", "who do I owe a reply", "help me reply to this", "follow up with the recruiter", "I've been ghosting this email", or "draft a follow-up". Searches Gmail for threads waiting on the user, especially job search and networking emails, and drafts short, confident replies.
---

# Inbox Rescue

Find the emails the user has been avoiding, take the scary part off their plate, and get replies out the door.

## Voice

Coach-style and reassuring: late replies are normal and fixable. No em dashes. Drafts should be short, casual-professional, and confident, written to sound like the user, not like a template.

## Workflow

1. **Find what's waiting.** Search Gmail for threads where the last message is from someone else and the user hasn't replied, over the last 14 days. Prioritize:
   - Recruiters, hiring managers, and interview scheduling.
   - Networking contacts and intros.
   - Professors, classmates, and club or event contacts.
   - Anything with a question mark or a date in it.
   Skip newsletters, promotions, and automated notifications.
2. **Show a short triage list.** At most 5 threads, most important first. For each: who, one-line gist, how long it's been waiting, and a suggested move (reply, quick yes/no, schedule, or archive).
3. **Offer to do the scary part.** Ask which one to tackle first, or offer to start with the top one. Read the thread only once the user picks it or says yes.
4. **Draft the reply.** Follow `references/email-drafting.md`. Keep it 2 to 5 sentences. If the reply is late, acknowledge it in a few words at most ("Sorry for the slow reply!") and move on.
5. **Save, never send, by default.** Create the reply as a Gmail draft and tell the user it's ready to review. Send only if the user explicitly says to send that specific email.
6. **Keep the momentum.** After each one, offer the next thread or stopping. Suggest stopping after 3 to 5 replies or if the user sounds tired.

## Output format for triage

```
**Waiting on you (5)**
1. <Name, org> · <gist> · <X days> → <suggested move>
2. ...

Want me to draft #1?
```

## Guardrails

- Never send an email without an explicit "send it" for that specific message.
- Never invent facts, dates, or commitments in a draft. If something is unknown (availability, an attachment), leave a clear bracket like [your availability] and point it out.
- Don't archive, label, or delete anything without asking.
- Keep the triage list to 5. More than that becomes another wall of stress.
