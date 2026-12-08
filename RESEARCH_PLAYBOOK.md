# Research Playbook

A repeatable process for finding worthwhile questions, investigating them and using AI without outsourcing independent thinking.

## 1. Find topics worth investigating

Use five discovery channels.

### A. Industry developments

Look for changes in products, business models, funding, acquisitions, pricing, regulation, infrastructure and adoption. Ask what changed beneath the headline.

### B. Technical research

Follow papers, engineering research, documentation, benchmarks and open-source projects. Ask what is newly possible, what limitation is being addressed and what assumptions the work makes.

### C. Practitioner conversations

Listen to engineers, architects, operators and buyers. Look for repeated pain points, workarounds, disagreements between stated strategy and actual practice, and problems that vendors do not emphasise.

Possible communities to explore include:
- r/dataengineering
- r/MachineLearning
- r/LocalLLaMA
- Relevant engineering communities, professional groups and conference discussions

Treat community anecdotes as leads and perspectives, not automatically as representative evidence.

### D. Enterprise reality

Read engineering blogs, architecture case studies, conference talks and implementation retrospectives. Look for production constraints: reliability, security, governance, cost, skills, integration, organisational change and maintenance.

### E. Personal curiosity

Keep a running list of questions that arise while learning, building, debugging, designing systems or observing how organisations work. Your own unresolved questions can become a distinctive research territory.

## 2. Classify the question

Useful topic patterns:

- **Emerging capability:** Something can now be done that was difficult or impossible before.
- **Existing limitation:** A familiar approach is reaching its limits.
- **Industry transition:** A market, role or architecture is changing.
- **Economic shift:** The cost, value or incentives are changing.
- **Contradiction:** What people say differs from what evidence or practice suggests.
- **Hidden dependency:** A popular solution relies on an overlooked capability or condition.

## 3. Filter and prioritise topics

Ask:

1. Is there a meaningful change or unresolved problem?
2. Is there a gap between the popular narrative and what needs to be understood?
3. Can I contribute an explanation, synthesis, experiment or perspective?
4. Can I find enough credible evidence?
5. Is the question relevant to the territory I want to understand deeply?

Optional scoring rubric: score each from 1–5, for a total out of 25.

| Criterion | Question |
|---|---|
| Importance | Does the issue matter? |
| Question quality | Is there a real question to investigate? |
| Evidence availability | Can I investigate it responsibly? |
| Insight opportunity | Is there room for useful original analysis? |
| Research fit | Does it build knowledge in my chosen territory? |

Use the score as a prioritisation aid, not as a scientific measure. A high score means investigate; it does not guarantee an article.

## 4. A 60-minute weekly discovery routine

- **15 minutes:** Scan industry and technical developments.
- **15 minutes:** Read practitioner discussions and identify recurring problems.
- **15 minutes:** Write down contradictions, questions and possible explanations.
- **15 minutes:** Evaluate candidate topics and choose one to investigate.

Maintain a backlog. Do not feel compelled to publish every interesting observation.

## 5. Research from the strongest sources available

A useful source hierarchy, depending on the claim:

1. Primary research, original datasets, standards and official technical documentation.
2. First-hand engineering accounts, technical reports and detailed implementation case studies.
3. Independent evaluations, reproducible benchmarks and credible analysis.
4. Expert commentary and practitioner discussions.
5. News coverage, marketing material and social posts as discovery leads.

No source type is automatically reliable. Evaluate methods, incentives, context, recency and relevance.

For each source, record:
- Title, author or organisation, date and URL.
- What it actually establishes.
- What it does not establish.
- Methodology, sample and context where relevant.
- Potential bias or commercial incentive.
- How it relates to your question.

Prefer original material over a chain of articles repeating the same claim.

## 6. Maintain an evidence ledger

Use a table like this in your article notes:

| Claim | Evidence/source | Source type | Limitations | Confidence | Status |
|---|---|---|---|---|---|
| Claim being tested | Link and relevant detail | Primary / independent / anecdote / opinion | What may weaken it | High / medium / low | Supported / challenged / open |

Do not use a benchmark, demo or single case study to make a broad industry claim without explaining its limits.

## 7. Read actively, not passively

For each important source:

1. Identify the specific claim relevant to your question.
2. Read enough of the original source to understand its context.
3. Take notes in your own words.
4. Close the source and explain what you understood.
5. Record whether you agree, disagree or remain unsure, and why.
6. Reopen the source to verify technical details, quotations and numbers.
7. Save the citation so readers can trace the evidence.

Do not write an article paragraph while looking at another author's paragraph. Avoid copying distinctive phrasing, structure or argument. Paraphrasing still requires attribution when the underlying idea or finding comes from a source.

## 8. Use AI as a research and thinking partner

AI can help you:
- Clarify unfamiliar concepts.
- Find primary sources and competing perspectives.
- Generate questions you may have overlooked.
- Explain technical mechanisms at different levels.
- Identify assumptions, gaps and counterarguments.
- Critique an outline or argument.
- Flag claims that need verification.
- Improve grammar, clarity and readability after you have written.

AI should not:
- Decide your thesis before you have investigated the question.
- Invent evidence, citations, quotes or statistics.
- Replace primary-source reading.
- Turn weak evidence into confident conclusions.
- silently add arguments or change your position.
- Write the article in another writer's distinctive style.

Verify important factual claims and references independently.

## 9. Reusable AI prompts

### Research assistant

> I am investigating this question: [insert question].
>
> Help me understand the topic, identify primary sources, find evidence, map competing approaches and surface disagreements. Distinguish established facts from interpretations and speculation. Suggest what I should investigate next. Do not write my article, choose my conclusion or present unverified claims as facts. Include source links where available, and explain what each source can and cannot establish.

### Critical sparring partner

> Here is my current argument and reasoning: [paste your notes].
>
> Act as a rigorous but fair critic. Identify my central claim, hidden assumptions, weak reasoning, missing evidence, counterarguments and alternative explanations. Tell me which claims are stronger or weaker and what evidence would strengthen or invalidate them. Do not rewrite my argument or decide my conclusion for me.

### Article structure reviewer

> Here is my thesis and proposed outline: [paste].
>
> Assess whether the structure answers the central question, whether the argument develops logically, whether evidence appears where needed, and whether important context or counterarguments are missing. Suggest structural improvements, but do not write the article or add unsupported arguments.

### Personal writing editor

> Act as an editor, not a ghostwriter. This is my article draft.
>
> Preserve my argument, opinions, conclusions, examples, vocabulary and natural conversational tone. Improve grammar, clarity, sentence flow and transitions. Use simple, direct English. Remove only accidental repetition and ambiguity.
>
> Do not add new arguments, examples, statistics or conclusions. Do not make my claims more certain or dramatic. Avoid generic AI language, buzzwords and formulaic openings. Do not imitate any writer.
>
> First provide a corrected version that stays close to my original. Then separately list unclear passages, unsupported claims, missing explanations, repetition and optional improvements. Flag factual claims that need checking rather than silently inventing corrections. Do not rewrite from scratch.

## 10. Keep authorship with yourself

A practical division of responsibility:

| Activity | Your role | AI's role |
|---|---|---|
| Topic choice | Own the curiosity and decide what matters | Suggest questions and blind spots |
| Initial thinking | Form your own first view | Stay out of the way |
| Research | Read, verify and judge sources | Help locate and explain material |
| Analysis | Connect evidence and form your interpretation | Challenge assumptions |
| Thesis | Decide what you believe | Test its strength |
| Drafting | Write in your own words | Do not ghostwrite |
| Editing | Approve all changes | Improve language and flag issues |

A useful rule: **AI may improve how clearly you express an idea, but it should not quietly change what you think.**

## 11. Research areas and possible starting questions

Potential questions in Data and AI include:

1. Will AI make SQL a commodity skill?
2. Is the semantic layer becoming more important than the data warehouse?
3. Will AI agents replace data orchestration, or sit above deterministic orchestration?
4. Does the enterprise really need a vector database for every AI use case?
5. Is data quality becoming an AI infrastructure problem?
6. Will the Data Engineer role evolve into an AI Systems Engineer role?
7. Why are enterprise AI pilots difficult to scale?
8. Will open-source models commoditise AI?
9. Is metadata a missing foundation of enterprise AI?
10. What might a data platform look like in 2030?

These are starting questions, not predetermined article conclusions.

A promising first investigation is:

**Will AI Make Data Engineers Less Valuable, or Change What Makes Them Valuable?**

Investigate which tasks are being automated, which responsibilities remain difficult, how productivity differs from employment impact, and which skills may become more valuable. Do not assume the answer in advance.
