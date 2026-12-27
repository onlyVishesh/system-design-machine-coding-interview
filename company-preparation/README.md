# Company preparation

These are original rehearsals. Interview formats vary by team and level. Confirm the actual rounds with your recruiter.

## Amazon rehearsal

Read the [official software development interview topics](https://www.amazon.jobs/content/en/how-we-hire/interview-prep/software-development-topics). Use the [notification system](../high-level-design/notification-system/) as a design prompt.

- Start by defining who is affected when email delivery stalls.
- Calculate the backlog after 20 minutes at 200 emails per second. The answer is 240,000 messages.
- If recovery throughput is 500 per second and traffic continues, only 300 per second drains the backlog. Recovery takes 800 seconds.
- Describe a real time you chose between an immediate mitigation and a durable fix. State your own contribution and the outcome.

## Microsoft rehearsal

Read the [official technical interviewing guidance](https://careers.microsoft.com/v2/global/en/technical-interviewing). Implement the [key-value store](../machine-coding/key-value-store/) with a partner.

1. Clarify inclusive and exclusive expiry before writing code.
2. Implement a map with lazy deletion. Demonstrate the overwrite case.
3. Add a cleanup heap and explain why a stale heap record is harmless.
4. Have your partner ask what survives a restart. Identify which clock and timestamps a persisted version would need.

## Debrief

Record the first ambiguous requirement, first failing test and one alternative design you rejected. Repeat the weakest section without notes.

[Problem index](../README.md)

[Preview Publish and Subscribe](../modules/pub-sub-broker/) · [Practice In-memory KV Store](https://www.buildround.in/projects?path=practice&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path)
