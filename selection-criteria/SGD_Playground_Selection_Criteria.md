# SGD Agentic Workflow Playground
## Use Case Selection Criteria

**Version 1.0 · August 2026 · Owner: Jacky**

---

## 1. What this document is

This is both the guide for people writing a submission and the marking scheme used to assess one. There is no hidden rubric.

- **Assessments are disclosed.** Every submission receives a written assessment against the criteria below, and all assessments are shared with all submitters. If your idea is not selected, you will be able to see exactly why, in the same terms as everyone else.
- **An AI assessment is produced first, and it is advisory.** Each submission is assessed against this scheme by an LLM, which produces bands and written reasoning. That assessment is input to the panel, not a decision.
- **The panel decides.** Nick, Vincent and Hung select the four use cases. They can and will override the AI assessment where they judge it has missed something.

Read this document before you write. It is designed to be usable as a checklist.

---

## 2. What is being selected

Four use cases will run in the playground from late August to November 2026, on a shared virtual machine, with fortnightly group catch-ups and support from the infrastructure lead. The environment, infrastructure and all running costs are sponsored — teams contribute ideas and time, nothing else.

- Submit **on your own or in a team of up to five**.
- One submission per team. If you want to propose two distinct ideas, submit two.
- **Deadline: Friday 21 August 2026, end of day.**
- Upload your write-up to **[TBD — repository link]**.

---

## 3. What to submit

**Free-form markdown. There is no template and no required structure** — how you organise it is your choice, and a clear, well-organised submission is easier to assess than a disorganised one.

What matters is that a reader can answer all of the following without having to guess:

1. What is the idea, in two or three sentences?
2. Who would use the output, and what do they do today instead?
3. What public information would the workflow draw on? Name actual sources.
4. What would the agents actually do — roughly what steps, and what would each one be responsible for?
5. What would a first working version look like, as opposed to the finished vision?
6. How would you know if the output were wrong?
7. Who is on the team, and who is the owner attending the catch-ups?
8. What do you personally want to learn from building it?

**One to two pages is plenty.** Length is not scored and does not help. A short submission that answers all eight questions concretely will assess better than a long one that answers them vaguely.

---

## 4. Stage one — gates

Every gate must pass. A submission that fails any gate is not assessed further, regardless of how good the idea is. These are not judgement calls.

| # | Gate | Fails if |
|---|---|---|
| **G1** | **Public information only** | The workflow needs HSBC data, documents, systems, credentials, customer information or anything confidential or internal — at any point, including for testing. |
| **G2** | **Named owner and a team of five or fewer** | No named owner, or more than five people. |
| **G3** | **Owner commits to the group sessions** | The owner cannot commit to the fortnightly catch-ups, the mid-term sharing in late September and the finale in late November. |
| **G4** | **Genuinely agentic** | A single prompt to a chatbot would substantially do the job. The idea needs multiple steps, tool use and judgement to be worth a playground slot. |
| **G5** | **Achievable in the window** | Cannot reach a first working version between late August and November with a small team and a shared machine. |
| **G6** | **Nothing live depends on it** | The output would be relied on for an operational, regulatory or client-facing purpose without human review. Everything produced here is a draft and a learning artefact. |

**On G1 — this is the one that catches people.** The playground sits outside the HSBC environment and holds no internal data. That is not a technicality to be worked around; it is the condition on which the environment exists. Note that your own **public** website is public information, and so is anything a customer could see without logging in. Your team's Confluence page is not.

---

## 5. Stage two — weighted assessment

Submissions that pass all gates are assessed against six criteria. Each is banded **Strong**, **Adequate** or **Weak**, with written reasoning.

The criteria are not equally weighted:

| Weight tier | Criteria | Effect on the outcome |
|---|---|---|
| **Decisive** | Learning value · Real problem and named user | A Weak band here is very difficult to recover from |
| **Significant** | Public-information viability · Scope and feasibility | Shapes the ranking substantially |
| **Contributing** | Quality-control thinking · Transferability | Separates otherwise comparable submissions |

---

### C1 · Learning value — *Decisive*

How much would building this teach the team, and the wider group, about designing agentic workflows?

- **Strong** — needs several agents with genuinely different jobs, real tool use (search, page retrieval, file handling), and some state carried between steps or runs. The team can say which part they expect to be hard.
- **Adequate** — multi-step and uses at least one tool, but the roles are thin, or it is a straight line with nothing checking anything.
- **Weak** — one well-written prompt would substantially do it. Little tool use. Nothing in the design would teach anyone anything they do not already know.

### C2 · Real problem and named user — *Decisive*

Is there an actual person or team who would use this, and is the benefit shown rather than asserted?

- **Strong** — names who would use the output, describes what they do today, roughly how long it takes them, and what would be different.
- **Adequate** — a plausible problem and a plausible audience, described in general terms.
- **Weak** — "would be useful for the business". No identifiable user. The value is claimed rather than demonstrated.

### C3 · Public-information viability — *Significant*

Does the idea genuinely work on public information, or is it an internal-data idea wearing a disguise?

- **Strong** — names actual public sources, and ideally has checked they are reachable and reasonably structured. The workflow makes sense with no internal context at all.
- **Adequate** — plausible sources, not yet verified. Some parts would be better with internal context, but the core survives without it.
- **Weak** — only really works with internal data. The public version is a shadow of the real idea, or the sources named do not exist in usable form.

### C4 · Scope and feasibility — *Significant*

Can a small team get somewhere real in roughly ten weeks, alongside their day job?

- **Strong** — describes a first working version distinct from the full vision, small enough to reach quickly, with obvious extensions afterwards.
- **Adequate** — achievable but ambitious; scope would need trimming at kickoff.
- **Weak** — needs access, infrastructure or effort beyond what the window allows. Or so small that it is finished in an afternoon and teaches nothing.

### C5 · Quality-control thinking — *Contributing*

Has the team thought about being wrong? This matters more than it sounds: the most common failure in agentic workflows is fluent, confident output that is incorrect.

- **Strong** — says what wrong output would look like for this specific use case, how they would notice, and where a human belongs in the loop.
- **Adequate** — acknowledges the output needs checking, without saying how.
- **Weak** — treats the output as correct by construction.

### C6 · Transferability — *Contributing*

Would what this team learns help everyone else?

- **Strong** — the pattern clearly applies beyond this use case, and the team says what they would share back.
- **Adequate** — some reusable elements.
- **Weak** — highly specific, with nothing that generalises.

---

## 6. What your assessment will look like

Each submission receives an assessment in this shape. This is what gets shared.

```
SUBMISSION: [title] — [owner], team of [n]

GATES: G1 pass · G2 pass · G3 pass · G4 pass · G5 pass · G6 pass

C1 Learning value ................ Strong
    Four agents with distinct jobs, and the retrieval step needs a real
    browser rather than a simple fetch. The team names ranking
    consistency as the part they expect to be hard, which is the right
    thing to be worried about.

C2 Real problem and named user ... Adequate
    The audience is named, but "saves time on manual checking" is not
    quantified anywhere, and there is no description of what the team
    does today.

[... C3 to C6 ...]

RECOMMENDATION: Select / Reserve / Not this round
    One paragraph of reasoning, referring to the bands above.
```

Where a band is Weak, the assessment will quote the part of your submission that led to it, so the judgement is checkable rather than a matter of opinion.

---

## 7. Tie-breaks and portfolio balance

The panel is choosing a **set** of four, not just the top four in isolation. Stated openly so that it is not a surprise:

- **Spread of shape.** Four near-identical monitoring workflows would teach the group less than four different ones. Where two strong submissions are very similar, the panel may take one.
- **Spread of people.** Preference to teams and business areas not already involved in the playground.
- **Owner availability.** An owner with realistic capacity between late August and November beats an enthusiastic one with none.
- **Reserve list.** Strong submissions that are not selected are held as reserves. If a selected team withdraws, or if a second machine is added, reserves are approached first.

---

## 8. A note on using AI to prepare your submission

**This is encouraged.** Feeding this document to a model and asking it to improve your draft is exactly the sort of thing this programme is trying to build fluency in, and nobody will be marked down for it.

One thing to understand about how it will be assessed, though. **Specificity is what scores, and a model cannot supply that for you.** It does not know which public sources you had in mind, who the user is, what they do today, or what "wrong" would look like in your domain. If you hand it a thin idea, it will return a polished thin idea — and polished-but-generic reads as Weak against C2 and C3, because the assessment looks for concrete detail rather than fluent prose.

Use a model to structure, sharpen and pressure-test your thinking. Bring the specifics yourself.

---

## 9. Questions

Ask Jacky. If a question would be useful to everyone, the answer will go out to the whole group rather than just to you.
