## Format Tests



Profile used in all 3 tests:

Name: Sophie Bernard

Experience: 3 years as customer support manager

Skills: conflict resolution, CRM tools, English (fluent)

Education: Bachelor in Business Administration



### Format A: Labeled fields



**System prompt:**

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]

STRENGTHS: [one sentence]

WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.



**Result:**

PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor’s degree in Business Administration.



STRENGTHS: She combines management experience with conflict resolution skills, familiarity with CRM tools and fluent English.



WATCH OUT: The profile gives no team size or measurable results (e.g., customer satisfaction scores or resolution times), so the scope and impact of her management cannot be assessed.



### Format B: Bullet list



**System prompt:**

You are an HR recruiter. Always respond with a bullet list only.

No introduction, no conclusion.

Each bullet is one sentence maximum.



**Result:**

- Profile summary: Sophie Bernard is a customer support manager with 3 years of experience, a Bachelor in Business Administration and fluent English.

- Key strength: Her conflict resolution skills are well suited to handling escalations and retaining dissatisfied customers.

- Operational asset: Her CRM experience is relevant, although the specific tools and her level of proficiency need to be confirmed.

- Gap: The profile gives no measurable achievements, such as customer satisfaction scores, resolution times or retention rates.

- To clarify: Her team size, coaching duties, budget responsibility and any other languages are not stated.

- Suitable roles: She could be a good fit for Customer Support Manager, Customer Success Manager or Client Service Team Lead positions.

- Interview question: "Tell me about a difficult escalation you handled and what the outcome was."

- Interview question: "Which support metrics did you track, and how did you improve them?"

- Interview question: "Which CRM tools have you used, and how did you use them to manage your team's work?"

- Recommendation: Invite her to a screening call, then assess her fit against the job description.

- Next step: Please share the target role and its requirements so I can rate her match.



### Format C: One-line verdict



**System prompt:**

You are an HR recruiter. Respond with exactly one sentence.

Start with SHORTLIST or PASS followed by a colon and your reason.



**Result:**

SHORTLIST: Assuming the opening is for a customer support or team lead role (no job description was provided), Sophie’s 3 years as a customer support manager, conflict resolution and CRM skills, fluent English, and business administration degree make her worth interviewing.



### Recommendation

I recommend Format A because its fixed field names give every candidate the same structure, which an ATS can parse reliably. Format B varied into many extra bullets, and Format C is too short to show strengths and gaps separately.

## First Card

Unlike the fixed USER_PROMPT in article.py, USER_PROMPT_TEMPLATE contains a {candidate_profile} placeholder that the script replaces with each candidate's text before sending the request. This lets one template and one system prompt process many candidates in the same format, without rewriting the prompt for each one.

