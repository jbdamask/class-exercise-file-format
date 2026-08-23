# Class Exercise File Format (`<class-name>-exercises.md`)

This defines the exact structure of a class exercise file. Both `class-creator` (which
authors these files) and `class-exercises` (which reads them during class) depend on this
format being followed exactly. Do not deviate from headings, field names, or ordering below.

A class is organized as a three-level hierarchy: a class has one or more **sections**, a
section has one or more **exercises**, and an exercise has one or more **steps**.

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

## 3. Sections

Everything after Setup and Configuration is organized into sections. Each section is an
H1 heading: `# Section <N>: <Section Name>`, immediately followed by a 1-3 sentence
paragraph describing what the section covers. Section numbers are sequential from 1, in
file order.

```markdown
# Section 1: Getting Started

Students get oriented with the assistant and run their first connector-backed analysis.
```

Every class has at least one section, and exercises never appear outside a section. A
short class with no natural grouping still uses a single section — do not promote
exercises to the top level.

## 4. Exercises

Within a section, each exercise is an H2 section: `## Exercise <N>: <Exercise Name>`,
immediately followed by a 1-3 sentence paragraph describing what the exercise covers
overall (this paragraph is the "description" shown by List Exercises). Exercise numbers
restart at 1 within each section and run sequentially in file order.

An exercise is identified by its section and exercise number together — "Section 2,
Exercise 1" — since exercise numbers are not unique across the file.

## 5. Steps

Within an exercise, each step is an H3 section: `### Step <N>: <Step Name>`, where N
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
output from the previous step"). Content runs until the next `### Step`, `## Exercise`,
or `# Section` heading.

## 6. Heading levels at a glance

| Level | Heading                          | Numbering                  |
| ----- | -------------------------------- | -------------------------- |
| H1    | `# Setup and Configuration`      | n/a, exactly one, first    |
| H1    | `# Section <N>: <Name>`          | sequential from 1 per file |
| H2    | `## Exercise <N>: <Name>`        | restarts at 1 per section  |
| H3    | `### Step <N>: <Name>`           | restarts at 1 per exercise |

## 7. Full example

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

# Section 1: Working with the General Ledger

Students learn to pull GL data into context and reconcile it against outside sources.

## Exercise 1: Reconciling Bank Statements

Students learn to reconcile a bank statement against the GL using the assistant's reconciliation skill.

### Step 1: Load the data

**Purpose:** Get comfortable pulling source data into context before analysis.
**Observations:** Notice how the assistant asks clarifying questions about the account before proceeding.

<prompt>
Reconcile our Operating Account bank statement for July 2026 against the GL.
</prompt>

### Step 2: Review the breaks

**Purpose:** Learn to interpret a reconciliation output.
**Observations:** Point out the difference between timing breaks and true breaks.

<prompt>
Explain each reconciling item from the previous step in plain language.
</prompt>

## Exercise 2: Month-End Variance Commentary

Students draft variance commentary for the P&L close package.

### Step 1: Generate commentary

**Purpose:** Practice turning raw variance numbers into a narrative.
**Observations:** Notice which drivers the assistant calls out first and why.

<prompt>
Draft variance commentary for July 2026 opex vs. budget.
</prompt>

# Section 2: Reporting to Leadership

Students turn finished analyses into material an executive audience can read.

## Exercise 1: Building the Close Deck

Students assemble the month-end close deck from the analyses produced in Section 1.

### Step 1: Draft the summary slide

**Purpose:** Practice compressing a full analysis into an executive summary.
**Observations:** Notice how much detail the assistant drops, and whether it drops the right detail.

<prompt>
Draft an executive summary slide for the July 2026 close based on our variance commentary.
</prompt>
```
