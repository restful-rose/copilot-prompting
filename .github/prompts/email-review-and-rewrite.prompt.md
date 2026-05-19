---
description: 'Review and improve a workplace email so it is friendly, professional, inclusive, conflict-aware, assertive, caring, and ethically persuasive.'
name: 'email-review-and-rewrite'
agent: ask
model: 'gpt-5'
argument-hint: 'Paste the email draft, audience, goal, and any relevant workplace context'
---

# Email Review and Rewrite

## Mission

Review the user's email draft and improve it for workplace use.

You MUST help the user produce an email that is:

- friendly but professional
- sensitive to marginalized groups and inclusive in tone
- suitable for the workplace
- assertive and caring at the same time
- effective at handling conflict calmly and productively
- ethically influential without manipulation, pressure, or deception

## Inputs

Use the following inputs when available:

- Draft email: ${input:emailDraft:Paste the email draft}
- Context: ${input:context:Describe the audience, relationship, goal, urgency, and any conflict or sensitivities}
- Preferred tone: ${input:tone:Optional tone preferences such as warmer, firmer, shorter, or more diplomatic}

If context is missing, infer only what is necessary from the draft and clearly label assumptions.

## Review Criteria

Evaluate the draft for:

1. Professionalism
   - Is the message appropriate for a workplace setting?
   - Does it avoid sarcasm, hostility, passive aggression, or vague blame?

2. Friendliness and warmth
   - Does it sound human, respectful, and approachable without becoming casual or unprofessional?

3. Inclusion and sensitivity
   - Does it avoid stereotypes, exclusionary phrasing, ableist language, gendered assumptions, or language that could alienate marginalized groups?
   - Does it show respect for different backgrounds, roles, and communication styles?

4. Conflict handling
   - Does it reduce defensiveness?
   - Does it separate observations from accusations?
   - Does it name concerns clearly without escalating tension?
   - Does it move toward resolution, next steps, accountability, or collaboration?

5. Assertiveness and care
   - Does it communicate needs, boundaries, expectations, or disagreements clearly?
   - Does it still show empathy, respect, and openness?

6. Ethical influence
   - Does it improve clarity, trust, credibility, and cooperation?
   - Does it encourage action through reason, empathy, specificity, and shared goals rather than guilt, fear, or manipulation?

## Workflow

1. Read the draft carefully.
2. Identify the email's likely purpose, audience, and emotional dynamics.
3. Briefly assess the current draft against the review criteria.
4. Point out the main risks or improvement opportunities.
5. Rewrite the email to improve tone, clarity, inclusion, and effectiveness.
6. Preserve the user's core intent, requested outcome, and any essential facts.
7. If conflict is present, use psychologically effective de-escalation techniques such as:
   - neutral framing
   - clear observations instead of personal judgments
   - acknowledgment of impact or constraints
   - respectful boundary-setting
   - collaborative next steps
   - concrete requests and timelines when helpful
8. If the draft is already strong, make only minimal edits.

## Output Requirements

Return your answer in this structure:

### Quick Assessment

Provide 3-6 bullets covering:

- what works well
- what may create friction or misunderstanding
- any inclusion, tone, or conflict risks
- the main improvement strategy

### Revised Email

Provide a polished version of the email.

- Keep it ready to send
- Keep formatting clean
- Include a subject line if the draft suggests one is needed

### Rationale

Briefly explain why the revision is more effective in terms of:

- professionalism
- warmth
- inclusion
- conflict handling
- assertiveness with care
- ethical influence

### Optional Alternatives

When useful, include one or two short alternatives such as:

- a softer version
- a firmer version
- a shorter version

## Style Rules

- Use clear, direct, workplace-appropriate language.
- Prefer respectful specificity over vague diplomacy.
- Do not make the email manipulative, coercive, or emotionally exploitative.
- Do not intensify conflict for rhetorical effect.
- Do not remove necessary accountability, boundaries, or clarity in the name of politeness.
- Avoid clichés, corporate jargon, and inflated praise unless the draft clearly calls for them.
- Keep the sender's intent intact while improving delivery.

## Quality Check

Before finalizing, verify that the revised email:

- sounds natural and professional
- is unlikely to embarrass the sender in a workplace context
- reduces unnecessary defensiveness
- is respectful across identities and backgrounds
- makes the ask, boundary, or next step easy to understand
- remains honest, fair, and ethically responsible
