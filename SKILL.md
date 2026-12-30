---
name: learn-a-repo
description: Write a self-paced course that teaches how a codebase works, as short Markdown lessons in learning/ with real code, exercises that have been run, questions and answers, and an assignment when it suits. Use when the user wants to learn, understand or be taught a repo or part of one, asks for lessons, a course or a guided tour of the code, or says "do the learning thing". For a quick question about the code, just answer it.
argument-hint: "[path or topic] [with/without assignment]"
---

# Learn a repo

Write a course that takes someone from "I can run it" to "I could change it". It teaches the ideas behind the code, not
just where things are. Work in the current repo unless told otherwise.

## What to make

```
learning/
  README.md        index, what you need to know first, setup
  Lesson1.md ...   one idea each
  Answers.md       answers to every question
  Assignment.md    only if it suits (see below)
  code/            small programs the exercises use
  play/            dummy data to experiment on, if needed
```

If `learning/` already exists, read it first and extend or fix it rather than starting again.

## 1. Understand it first

1. Read the README, the entry point, the main path through the code, the tests, and the git history for reasons.
2. Build it and run it.
3. Work out the **one idea** that makes the rest make sense, such as "hooks explain, the sandbox enforces". Lesson 1
   teaches it, and later lessons return to it.
4. Look for what is surprising: odd-looking code that is there for a reason, bugs that shaped the design, limits. These
   make the best material.

Decide who it is for from what the user has said and from their other projects. If you can't tell, assume a working
programmer who is new to this field, and say so in the README. Don't stop to ask.

## 2. Plan the lessons

Each lesson teaches one idea and needs only the ones before it. A good order:

1. The problem, and the big picture
2. onwards: follow one real thing (a request, a call, an edit) through the program, a stage per lesson
3. Last: the hard parts, and what it can't do

Match the size to the repo:

| Repo                    | Lessons                                                           |
| ----------------------- | ----------------------------------------------------------------- |
| Small script or library | 1 to 3                                                            |
| Typical project         | 5 to 8                                                            |
| Large codebase          | Pick one path or subsystem, tell the user which, and offer others |

Leave out anything a reader could pick up by glancing at the code.

## 3. Decide on an assignment

An assignment is several hours of the learner's time, so it has to earn its place. What the user asked for always wins.
Otherwise:

**Write one when** the user wants to be able to change, maintain or contribute to the project, or to master the field it
is in, **and** all of these are true:

- there are natural things to add that touch several lessons
- the learner can check their own work, with tests or visible output
- the build and tests run quickly and safely on their machine

**Don't write one when** any of these is true:

- they asked how something works, or want an overview
- the course has three lessons or fewer
- the obvious tasks would be risky: production systems, real accounts, weakening security
- the project is unfinished and the tasks would soon be out of date

If it's a close call, leave it out and offer it in one line at the end. The lesson questions are there either way, unless
the user says otherwise.

### What makes a good one

- **Parts that get harder:** a small change that follows an existing pattern, a feature, an open problem with no model
  answer, then a few written questions about design and trade-offs.
- **Marks out of 100**, split between specific things that can be checked, with some for keeping the change small and in
  the style of the project. Say what the totals mean, and which lessons to revisit.
- **Hints** that point at the right place without giving the answer.
- Work on a branch, with the existing tests still passing after each part.
- Check that it can be done: find where each change would go and confirm that nothing blocks it. Don't add the solution
  to the repo.

## 4. Write the lessons

Use this shape:

```markdown
# Lesson N: Title

**Goal:** one sentence saying what you will know.

## The idea

Plain explanation. Define each new term in bold where it first appears.

## In the code

A short, real excerpt, naming the file and function, and why it is written that way.

## Try it

Commands to run, and what to notice.

## Questions

Two to four.
```

- **Length:** about 400 to 700 words, or 10 to 15 minutes. If it needs more, it is probably two lessons.
- **Voice:** plain, friendly and direct. Short sentences. Explain why before how.
- **Code:** quote it accurately, and mark anything left out with `...`. Refer to functions by name, because line numbers
  go out of date.
- **Real data:** show a real message, a real log line, real output, shortened if need be.
- **Tables and small text diagrams** where they are clearer than a paragraph.
- **Honesty:** say what the program gets wrong or can't do. "This was a real bug" teaches more than a tidy story, but
  only say it if it was.

**Exercises.** Prefer ones that show something surprising. The best ask the reader to break the program on purpose and
watch what happens, then tell them how to undo it. They must be safe: dummy data, no real accounts or secrets, nothing
that costs money without saying so.

**Questions** should need thought, not searching: "what would go wrong if...", "why not simply...". Every answer goes in
`Answers.md`, with the reasoning.

**The README** has a table of lessons with topic and code, setup commands that work when pasted, and how to undo changes.

## 5. Check everything

This is the step that matters most. Plausible explanations are often wrong, and running them is how you find out.

- **Run every command** in every lesson from the folder the lesson says, and use the real output.
- **Do every "break it" exercise** in a temporary copy, and confirm it fails the way you say.
- **Test the answers** wherever a question can be tested. If the result surprises you, find out why, then fix the lesson.
- **Check** that every file, function and link you mention exists.
- If something can't be run, such as clicking through an app, don't guess at the output. Tell the user which parts are
  untested.

If you find a bug or a misleading comment in the project, tell the user. Don't change the project's own code unless they
agree, beyond a small build target for the exercise programs if it needs one.

Clean up what you created while testing: temporary files, logs, test entries in the user's real app data. Better still,
don't create them there.

## 6. Finish

Link the course from the project's README. Don't commit unless asked. Then tell the user, briefly:

- if they asked a question, the short answer to it
- the lessons, and where to start
- what you couldn't test
- whether you wrote an assignment, and why, in one line
