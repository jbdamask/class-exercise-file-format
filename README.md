# class-exercise-file-format

The canonical spec for the class exercise file format used by training-class skills.

Skills that author or consume class exercises should point at this repo rather than
redefining the format, so files written by one skill can be read by another.

## What's here

- [`exercise-file-format.md`](exercise-file-format.md) — the full specification: front
  matter, the `# Setup and Configuration` section, section/exercise/step headings, step
  metadata lines, `<prompt>` blocks, and a complete worked example.

## The format in brief

A class lives in a single Markdown file named `<class-name>-exercises.md`, organized as a
three-level hierarchy: a class has many sections, a section has many exercises, and an
exercise has many steps.

- YAML front matter with `class_name`, `class_author`, `created_date`, `description`
- `# Setup and Configuration` — required skills, connectors, and other prerequisites
- `# Section <N>: <Name>` — each followed by a short description paragraph
- `## Exercise <N>: <Name>` — each followed by a short description paragraph; numbering
  restarts within each section
- `### Step <N>: <Name>` — each with `**Purpose:**` and `**Observations:**` lines, then
  instructional text and the literal text the student submits, wrapped in `<prompt>` tags

Read the spec for the exact rules; headings, field names, and ordering are not optional.

## Using it from a skill

Reference this repo in your skill's instructions, e.g.:

> Class exercise files follow the format defined at
> https://github.com/amroja-biz/class-exercise-file-format/blob/main/exercise-file-format.md

Known consumers:

- `class-creator` — authors exercise files
- `class-exercises` — reads them during class

## Changing the format

Both authoring and reading skills depend on this spec, so changes are breaking by
default. Prefer additive changes, and update the consuming skills alongside any change
that isn't backward compatible.
