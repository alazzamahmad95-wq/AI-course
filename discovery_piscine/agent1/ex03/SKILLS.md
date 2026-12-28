## Chosen Approach

I put the role and format rules in a system prompt, and send only the candidate data in the user message. In my tests, this turned three different structures into the same short plain-text summary. This matters because many profiles must be comparable and easy for an ATS to read.



## Chosen Format

System prompt I will use going forward:



You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]

STRENGTHS: [one sentence]

WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.



I chose this format because consistent field names are the easiest for an ATS to extract.

## First Card Prompts



### System prompt

You are an HR recruiter at a tech company that uses ATS software.

Always respond using exactly this format, in plain text, in English:

NAME: [candidate name]

ROLE: [current or most recent role]

SKILLS:

- [skill summary point]

- [skill summary point]

- [skill summary point]

VERDICT: [one sentence recruiter verdict]

Use 3 skill points maximum.

Use only information from the profile and never invent anything.

If information is missing, write "Not provided".

Never use Markdown bold or headings, and never add anything outside this format.



### User prompt template

Here is the candidate profile to summarize:



{candidate_profile}



Write a structured summary following the format defined in your instructions.



### Without the system prompt

Without the system prompt, the AI would choose its own structure, length and field names, so the output could change from one run to another. It could also add extra advice or Markdown that would not display correctly in the card and would be harder for an ATS to parse.

## Robustness Rules

1. Give the exact format. Do not just ask for a "summary", show the AI the structure and the maximum length, or it will choose its own.

2. Say what to do when data is missing. Tell the AI to state that it is missing and never invent it, because some profiles arrive almost empty.

3. Say what is forbidden too. If you do not want labels, bullets, Markdown or extra comments, write that clearly, and test the prompt on a complete and an incomplete profile.

