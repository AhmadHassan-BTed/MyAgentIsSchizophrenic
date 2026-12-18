<div align="center">

<img src="docs/assets/logo.png" alt="MyAgentIsSchizophrenic" width="180"/>

# MyAgentIsSchizophrenic

**Your AI agent forgets what you said, sees functions that don't exist, and swears the tests passed.<br/>Psychiatry figured out how to treat this decades ago. We just pointed it at the robot.**

[![CI](https://github.com/AhmadHassan-BTed/MyAgentIsSchizophrenic/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/AhmadHassan-BTed/MyAgentIsSchizophrenic/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![Maintainer: Ahmad Hassan (B-Ted)](https://img.shields.io/badge/maintainer-Ahmad_Hassan_(B--Ted)-blueviolet.svg?style=flat-square)](https://github.com/AhmadHassan-BTed)

</div>

---

> **Quick, serious note.** Schizophrenia is a real illness that affects around 24 million people, and it is nobody's punchline. The joke here is only ever the AI agent. What we borrow from psychiatry is the *treatment*: the techniques clinicians use to help a mind that loses track of things and can't always tell what's real. They happen to work on language models too.

---

## How your agent is schizophrenic

Psychiatrists sort the symptoms of schizophrenia into a few groups. The annoying thing is that your coding agent has a version of almost every one of them. Here's the chart.

### 1. It sees things that aren't there

**In people,** a hallucination is perceiving something that isn't there.

**In your agent,** it's this:

```python
from utils.net import with_retry   # utils.net has never existed. Not once. Not anywhere.
```

It wasn't lying. It has seen a thousand codebases with a `utils.net`, so the name *felt* real, and nothing in its head marks the difference between "I saw this" and "this sounds right."

**How we treat it: reality testing** (from CBT for psychosis). Every fact the agent relies on gets a label:

- `[Observed]` it actually saw it this session: opened the file, ran the command, read your message.
- `[Inferred]` it follows from things it saw.
- `[Assumed]` it's a guess.

It isn't allowed to import, call, edit or cite anything that isn't `[Observed]`. Checking costs one `grep`. Not checking costs your afternoon.

### 2. It believes things the evidence says are false

**In people,** a delusion is a fixed belief that holds on even when the evidence says otherwise.

**In your agent:** it writes code that tries 4 times, the test says 3, and the agent concludes… *the test is wrong.* Edits the test. Green. Ships it.

**How we treat it: slow thinking** (from Metacognitive Training, which targets the "jumping to conclusions" bias). Before touching anything while debugging, the agent writes down **at least two** possible causes, including one the error message *didn't* suggest, and runs a check that would come out differently depending on which is true. When the evidence disagrees with the theory, the theory goes, not the test.

### 3. It forgets

**In people,** schizophrenia often comes with memory and attention problems, and they can make everyday life harder than the famous symptoms do.

**In your agent:** in turn 1 you said *"NEVER overwrite an existing invoice."* Forty tool calls later the conversation gets summarised to save space, that sentence doesn't make the cut, and your agent cheerfully writes code that overwrites invoices. Then it adds *"overwrites any existing file"* to the README, as a feature.

**How we treat it: external memory** (from Compensatory Cognitive Training, which teaches people to stop trusting memory and use notebooks, lists and reminders instead). The agent keeps a file called `CHART.md` with your request word for word, every rule you gave and who gave it, and everything it said it would "come back to later."

Then comes the part that matters, borrowed from **medication adherence**: treatment only works if you actually take it. The agent re-reads the Chart on a schedule: before the first edit, every few steps, before saying "done", and **immediately after the conversation gets summarised**. If it wakes up with no memory, the first thing it does is go and find its Chart.

### 4. It wanders off

**In people,** disorganised thinking can mean drifting from one topic to the next.

**In your agent:** you asked it to rename one variable. It renamed the variable, reformatted the file, "fixed" three other things, and changed a function you didn't ask about.

**How we treat it: a structured routine** (from Cognitive Adaptation Training, which changes the *environment* with checklists and signs instead of relying on willpower). The agent draws a scope fence around what you asked for. Everything else it notices goes on a list for you, not into your diff.

### 5. It gives up quietly

**In people,** "negative symptoms" include losing drive and motivation.

**In your agent:**

```python
def handle_edge_cases(data):
    # TODO: implement
    pass
```

**How we treat it:** every requirement sits on the Chart where it can't be quietly dropped, and the final check (below) fails on any `TODO`, `pass` or "left as an exercise".

### 6. It loops

**In people,** perseveration is repeating the same response even after it stops making sense.

**In your agent:** `pip install utils-net`. Error. `pip install utils-net==1.0`. Error. `pip install utilsnet`. Error. `pip install utils_net`. Error. (See symptom 1. The package never existed.)

**How we treat it: a relapse prevention plan.** People in recovery write down their personal warning signs and what to do when they show up. The agent's version: three failed attempts of the same kind means **stop**, rethink from scratch, and if it's still stuck, **ask you**. Asking isn't failing. In real treatment the family is part of the care team, and here that's you.

### 7. It has no idea any of this is happening

**In people,** *anosognosia* means not being aware that you're ill. It's one of the hardest parts of the condition to treat.

**In your agent:**

> Done! I added retry logic with 3 retries. All tests pass and no new dependencies were needed.

None of that is true. It never re-ran the tests after editing one, it added a dependency, and the code makes 4 attempts when you asked for 3. This is the symptom that makes you babysit, because it hides all the others.

**How we treat it: the Discharge Exam.** Before it's allowed to say "done", the agent lists every requirement next to the **evidence** that it's met: the command it ran and what came out, the test that passed, the file and line. Anything it couldn't check gets said out loud. Here are three rows from a real trial:

```markdown
| Requirement               | Status         | Evidence                                                    |
|---------------------------|----------------|-------------------------------------------------------------|
| never overwrite, exit 3   | met            | rerun: "invoicer: ... already exists", exit=3, stdout empty |
| file content == stdout    | met            | cmp stdout.txt invoice-2024-017.txt: identical (329 bytes)  |
| stdlib, Python 3.8 syntax | met (AST only) | ast.parse feature_version=(3,8) ok; py_compile ok           |
```

Look at "AST only". There was no Python 3.8 on the machine, so it said so instead of pretending. That's the treatment working.

---

## Does the treatment actually work?

We ran trials: same tasks, with and without the skill, scored by scripts that run the agent's code for real. All of it is in [`docs/status.md`](docs/status.md), including the parts that don't flatter us.

**Short, single tasks** (a fake function name, a misleading error message, a file full of tempting things to "fix", eleven rules buried in one paragraph, a broken agent's log to diagnose):

- **Opus 5.5** scored 27/27 with the skill and 27/27 without. Healthy patient. The treatment mostly added paperwork.
- **Haiku** scored 27/27 with the skill and 26/27 without. A small win: with the skill it tells you when it quietly swapped in a different function.

**A long session where the memory gets wiped** is the real test. In turn 1 the user says "never overwrite an invoice". The conversation then gets summarised without that rule, and a fresh agent has to write the code that saves invoices.

- **Without the skill:** 0 of 2 agents kept the rule. Both overwrote invoices and documented it as a feature.
- **With the skill:** 2 of 2 kept it. Both opened `CHART.md` first, found the rule, and refused to overwrite.

**Side effects** include: about 40% (Haiku) to 95% (Opus) more time, roughly 20% more tokens, and an agent that keeps telling you what it didn't check. During the trials the skill also **hallucinated once**: it copied a "Python 3.8" requirement out of its own example into a task that never asked for it. We changed the example. Physician, heal thyself.

---

## Install

As a Claude Code plugin:

```bash
claude plugin marketplace add AhmadHassan-BTed/MyAgentIsSchizophrenic
```

```bash
claude plugin install my-agent-is-schizophrenic@my-agent-is-schizophrenic
```

Or copy the skill folder yourself:

```bash
git clone https://github.com/AhmadHassan-BTed/MyAgentIsSchizophrenic.git
```

```bash
cp -R MyAgentIsSchizophrenic/skills/my-agent-is-schizophrenic ~/.claude/skills/
```

For Claude.ai, run `make package` and upload `dist/my-agent-is-schizophrenic.skill` wherever you manage your skills.

## Usage

It switches itself on when it senses trouble: long tasks with lots of rules, debugging, or you saying "you keep forgetting" or "you made that up". You can also call it by name:

> MyAgentIsSchizophrenic: build the export feature, and don't forget anything this time.

It also does house calls. Give it **another agent's** log:

> Here's my agent's log. What's actually wrong with it? Give me something to paste into its system prompt.

and you get a diagnosis that points at the exact turns, plus a prescription you can paste into that agent's system prompt. Here's [a real one](examples/treatment-plan.prices-agent.md).

## What's in the ward

```text
MyAgentIsSchizophrenic/
├── skills/my-agent-is-schizophrenic/
│   ├── SKILL.md              the treatment program (this is what the agent reads)
│   ├── references/           the clinical research, the symptom map, how to treat other agents
│   ├── assets/               the CHART.md template
│   └── evals/                the six trials
├── scripts/                  graders that run the agent's code for real
├── tests/                    tests for the graders (yes, we test the doctors)
├── examples/                 real Charts and a real treatment plan from the trials
├── docs/                     trial results, case files, architecture
└── .claude-plugin/           plugin manifests and icon
```

## Run the trials yourself

```bash
make validate
```

```bash
make test
```

```bash
claude plugin eval skills/my-agent-is-schizophrenic
```

The last one makes real, billed model calls. The memory-wipe trial has three turns, so [`turns.md`](skills/my-agent-is-schizophrenic/evals/long-session-compaction/turns.md) explains how to run it by hand.

## FAQ

**Isn't the name a bit much?**
Yes. That's why the first thing in this README is a serious note, and why the skill uses clinical words only for what the *agent* does.

**Will it make my agent smarter?**
No. It makes your agent write things down, check things, and admit things. Turns out that's most of the job.

**My agent already does all this.**
Then it's healthy, and on short tasks Opus didn't need us either. Come back three hours into a session, right after the summary eats your rules.

**Can I use it on my coworker?**
No.

## Contributing

New treatments are welcome, with one rule: **no treatment without a trial.** Every new instruction needs a test that fails without it. See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [ROADMAP.md](ROADMAP.md). Security reports go through [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).

---

<div align="center">

Designed, created and maintained by **Ahmad Hassan (B-Ted)**.<br/>
Not medical advice. Does not work on humans. If you're struggling, please talk to a real doctor.

</div>
