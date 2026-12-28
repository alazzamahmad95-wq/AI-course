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

