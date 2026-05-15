# AI Literacy Competency Standards

## Structure

Standards-based, modeled on K-12 standards architecture:

```
Domain (a kind of thing a person can do)
 └── Standard (a specific skill within the domain)
      ├── L1 — mastery of THIS skill at the awareness floor
      ├── L2 — mastery applied
      ├── L3 — mastery independently  ← readiness standard
      └── L4 — mastery proficiently
```

Each row measures the *same* skill at increasing depth. A learner is assessed per-standard, not per-domain. Uneven development is expected and informative.

### The four mastery levels

- **L1 Aware** — has encountered the concept, can talk about it credibly, has at least one hands-on experience with it.
- **L2 Applied** — can use this skill in familiar, structured contexts — classroom exercises, guided practice, familiar tools.
- **L3 Independent** — applies the skill reliably on their own in new situations without prompting or scaffolding. This is the readiness standard.
- **L4 Proficient+** — goes beyond the standard: explains and teaches this skill to others, applies it in sophisticated or creative ways, demonstrates initiative.

Four levels mark the two transitions that matter most: *can do with guidance* → *can do alone* → *can help others do it*.

### What an AI-literate learner looks like

An AI-literate learner has reached **L3 on every standard**. This signals readiness to engage with AI effectively and responsibly in everyday life — as an employee, a citizen, a learner, or a creator.

A learner who has reached **L4 on at least half of all standards, with no standard below L3**, is exceptionally prepared: ready to mentor peers, lead AI initiatives, or take on advanced work where AI fluency is assumed.

These standards apply to every learner. They do not assume a technical background, a particular career path, or any specific device or platform.

### What every standard avoids

- Tool-specific requirements (ChatGPT vs. Claude, one image generator vs. another). The tool list rotates faster than the curriculum should.
- Credentials and course completions. They don't predict L3 behavior.
- Grade-level or age gates. Demonstrated capability is what matters, not a learner's age or stage.
- Technology access assumptions beyond what is broadly available to learners.

---

## Domain 1: AI Foundations

*What AI is, how it works, and what shapes its behavior.*

Standards:
- 1.1 What AI is and how it works
- 1.2 Capabilities and limitations
- 1.3 How AI learns and where its knowledge comes from
- 1.4 Types of AI tools and what they're for

### Standard 1.1 — What AI is and how it works

- **L1:** Distinguishes AI from regular software; knows that AI systems learn patterns from data rather than following hand-written rules.
- **L2:** Explains in plain language how a generative AI model produces output — trained on large amounts of data, finds patterns, generates probabilistic responses — without overclaiming certainty about the process.
- **L3:** Explains how AI works accurately to someone unfamiliar with it, including what makes AI different from search engines, calculators, and rule-based programs, and why AI can be confidently wrong.
- **L4:** Explains more technical concepts — tokens, context windows, temperature, embeddings — accurately and accessibly; corrects common misconceptions when they encounter them in conversation or media.

### Standard 1.2 — Capabilities and limitations

- **L1:** Names things AI does well (drafting, summarizing, brainstorming) and things it struggles with (real-time information, reliable arithmetic, consistent facts).
- **L2:** Predicts for a given task whether AI is likely to perform well or poorly and explains why based on what kind of task it is.
- **L3:** Tests an AI tool on a new task and produces an honest capability assessment — what it handles reliably, where it fails, and what the failure pattern looks like.
- **L4:** Identifies non-obvious limitations that don't appear in marketing materials or mainstream coverage, with evidence from their own testing and a clear explanation of the mechanism.

### Standard 1.3 — How AI learns and where its knowledge comes from

- **L1:** Knows that AI models are trained on data and have a knowledge cutoff; understands that AI doesn't look things up in real time unless explicitly connected to search.
- **L2:** Explains how training data shapes AI behavior — including predictable biases, gaps, and strengths — and gives a concrete example of how a data source might produce a specific blind spot.
- **L3:** For a given AI output, explains why the model likely responded the way it did — training data patterns, instruction tuning, or knowledge cutoff — rather than treating the output as random or mysterious.
- **L4:** Explains the difference between base models, instruction-tuned models, and retrieval-augmented systems, and what each design choice means for what kind of output you can and can't trust.

### Standard 1.4 — Types of AI tools and what they're for

- **L1:** Names the major modalities (text, image, audio, video, code) and can name at least one tool per modality they have used personally.
- **L2:** Matches a given task to the right modality and explains why; distinguishes between generative tools, classification tools, recommendation systems, and AI-assisted search.
- **L3:** Maintains a working mental map of the AI tool landscape across modalities — updated from recent hands-on use — and can describe each tool's strengths and limits in one sentence.
- **L4:** Identifies tools that are underused for a given problem and explains why they are a better fit than the obvious default, with evidence from their own testing.

---

## Domain 2: Effective AI Use

*Getting AI to do useful work — choosing the right tool, communicating clearly, and knowing what to keep.*

Standards:
- 2.1 Tool selection
- 2.2 Prompt design and communication
- 2.3 Task integration
- 2.4 Output evaluation and refinement

### Standard 2.1 — Tool selection

- **L1:** Picks a tool by familiarity ("I've used this before") without considering whether a better option exists for the task.
- **L2:** Selects from a known set of tools using explicit criteria — modality, accuracy, privacy, cost, availability — and explains the choice.
- **L3:** Evaluates an unfamiliar tool for a specific task: tests it, identifies what it handles well and where it fails, and makes a keep-or-replace decision with stated reasoning.
- **L4:** Recommends a non-obvious tool for a given task and defends the choice with evidence others can verify; updates the recommendation when a better option becomes available.

### Standard 2.2 — Prompt design and communication

- **L1:** Writes clear, specific requests rather than vague questions; notices when vague input produces unhelpful output.
- **L2:** Structures requests with relevant context, a clear task, constraints, and the desired output format; uses examples when they help the model understand what "good" looks like.
- **L3:** Iterates systematically when output misses the mark — diagnoses what was unclear or missing and adjusts with stated reasoning rather than random rephrasing.
- **L4:** Designs prompts intended for repeated use across varied inputs — includes examples that cover known failure modes and tests against inputs they didn't write themselves.

### Standard 2.3 — Task integration

- **L1:** Uses AI for isolated, self-contained tasks (rewriting a paragraph, generating a list of ideas) without connecting it to a larger workflow.
- **L2:** Combines AI with other tools and their own judgment to accomplish a multi-step task; identifies which parts to hand to AI and which to own themselves.
- **L3:** Designs a personal workflow for a recurring task that uses AI where it adds value and preserves their own judgment where it matters; can explain the division of labor and why they drew the line where they did.
- **L4:** Helps others design effective AI-assisted workflows; identifies where a proposed workflow over-delegates to AI or misses obvious leverage points.

### Standard 2.4 — Output evaluation and refinement

- **L1:** Either accepts AI output without review or rejects it entirely — has not developed a middle ground of critical editing.
- **L2:** Reviews AI output against the original goal and edits or regenerates when it misses the mark; catches obvious errors in fact, tone, and format.
- **L3:** Evaluates AI output against explicit criteria — accuracy, completeness, tone, format, fit for purpose — and produces a final product that reflects their own judgment, not just the AI's first response.
- **L4:** Develops and applies consistent personal criteria for what "good enough" looks like for different task types, rather than evaluating by feel each time.

---

## Domain 3: Critical Evaluation

*Knowing when to trust AI output — and when not to.*

Standards:
- 3.1 Fact-checking and verification
- 3.2 Recognizing failure modes
- 3.3 Evaluating AI claims and demonstrations
- 3.4 Calibrated trust

### Standard 3.1 — Fact-checking and verification

- **L1:** Knows that AI can be confidently wrong and that checking matters; has caught at least one AI error through verification.
- **L2:** Verifies AI factual claims using independent sources before acting on them; applies higher scrutiny to high-stakes or surprising claims.
- **L3:** Allocates verification effort efficiently — knows which claims are high-risk (specific facts, statistics, quotes, recent events) and which are lower-risk, and checks accordingly rather than blindly trusting or exhaustively checking everything.
- **L4:** Develops a personal verification practice for a specific use case (research, writing, decision-making) that is rigorous enough to catch the most likely errors without being so burdensome it breaks the workflow.

### Standard 3.2 — Recognizing failure modes

- **L1:** Knows that AI can produce confident, plausible-sounding false information ("hallucination") and that this is a known, common problem.
- **L2:** Identifies at least four AI failure modes by name and recognizes examples of each: hallucination, sycophancy, bias amplification, and instruction collapse on long or complex inputs.
- **L3:** For a given task and AI output, predicts which failure modes are most likely and finds specific signals in the output that confirm or rule them out.
- **L4:** Identifies failure modes that are non-obvious or context-specific — patterns of error that appear in a particular tool or domain — and describes them precisely enough that others can check for them too.

### Standard 3.3 — Evaluating AI claims and demonstrations

- **L1:** Knows that companies make marketing claims about AI capabilities that may not match real-world performance.
- **L2:** Tests vendor claims with their own tasks before accepting them; notices when a demonstration or benchmark result might be cherry-picked or narrowly scoped.
- **L3:** Distinguishes benchmark performance from real-world performance with specific examples; knows common ways benchmarks mislead (narrow evaluation, data contamination, gamed metrics).
- **L4:** Evaluates a new AI tool against an existing one using their own test inputs; produces a brief comparison that separates real capability differences from marketing, with evidence.

### Standard 3.4 — Calibrated trust

- **L1:** Either trusts AI completely or distrusts it entirely — has not developed a context-dependent view.
- **L2:** Adjusts trust based on the type of task — higher for creative brainstorming and summarization, lower for factual claims, recent events, and specialized expertise.
- **L3:** Expresses calibrated confidence in AI output — "I've checked this and it holds up," "this is plausible but needs verification," "I wouldn't act on this without independent confirmation" — and adjusts behavior accordingly.
- **L4:** Helps others develop calibrated trust; identifies when someone is over-trusting or under-trusting AI for a given context and explains why with a concrete example.

---

## Domain 4: Privacy & Responsible Use

*Using AI safely, honestly, and without harm to yourself or others.*

Standards:
- 4.1 Personal data and privacy
- 4.2 Academic integrity
- 4.3 Avoiding harm
- 4.4 Intellectual property and consent

### Standard 4.1 — Personal data and privacy

- **L1:** Knows that AI tools collect and use data; is aware that conversations with AI tools may be stored, reviewed, or used for training.
- **L2:** Before using a tool for a sensitive task, checks what data it collects, whether conversations are used for training, and whether inputs are visible to the provider; avoids entering sensitive personal information without understanding how it's handled.
- **L3:** Makes deliberate, informed choices about which tools to use for which tasks based on their privacy posture; understands the practical difference between consumer AI tools, enterprise tools with data agreements, and locally-run models.
- **L4:** Explains the privacy implications of a specific AI tool to someone unfamiliar with them; compares two tools' privacy postures in plain language and helps someone else make an informed choice.

### Standard 4.2 — Academic integrity

- **L1:** Knows that submitting AI-generated work as their own is dishonest; knows their school, employer, or institution has an AI use policy.
- **L2:** Uses AI in ways that support their own learning — brainstorming, getting feedback, asking for explanations — rather than substituting for it; can explain the difference between AI as a tool and AI as a replacement for their own thinking.
- **L3:** Monitors their own AI use to ensure they are building skills rather than bypassing them; can describe specifically what they learned and what they contributed themselves in any task that involved AI assistance.
- **L4:** Discusses AI use honestly with peers and instructors; helps others think through where AI use strengthens their work versus where it shortcuts learning they will need later.

### Standard 4.3 — Avoiding harm

- **L1:** Knows that AI can be used to deceive, harass, or harm others; can name at least two examples (fake images of real people, impersonation, automated misinformation).
- **L2:** Refuses to use AI in ways that would deceive or harm others; recognizes when a request is ethically problematic even if it is technically possible.
- **L3:** Thinks through the potential harm of an AI-assisted action before taking it — considers who could be affected and how, including in ambiguous cases where the harm is not obvious.
- **L4:** Raises concerns when they see AI being used harmfully by others; explains why the use is problematic in terms others find persuasive and clear, not preachy.

### Standard 4.4 — Intellectual property and consent

- **L1:** Knows that AI-generated content may involve other people's work and that using AI to produce content involving real people raises consent issues.
- **L2:** Understands that generative AI tools are trained on existing creative work; checks whether a tool's training data or output has known intellectual property issues before using it for anything shared publicly.
- **L3:** Makes principled, consistent decisions about when to use AI-generated content, when to disclose AI assistance, and when to ask permission — applies these consistently rather than only when being observed.
- **L4:** Explains intellectual property and consent issues around AI to someone unfamiliar with them; takes a reasoned position on a contested case and supports it with clear argument, not just assertion.

---

## Domain 5: Civic & Media Literacy

*Understanding AI's role in the information environment, society, and your own future.*

Standards:
- 5.1 Detecting AI-generated content
- 5.2 AI and the information environment
- 5.3 AI and work
- 5.4 AI governance and rights

### Standard 5.1 — Detecting AI-generated content

- **L1:** Knows that text, images, audio, and video can all be AI-generated; has encountered AI-generated content in the wild and recognized it.
- **L2:** Identifies likely AI-generated content using observable signals — writing patterns, visual artifacts, unnatural audio characteristics — and can explain what signals they noticed.
- **L3:** Applies a layered verification approach — contextual signals plus detection tools where available — and expresses calibrated confidence rather than binary certainty; understands that detection tools are imperfect and improving AI makes detection harder.
- **L4:** Stays current on detection techniques as generative AI improves; adjusts their approach when they discover it is no longer reliable; teaches others what signals to look for and why detection has inherent limits.

### Standard 5.2 — AI and the information environment

- **L1:** Understands that AI can generate misleading content at scale and that AI recommendation algorithms shape what content people see.
- **L2:** Identifies specific mechanisms by which AI affects information quality: synthetic media, automated content farms, AI-generated reviews and comments, personalization that narrows the range of information someone encounters.
- **L3:** Evaluates a specific information source or platform for signs of AI-driven distortion — synthetic content, algorithmic amplification of misleading material, manipulation of engagement — and explains what they found and why it matters.
- **L4:** Tracks emerging AI-driven information threats as they appear; explains a new manipulation technique to someone unfamiliar with it and describes practical steps for recognizing it.

### Standard 5.3 — AI and work

- **L1:** Knows that AI is changing which jobs exist and what workers in those jobs do; has thought about how AI might affect at least one career they are interested in.
- **L2:** Analyzes a specific job or field for AI impact — which tasks are likely to be automated, which require human judgment, and how the role is changing — using publicly available information and reasoning, not just intuition.
- **L3:** Uses this analysis to make informed decisions about their own skill development — identifying which capabilities to invest in because AI is unlikely to replace them, and which to monitor because AI is advancing quickly in that area.
- **L4:** Helps others think through AI's effect on their career choices; moves the conversation beyond surface-level advice ("just learn to use AI") toward specific, reasoned guidance about what to build and what to watch.

### Standard 5.4 — AI governance and rights

- **L1:** Knows that governments are creating rules about AI and that individuals have some rights when AI systems make decisions that affect them.
- **L2:** Identifies the basic purpose of at least two AI governance frameworks and what each is designed to protect against; knows that the right to human review of automated decisions exists in some contexts.
- **L3:** Recognizes when they are likely subject to an AI-driven decision — hiring screening, content moderation, credit or loan decisions — and knows what rights they have to question, appeal, or request human review.
- **L4:** Engages with AI governance as a citizen: understands a current AI policy debate, holds a reasoned position on it, and can explain both sides fairly before defending their own view.

---

## Domain 6: Learning & Adaptability

*Keeping up with a fast-changing field and continuing to grow.*

Standards:
- 6.1 Experimentation habit
- 6.2 Staying current
- 6.3 Self-calibration
- 6.4 Explaining and teaching

### Standard 6.1 — Experimentation habit

- **L1:** Tries new AI tools when they encounter them; has hands-on experience with at least three tools across different modalities.
- **L2:** Approaches a new tool with structured curiosity — uses it on a specific task, forms a quick assessment of what it is good for, and notes the result somewhere they will consult again.
- **L3:** Sustains a regular practice of testing new tools and capabilities; tests the riskiest assumption first rather than the easiest one; closes dead ends quickly and records what they learned.
- **L4:** Designs experiments that produce transferable insight — not just "does this work for me?" but "what does this tell me about how AI works?" — and shares findings in a form others can act on.

### Standard 6.2 — Staying current

- **L1:** Notices major AI developments when they happen; has a general sense of where the field is moving even if they don't follow it closely.
- **L2:** Has a small set of trusted sources they check regularly; tries notable new releases hands-on rather than just reading about them.
- **L3:** Maintains a personal, dated record of what they have tested and what they believe about current AI capabilities — and updates it when new evidence contradicts a prior belief.
- **L4:** Distinguishes signal from noise in AI news; helps others identify which developments represent real capability changes and which are hype; makes calibrated predictions about where the field is heading and tracks whether they land.

### Standard 6.3 — Self-calibration

- **L1:** Can say "I don't know" about AI topics without deflecting; recognizes that their knowledge of AI has gaps.
- **L2:** Maintains a current sense of what they know well, what they know only superficially, and what they don't know — and adjusts their confidence when making claims about AI accordingly.
- **L3:** Their predictions about whether an AI approach will work track reality over time; when wrong, updates specifically and visibly rather than quietly revising or ignoring the miss.
- **L4:** Models intellectual honesty about AI for others; says "I was wrong about X and here is what changed my mind" as an actual behavior — something that appears in their track record, not just a stated value.

### Standard 6.4 — Explaining and teaching

- **L1:** Can explain a basic AI concept (what a chatbot is, what hallucination means) to someone who knows nothing about AI.
- **L2:** Adjusts explanations for the audience — more technical with peers who understand the material, plainer with family members or community members who don't.
- **L3:** Explains an AI concept clearly to a mixed audience in a single conversation, translating between technical and plain language without losing accuracy.
- **L4:** Teaches someone a practical AI skill and the person can apply it independently afterward; checks whether the explanation actually worked rather than assuming it did.

---

## Standards inventory

| Domain | # Standards | Standard codes |
|---|---|---|
| 1. AI Foundations | 4 | 1.1–1.4 |
| 2. Effective AI Use | 4 | 2.1–2.4 |
| 3. Critical Evaluation | 4 | 3.1–3.4 |
| 4. Privacy & Responsible Use | 4 | 4.1–4.4 |
| 5. Civic & Media Literacy | 4 | 5.1–5.4 |
| 6. Learning & Adaptability | 4 | 6.1–6.4 |
| **Total** | **24 standards × 4 levels = 96 indicators** | |

---

## Next steps

**Learning objectives** — one objective per indicator (96 total), in the form *"The learner can [verb] [object] [condition/standard]."* These hang directly off each L1–L4 row and become the unit of curriculum and assessment design.

**Assessment criteria** — observable evidence for each indicator that distinguishes a learner who has met the standard from one who has not.

**Sequencing logic** — which standards are prerequisites for others; how the six domains are best sequenced for different learner groups and settings.

**Resource mapping** — identifying where existing curriculum, tools, and lesson materials can serve these standards and where genuine gaps exist.
