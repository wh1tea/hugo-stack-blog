---
title: "AI for Programmers: Efficiency, Prompting and Saving Tokens"
slug: ai-usage-guide-for-programmers
date: 2026-07-14
description: AI tooling saves time and money when used well and wastes both when used badly. Split into three layers — choosing tools, writing prompts, managing tokens — each with practices to copy and real cost numbers.
tags:
  - productivity
  - best-practices
  - prompt-engineering
  - token
  - cost-optimization
categories:
  - ai
---

The same piece of code, written in a chat window versus written inside an agent, can differ by an order of magnitude in both quality and token spend. The difference is not the model — it is how the tool is set up and how the prompt is written.

## Work out what you actually need

Programmers use AI in three shapes, no more:

| Scenario                     | Goal                                       | Tool shape that fits                    |
| ---------------------------- | ------------------------------------------ | --------------------------------------- |
| **Coding assistant**         | Autocomplete, tests, refactoring           | IDE extension (Copilot / Cursor / Continue) |
| **Conversational development** | Feature work, debugging, architecture design | Agent (Claude Code / Hermes / Codex) |
| **Knowledge Q&A**            | Docs, learning a new stack, Debug ideas    | Chat (ChatGPT / Claude / DeepSeek)      |

The commonest mistake is writing code in a chat window and looking up documentation with an agent. Mismatch the tool and both efficiency and cost get several times worse.

### IDE extensions (Copilot / Cursor / Continue)

- Good for: line-by-line completion, unit tests, boilerplate
- Bad for: cross-file refactoring and anything that needs whole-project understanding
- Cost: Copilot $10/month, Cursor Pro $20/month
- Cadence: all day, with a very low cost per interaction

### Agents (Claude Code / Hermes / Codex)

- Good for: shipping a whole feature, multi-file edits, architectural refactoring, hunting hard bugs
- Bad for: quick questions and single-line completion — a sledgehammer for a nut
- Cost: metered per token, so one complex task can run $0.5-$5
- Cadence: 3-10 deep sessions a day

### Chat apps (ChatGPT / Claude / DeepSeek Chat)

- Good for: learning new technology, understanding concepts, a second opinion on review plans
- Bad for: production code that needs precise control — hallucinations creep in
- Cost: the free tier is enough; Pro is $20/month
- Cadence: any time, the first stop for lookups

## Prompt engineering: how to get usable answers

### The general rule: context beats instructions

Bad prompt:

> "Write me a user login feature"

Good prompt:

> "I am writing a web app in Python with FastAPI and SQLAlchemy.
> I need a user login feature with JWT token auth, passwords hashed by bcrypt.
> The users table already has email and password_hash columns.
> Write the login API endpoint, covering:
>
> 1. Request validation (email format, password length)
> 2. Password verification logic
> 3. JWT token generation and return
> 4. Error handling (user not found, wrong password)
>    Note: signup is not needed, it is already implemented."

The principle: state what you have, what you want, and what you do not want.

### Give the AI a role

> "You are a Python backend engineer with 15 years of experience, strong at writing high-concurrency, maintainable code.
> Review the following code and focus on: thread safety, memory leaks, edge cases..."

Role assignment is not mysticism. It draws the generation toward a particular slice of the model's knowledge (Claude is visibly better in "senior engineer" mode).[^1]

### Stepwise prompts (chain of thought)

Rather than asking for one complex thing in one go, split it into steps:

Step 1: "Analyse this system's database schema first and tell me the potential performance problems"
Step 2: "Given that analysis, recommend index optimisations"
Step 3: "Turn the optimisation plan into a migration script"

Each step's output becomes the context for the next. Quality is far higher than dropping one huge task in one shot, and if a step goes wrong you adjust that step instead of starting over.

### Few-shot examples to pin the output format

"Turn the following Git log into a CHANGELOG in this format:

Example:

- feat(api): add user registration endpoint (#123)
- fix(auth): fix the Token expiry check (#122)
- refactor(db): refactor query methods for performance (#121)

Input:
[git log content]"

## The art of saving tokens

Tokens are money. For developers on an API bill, getting token usage under control is the same thing as cutting spend.

### Control the context window

Models bill on **input tokens plus output tokens**, and input is the bulk of it.

The savings all come from a few places:

| Strategy                      | What you do                                                     | Effect            |
| ----------------------------- | --------------------------------------------------------------- | ----------------- |
| Trim the context precisely    | Paste the relevant function, not the whole file                 | 50-80% less input |
| Reset the conversation regularly | An overlong history is tokens on fire                        | 30-60% less input |
| Summarise instead of quoting  | "The last function returned a 200-field JSON where id is xxx"   | 90%+ less input   |
| Cap max_tokens                | Set output to 1000 tokens rather than 4096                      | Less wasted output |

### A real comparison

The wasteful version (about $50-100 extra a month):

> "Here is my complete project code (5000 lines pasted). Find the bug"

The thrifty version:

> "My project layout is:
>
> - src/api/routes.py (routing)
> - src/services/user_service.py (business logic)
> - src/models/user.py (database model)
>
> Symptom: the login endpoint returns 500. Error log: 'TypeError: Object of type User is not JSON serializable'
> Relevant code (only user.py and the login route in routes.py):
> [code snippet]

Same fix, an order of magnitude fewer tokens.

### Pick the right model

Model prices are wildly apart, and picking correctly saves more than any technique:

| Model            | Input price / 1M tokens | Use it for           |
| ---------------- | ----------------------- | -------------------- |
| Claude Opus 4    | $15                     | The hardest architectural decisions |
| Claude Sonnet 4  | $3                      | The everyday coding workhorse |
| GPT-4o Mini      | $0.15                   | Quick questions, format conversion |
| DeepSeek V3      | $0.14                   | Chinese-language work, a Sonnet substitute |
| Gemini 2.5 Flash | $0.15                   | Batch processing, lightweight tasks |

So the strategy is plain: mid-tier models (Sonnet / DeepSeek) day to day, switch up to the top tier (Opus) for the hard cases, and the small ones (Mini / Flash) for simple jobs.[^2]

### Lean on the agent's context management

If you work with Hermes Agent, Claude Code or their like:[^3]

- **Use `/compress`** to compact the context by hand (Hermes fires it automatically at 50% token usage, and you can fire it yourself)
- **Turn on checkpoints** — but note they spend extra tokens recording file state
- **One session per task** — do one thing, finish it, end the session
- **Never let a long conversation run unreset** — past 20 turns the model no longer recalls the details of the first 15, yet the tokens still burn

### Estimate what you actually spend

One formula covers the monthly bill:

> Monthly cost ≈ tasks per day × average input tokens per task × 2 (output factor) × price/M × working days

For example, 10 tasks a day at 8K input tokens each, on Sonnet 4 ($3/M):

> Monthly cost = 10 × 8000 × 2 × 3/1000000 × 22 = $10.56

On Opus 4 ($15/M):

> Monthly cost = 10 × 8000 × 2 × 15/1000000 × 22 = $52.80

A 5x gap. That is why "mid-tier day to day, top tier for the hard cases" saves hundreds of dollars a year.

## Practical technique for programmers

### Golden rules for generated code

Rule one: never trust AI-generated code blindly.

AI code looks correct and still falls over on edge cases, concurrency safety and error handling. The right posture:

> 1. AI generates → 2. a human reviews → 3. unit tests cover it → 4. integration tests confirm it

Rule two: AI writes the tests, you write the logic.

Having AI write unit tests is the highest-ROI use there is right now. Test cases need broad coverage but no creativity, which is exactly what a model is good at.

> "Given the function below, write pytest cases covering:
>
> - normal input
> - an empty list
> - None input
> - very large numbers
> - type errors"

Rule three: make the AI explain, not guess.

> "Does this code have a bug?" (the model can only guess)
> "Does this code break on this input: [specific input]. Why?" (now it can reason)

### Debugging properly

Debug is the most underrated thing AI does. The right shape for a debugging prompt:

> ## Problem
>
> The /api/users/login endpoint returns 500; every other endpoint is fine.
>
> ## Error log
>
> Traceback (most recent call last):
> File "app.py", line 42, in login
> user = User.query.filter_by(email=email).first()
> TypeError: 'NoneType' object is not subscriptable
>
> ## Relevant code
>
> @app.route('/api/users/login', methods=['POST'])
> def login():
> data = request.get_json()
> email = data['email'] # line 42
> password = data['password']
> ...
>
> ## What I have tried
>
> 1. Confirmed the POST request carries Content-Type: application/json
> 2. Printed the data variable and found it is None
>
> ## Question
>
> Why is data None, and how do I fix it?

The more precise the context, the more accurate the diagnosis. What matters most is telling the model **what you have already tried** — that stops it handing back options you have ruled out.

### Using AI for code review

> "Act as a code reviewer and review this change, ordered by priority:
>
> 1. **Security** (SQL injection, XSS, leaked secrets)
> 2. **Performance** (N+1 queries, needless loops, large object copies)
> 3. **Maintainability** (naming, comments, function length, duplication)
> 4. **Correctness** (edge cases, type errors, race conditions)
>
> Diff:
> [paste the diff]

The best moment for AI review is **before the PR goes up**, not after. Let the model take a pass, fix the obvious problems, then hand it to a human — that way human attention lands on the architecture and design decisions that deserve it.

### Architecture: let AI be your whiteboard rival

> "I need to design a real-time collaborative editor (Google Docs style),
> Go on the backend, React on the front end.
> Analyse the architecture along these lines:
>
> 1. How should conflict merging work (CRDT vs OT)?
> 2. What is the best approach to managing WebSocket connections?
> 3. What persistence strategy guarantees no data loss?
> 4. Where does scalability break first?
>
> No code needed — only architecture-level analysis and a comparison of options."

Here the model plays an experienced architect brainstorming with you. The key is to demand **the reasoning behind each choice** rather than "which one is best" — there is no silver bullet, only trade-offs.

### Learning a new stack the right way

> "I want to learn Rust's ownership system. I have five years of Go experience.
> Explain it through Go concepts:
>
> 1. What is ownership? → Which Go concept is it analogous to?
> 2. What is borrowing? → How does it differ from Go pointers?
> 3. What are lifetimes? → Are they related to Go's escape analysis?
> 4. Which three pitfalls bite hardest in real code?
>    "

**Anchor new knowledge on what you already know.** The pattern transfers to any stack migration.

## Making the toolchain work together

### A production-grade workflow

> Copilot (IDE completion, all day)
> ↓
> Agent (builds feature modules, called on demand)
> ↓
> AI code review (a pass before the PR)
> ↓
> CI/CD automated tests

Each layer solves a different grain of problem, and none replaces another.

### No silver bullet: different tools suit different languages

The old software-engineering line holds here too — [no silver bullet](https://en.wikipedia.org/wiki/No_Silver_Bullet); no single tool is best for every language:

| Language / scenario | Tool                    | Why                         |
| ------------------- | ----------------------- | --------------------------- |
| Python/TypeScript   | Claude Code / Hermes    | Strong on dynamic languages |
| Rust/C++            | Claude Sonnet 4         | Handles complex type systems well |
| Java/C#             | Copilot + ChatGPT       | Mature ecosystem; IDE completion is enough |
| Go                  | DeepSeek / Claude, either works | Simple language, little model variance |
| Front end (React/Vue) | Cursor + Claude       | Needs live preview; Cursor integrates well |
| DevOps (Docker/K8s) | Hermes / Claude Code    | Needs to run commands and touch files |

### Considerations specific to China

- **Network:** OpenRouter is reachable from China but slow; DeepSeek or Alibaba's Qwen on a direct connection is the better bet
- **Payment:** OpenRouter accepts Alipay; Anthropic needs an overseas credit card
- **Alternatives:** DeepSeek is already world-class on Chinese and code tasks, and is reachable directly from inside China
- **Data privacy:** keep important code off overseas services and consider a local model (Qwen 2.5 32B)

## Common misconceptions

| Misconception                          | Reality                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------ |
| "AI-generated code can be used as is"  | It cannot. Review it, test it, review it again.                           |
| "The longer the prompt the better"     | No. The density of useful information in the context is what counts.      |
| "One session to the end"               | Don't. Neither the token cost of a long session nor the model's quality decay is worth it. |
| "The most expensive model is the best" | No. Opus writing plain CRUD is no different from Sonnet, at 5x the price. |
| "AI can replace the architect"         | It cannot. AI proposes options; the decision is always yours.             |
| "Asking in Chinese works worse"        | Not necessarily. Chinese models (DeepSeek/Qwen) do better in Chinese; Claude is slightly better in English. |
| "Pasting the whole project works best" | Wrong. Information density drops too low and the model loses the point.   |

## Non-negotiables

1. AI is an accelerator, not autopilot — you still have to understand what the code does
2. Never expose production secrets to AI — API keys, database passwords, customer data
3. AI helps you think, it does not think for you — if it makes a decision you cannot explain, stop
4. Fundamentals still need your own practice — regular expressions, SQL, Git, data structures. AI can write them, but you have to be able to review them
5. Audit your own usage now and then — are you using it, or is it steering you

## Conclusion

The first layer is the one most often got wrong. Choose the wrong tool and no amount of prompt craft recovers it — refactor across files in a chat window, or ask an agent a syntax question, and every later optimisation is paying interest on a bad choice.

The keyword for the second layer is density, not length. Paste in a whole file and the useful share of the context falls to a few percent, taking the model's ability to find the point with it; give it the one relevant function plus an accurate error log instead, and you spend an order of magnitude fewer tokens for a better answer.

The third layer is plain arithmetic. Sonnet-tier for everyday work and Opus only for the hard questions saves enough in a year for a decent monitor; going the other way — cheaping out on a small model for a complex architectural decision — costs far more in rework than the price difference.

As for how the prompts themselves are written, Anthropic's guide is a more reliable starting point than any "universal template"[^4]; and if you want to know what each sentence costs, OpenAI's tokenizer splits text into the units you are actually billed for[^5].

[^1]: [Claude Code user guide](https://docs.anthropic.com/en/docs/claude-code/overview)

[^2]: [DeepSeek official documentation](https://platform.deepseek.com/docs)

[^3]: [Hermes Agent workflow notes](./hermes-agent-guide.md) (another post on this site)

[^4]: [Anthropic's prompt engineering guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)

[^5]: [OpenAI tokenizer tool](https://platform.openai.com/tokenizer)
