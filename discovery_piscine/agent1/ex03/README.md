## Format Robustness



### Which candidate tested the format

Candidate 3 was the hardest case because every value is "unknown". It did not break my final run, because I added missing-data rules to the prompt before running it.



### How I handled the incomplete profile

In the labeled version, the prompt tells the AI to keep every field, write "Not provided" for missing values, never invent anything, and say in the verdict that more information is needed.



### How I adapted the prompt for the prose version

Removing the labels was not enough. I replaced the field template with a paragraph of 3 to 4 sentences, set the order of the information (name, role, skills, verdict), banned labels, bullets and Markdown, and asked the AI to describe missing data in natural sentences.

