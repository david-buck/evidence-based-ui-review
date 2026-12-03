# Evidence-based UI review

An Agent Skill for improving the copy, hierarchy and sequence of a user interface. Start with what the interface shows and what people are trying to do, then use research to test explanations. Sometimes the best recommendation is to leave the design alone.

## Install in Codex

Clone the repository into your personal skills directory:

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/david-buck/evidence-based-ui-review.git \
  "$HOME/.agents/skills/evidence-based-ui-review"
```

Start a new Codex session and invoke `$evidence-based-ui-review` with a screenshot or a description of the flow. For project-only use, place the same folder in your project's `.agents/skills/` instead. Other [Agent Skills](https://agentskills.io/specification)-compatible clients can use their own skill installation workflow. Keep `SKILL.md` and the complete `references/` directory together.

## Try it

> Review this sign-up flow. What is the first useful thing the user is trying to do? Suggest the smallest change that helps, keep mandatory checks intact, and tell me how to test it.

For a narrow copy review, supply current wording, who sees it, and what happens next. The skill should distinguish what it observes, what you supplied, and what still needs verification. It should not infer behaviour from a screenshot or promise an uplift.

## Evidence and attribution

The [pattern index](references/pattern-index.md) contains 82 entries drawn from the public catalogue of [Coglode’s Cookbook](https://www.coglode.com/cookbook). Detection cues, design suggestions and rule-outs are original interpretations. The index is for identifying possible explanations, not evidence that 82 interventions work. The separate [evidence cards](references/evidence.md) point to original studies and distinguish the effects they measured from hypotheses about a new interface.

This project is independent and not affiliated with Coglode. Its original material is licensed under the MIT licence. Coglode's material and the cited publications remain with their respective rights holders; they are linked, not included.

Version 0.1.0 is an initial public release, not a validation of design outcomes.
