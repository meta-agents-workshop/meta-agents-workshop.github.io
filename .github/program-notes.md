# Program notes: talk titles, abstracts, speaker bios

Internal working file for collecting invited-talk titles, abstracts, and
speaker bios as they come in. Not published: the Pages workflow excludes
`.github/` from both the production and `/dev/` copies.

Workshop: Friday, December 11, 2026 (AEDT), Sydney.

## Status at a glance

| Slot | Speaker | Title | Abstract | Bio |
|---|---|---|---|---|
| Talk 1 (09:10) | Graham Neubig (online) | yes | yes | missing |
| Talk 2 (10:40) | Chelsea Finn (online) | yes | missing | missing |
| Talk 3 (11:05) | Ying Liu | missing* | missing* | missing |
| Talk 4 (13:00) | Bo Li | yes | yes | yes |
| Talk 5 (14:30) | Yuandong Tian | missing | missing | missing |
| UNMATCHED | "Darvin" (who is this?) | yes | yes | missing |

*Ying Liu's previously announced title (from the site, Nov 2026):
"Environments Are the New Data: Building Verifiable Environments and
Training Agents at Scale". No abstract on file; awaiting confirmation
that the title still stands.

## Talk 1: Graham Neubig (Carnegie Mellon University, online)

**Title:** Recursive Agent Optimization

**Abstract:** Recursive Agent Optimization (RAO) is a reinforcement
learning approach for training recursive agents: agents that can spawn
and delegate sub-tasks to new instantiations of themselves recursively.
Recursive agents implement an inference-time scaling algorithm that
naturally allows agents to scale to longer contexts and generalize to
more difficult problems via divide-and-conquer. RAO provides a method to
train models to best take advantage of such recursive inference, teaching
agents when and how to delegate and communicate. We find that recursive
agents trained in this way enjoy better training efficiency, can scale to
tasks that go beyond the model's context window, generalize to tasks much
harder than the ones the agent was trained on, and can enjoy reduced
wall-clock time compared to single-agent systems.

**Bio:** missing

## Talk 2: Chelsea Finn (Stanford University, online)

**Title:** Text as a Medium for Cumulative Learning

**Abstract:** missing

**Bio:** missing

## Talk 3: Ying Liu (Scale AI)

**Title:** not received in this round; previously announced as
"Environments Are the New Data: Building Verifiable Environments and
Training Agents at Scale"

**Abstract:** missing

**Bio:** missing

## Talk 4: Bo Li (University of Illinois Urbana-Champaign)

**Title:** Closing the Safety Loop: Toward Trustworthy, Self-Improving
Secure and Safe AI Agents

**Abstract:** As AI agents become increasingly autonomous, their ability
to reason, plan, and act in complex environments brings new challenges
for security and safety. Indirect prompt injection, agent poisoning, and
malicious tools can lead to policy violations and unsafe actions. A
central challenge is therefore how to enable agents to adapt and improve
while maintaining safe, policy-compliant behavior.

In this talk, I will present a unified framework that connects
adversarial evaluation, runtime protection, and agent self-improvement,
with safety certification as a guiding objective. I will introduce DTap,
a unified platform that combines diverse high-fidelity agentic
environments with automated red teaming to systematically assess agent
robustness across adversarial scenarios. The vulnerabilities uncovered
through this process provide actionable feedback for strengthening agent
defenses. I will then present an agentic guardrail framework that reasons
over execution trajectories and dynamically synthesizes verifiable safety
constraints to enforce policy-compliant behavior. Together, these
approaches establish a continuous feedback loop: adversarial testing
exposes weaknesses, runtime monitoring provides insight into agent
behavior, and both inform improvements to agent defenses as threats
evolve.

To assess progress toward trustworthy autonomy, I will also introduce a
unified pipeline for evaluating agent security across realistic web
environments and safety-critical tasks, providing a foundation for
standardized safety certification, and therefore providing certified
runtime safety protection solutions. By connecting vulnerability
discovery, policy enforcement, and adaptive defense, we try to identify a
path toward self-improving agents whose growing autonomy is supported by
systematic evaluation and increasingly rigorous safety assurance.

**Bio:** Dr. Bo Li is an Associate Professor in the Department of
Computer Science at the University of Illinois at Urbana-Champaign. She
is the recipient of the IJCAI Computers and Thought Award, Alfred P.
Sloan Research Fellowship, IEEE AI's 10 to Watch, NSF CAREER Award, MIT
Technology Review TR-35 Award, Dean's Award for Excellence in Research,
C.W. Gear Outstanding Faculty Award, Intel Rising Star Award, Symantec
Research Labs Fellowship, Rising Star Award, Research Awards from Tech
companies such as Amazon, Meta, Google, Intel, IBM, and eBay, JPMC,
Oracle, and best paper awards at several top machine learning and
security conferences. Her research focuses on both theoretical and
practical aspects of trustworthy machine learning, which is at the
intersection of machine learning, security, privacy, and game theory. Her
work has been featured by several major publications and media outlets,
including Nature, Wired, Fortune, and New York Times.

**Website:** http://boli.cs.illinois.edu/

## Talk 5: Yuandong Tian (Recursive)

**Title:** missing

**Abstract:** missing

**Bio:** missing

## UNMATCHED ENTRY: "Darvin"

Received 2026-12-10 as "For Darvin". No speaker by this name is in the
program; needs matching to a slot (or a new speaker?) before use.

**Title:** Introducing RSI-Bench

**Abstract:** Recursive self-improvement requires AI systems that can
carry out AI research. This includes proposing a change to a model or
training pipeline, testing it, judging whether it worked, and repeating
that cycle again and again. RSI Bench measures this directly with 45
open-ended research tasks contributed by 50+ researchers across ten areas
of model development, from pre-training and architecture to inference,
evaluation and alignment. Each task gives an agent a working baseline, a
validation script and up to 12 H100-hours; a separate grader scores the
submission on held-out data, and every task passes red-team trials before
it enters. Across 13 frontier models and 1,749 attempts, the best model
closes about 30% of the gap between baseline and theoretical best; on the
26 tasks with October results, the best score rose from 18 to 28 points
in two months. Trajectory analysis reveals agents change methods rather
than tune knobs, but their validation results overstate the hidden test,
weaker models stop early because they wrongly judge the work done, and
most failures are research judgment (strategy, stopping, experiment
design) rather than coding.

**Bio:** missing
