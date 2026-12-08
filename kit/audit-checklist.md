# The One Afternoon AI Audit

You need: the owner or operations lead, one staff member, the agent login, and two hours.

## 1. Permission scope
- List every account the agent can read: inbox, calendar, client records, payments, files.
- List every action it can take without approval: send, book, refund, delete, share.
- Remove any permission nobody can explain in one sentence.

## 2. Data leakage
- Ask the agent questions a stranger might ask. Does it reveal client names, prices, or internal notes?
- Check what it quotes back from documents it should not surface.
- Confirm client data is not used to train outside models, in writing from the vendor.

## 3. Approval checkpoints
- Mark every client facing action: auto send, draft for approval, or human only.
- Money, legal, medical, and complaint responses are human only or approval required. No exceptions.
- Test the escalation path: give it an angry client message and watch where it goes.

## 4. Silent change
- Save five test questions and the approved answers today.
- Rerun them monthly and after every vendor update notice.
- Log any answer that changed. Changed behavior without notice is a finding, not a surprise to absorb.

## 5. Exit terms
- Export your data, prompts, and conversation history today, while you do not need to.
- Read what the vendor keeps after cancellation, and for how long.
- Write down the manual fallback if the agent goes dark tomorrow.
