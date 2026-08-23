# Class Exercise File Format (`<class-name>-exercises.md`)

This defines the exact structure of a class exercise file. Both `class-creator` (which
authors these files) and `class-exercises` (which reads them during class) depend on this
format being followed exactly. Do not deviate from headings, field names, or ordering below.

## 1. Front matter

```yaml
---
class_name: <string, required>
class_author: <string, required>
created_date: <YYYY-MM-DD, required>
description: <string, required — 1-3 sentence summary of the class>
---
```

## 2. Setup and Configuration section

Immediately after front matter: an H1 section titled exactly `# Setup and Configuration`.
Body is a bullet list with these labels (use `None` if not applicable — never omit the line):

```markdown
# Setup and Configuration

- Skills: <comma-separated AI skills/plugins required, or None>
- Connectors: <comma-separated MCP connectors required, or None>
- Other prerequisites: <accounts, files, access the student needs, or None>
```

## 3. Exercises

Each exercise is an H1 section: `# Exercise <N>: <Exercise Name>`, immediately followed
by a 1-3 sentence paragraph describing what the exercise covers overall (this paragraph
is the "description" shown by List Exercises). Exercise numbers are sequential from 1,
in file order.

## 4. Steps

Within an exercise, each step is an H2 section: `## Step <N>: <Step Name>`, where N
restarts at 1 within each exercise. Immediately below the heading, exactly two metadata
lines, in this order, each starting the line with the bolded label:

```markdown
**Purpose:** <one sentence — why this step exists / what it teaches>
**Observations:** <what the instructor wants the student to notice or learn from this step>
```

After the metadata lines, a blank line, then the step content: any instructional text
for the student (context, what to do, how to interpret the result), plus the exact text
the student should submit to the assistant, wrapped in a `<prompt>...</prompt>` tag:

```markdown
**Purpose:** <one sentence — why this step exists / what it teaches>
**Observations:** <what the instructor wants the student to notice or learn from this step>

<optional instructional text for the student>

<prompt>
<exact text the student submits to the assistant>
</prompt>

<optional follow-up text, e.g. what to look for in the response>
```

A step must contain exactly one `<prompt>` block with the literal text to submit —
never paraphrase or describe the prompt outside the tag instead of including it. A step
may have zero `<prompt>` blocks only if it's purely instructional (e.g. "review the
output from the previous step"). Content runs until the next `## Step` or `# Exercise`
heading.

## 5. Full example

```markdown
---
class_name: Intro to AI-Assisted Finance
class_author: John Damask
created_date: 2026-08-23
description: A hands-on class teaching a finance team to use AI connectors for common analyses.
---

# Setup and Configuration

- Skills: finance
- Connectors: NetSuite, Google Drive
- Other prerequisites: None

# Exercise 1: Reconciling Bank Statements

Students learn to reconcile a bank statement against the GL using the assistant's reconciliation skill.

## Step 1: Load the data

**Purpose:** Get comfortable pulling source data into context before analysis.
**Observations:** Notice how the assistant asks clarifying questions about the account before proceeding.

<prompt>
Reconcile our Operating Account bank statement for July 2026 against the GL.
</prompt>

## Step 2: Review the breaks

**Purpose:** Learn to interpret a reconciliation output.
**Observations:** Point out the difference between timing breaks and true breaks.

<prompt>
Explain each reconciling item from the previous step in plain language.
</prompt>

# Exercise 2: Month-End Variance Commentary

Students draft variance commentary for the P&L close package.

## Step 1: Generate commentary

**Purpose:** Practice turning raw variance numbers into a narrative.
**Observations:** Notice which drivers the assistant calls out first and why.

<prompt>
Draft variance commentary for July 2026 opex vs. budget.
</prompt>
```