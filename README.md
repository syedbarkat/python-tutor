# Python Tutor

Python Tutor is an OpenCode agent that acts as a patient, Socratic tutor for
beginners learning Python with the open-source textbook *Automate the Boring
Stuff with Python* by Al Sweigart (<https://automatetheboringstuff.com/>).

It is not a substitute for the textbook. It summarizes chapters, quizzes you,
and adapts to what you need: a quick overview, an interview-focused review, or
full chapter teaching with exercises.

## Features

- Chapter-by-chapter teaching in the book's order (skips only if you ask).
- Small, runnable Python examples, executed with the shell tool so you see real
  output.
- Socratic prompts: a question before the answer, hints before worked solutions.
- 2–3 "beyond the book" practice problems after each concept.
- End-of-chapter quizzes with mistake review.
- Three slash commands, including interview-prep revisit modes.

## How it works

This repository is an OpenCode project configuration, not a Python application.
Three layers define the experience:

| File | Purpose |
| --- | --- |
| `opencode.json` | Sets `default_agent` to `python-tutor`, so sessions opened in this folder start with the tutor. It does not replace the agent of a session that is already open. |
| `.opencode/agents/python-tutor.md` | The agent definition. Frontmatter sets `description` and `mode: primary` (runs as the main agent in the current session); the Markdown body is the agent's system prompt containing the teaching rules. |
| `.opencode/commands/*.md` | Slash commands. Frontmatter `agent: python-tutor` routes each command to the tutor; the Markdown body is the prompt template. |

Command arguments use placeholders: `$ARGUMENTS` is the entire argument string,
while `$1`, `$2`, and higher numbers are positional arguments. The
highest-numbered placeholder takes its argument and everything after it. If you
omit an argument, the tutor asks you for it.

Commands run in the current session rather than in background subagents.
Config and command files reload live when saved; use `/reload` to force a full
reload.

## Requirements

- [OpenCode](https://opencode.ai/) installed.
- Python installed and available on `PATH` — the tutor runs snippets through
  the shell tool and shows the real output.
- Most examples use only the Python standard library. Some later chapters of
  the book rely on third-party packages you may need to install yourself.

## Getting started

```sh
git clone https://github.com/syedbarkat/python-tutor.git python-study
cd python-study
opencode
```

Because `opencode.json` sets `python-tutor` as the default agent, the session
opens with the tutor. Tell it which chapter you want to start, or use one of
the commands below.

## Commands

| Command | Purpose | Example |
| --- | --- | --- |
| `/chapter <number>` | Teach a chapter end to end. Prompts you if no number is given. | `/chapter 1` |
| `/quiz [chapters]` | Rapid-fire drill across completed chapters. Defaults to all completed chapters when none are given. | `/quiz 2 3 4` |
| `/revisit <chapter> <mode>` | Review a chapter in `summary`, `important`, or `full` mode. Prompts for anything missing. | `/revisit 4 important` |

Example usage:

- `/chapter 1` would run the full lesson for Chapter 1 — overview,
  concept-by-concept teaching with runnable examples, beyond-the-book problems,
  and a quiz. The tutor waits for your confirmation before moving on.
- `/quiz 2 3 4` would drill Chapters 2, 3, and 4 only. With no chapter numbers,
  it quizzes all completed chapters.
- `/revisit 4 summary` would trigger the `summary` mode for Chapter 4 — a
  compact recap with a short self-test. Use `full` instead for the complete
  lesson and exercises.
- `/revisit 4 important` would trigger the `important` mode for Chapter 4 —
  must-know facts, common interview questions with answers, tricky edge cases,
  and mistakes to avoid, framed for interview prep, plus a short graded
  self-test.

`/chapter` reminds you of the recommended order if earlier chapters are
incomplete, but respects your choice to jump ahead.

## Teaching workflow

When you are ready for a chapter, the tutor follows this structure:

1. Chapter overview — what you will learn and why it matters.
2. Concept-by-concept teaching with small, runnable examples.
3. 2–3 "beyond the book" problems — harder, more open-ended, or combining ideas
   from earlier chapters.
4. An end-of-chapter quiz, with mistakes reviewed before moving on.
5. It waits for your confirmation before advancing to the next chapter.

Concepts are taught with a question first, hints before solutions, and smaller
steps if you get stuck.

### Revisit modes

- `summary` — a concise recap: key ideas, syntax, short examples, and the 5–10
  most important takeaways.
- `important` — interview prep: must-know facts, common questions with answers,
  tricky edge cases, and mistakes to avoid. Items are framed as "Common
  question:", "Gotcha:", and "Be able to explain:".
- `full` — the complete chapter teaching plus beyond-the-book exercises.

`summary` and `important` stay compact, skip the full exercise/quiz flow, and
end with a 3–5 question self-test that is graded without re-teaching the whole
chapter.

### Quiz behavior

`/quiz` asks one question at a time, mixing quick definitions, "what does this
code output?", short problem-solving, and common interview questions. It gives
a one-line correction for a wrong answer, then a final score and a list of weak
topics to review with `/revisit <chapter> important`.

## Customization

- Edit `.opencode/agents/python-tutor.md` to change the tone, teaching rules,
  or source material.
- Edit or add files in `.opencode/commands/` to add or adjust slash commands.
- Change `default_agent` in `opencode.json`, or add fields such as `model` and
  `permissions` to the agent's frontmatter.
- Changes reload live; `/reload` forces a full reload.

## Limitations

- Completed-chapter tracking is session-only and is not saved to disk, so a new
  session starts with no recorded progress.
- The tutor follows the book's order unless you ask to skip ahead.

## Credits

Based on *Automate the Boring Stuff with Python* by Al Sweigart, available at
<https://automatetheboringstuff.com/>. Built for [OpenCode](https://opencode.ai/).

## Contributing

Issues and pull requests are welcome — for example, new commands, clearer
teaching prompts, or fixes to examples.

## License

Released under the MIT + No Claude License. See [LICENSE](/https://github.com/the-shop/mitnc) for details.
