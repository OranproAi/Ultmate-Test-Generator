# Test Case Generator

OrangePro-branded Codex skill for generating structured QA plans and actionable test cases from user stories, specs, PRs, and diffs.

## Contents

- `SKILL.md`: Skill instructions and trigger metadata
- `agents/openai.yaml`: Codex skill UI metadata
- `assets/`: Brand icons used by the Codex app
- `references/`: Planning and generation prompt references

## Install

### Option 1: Copy the folder

Copy this folder into your Codex skills directory:

```bash
cp -R test-case-generator ~/.codex/skills/
```

### Option 2: Use the packaged archive

If you have `test-case-generator.skill`, unpack it into `~/.codex/skills/test-case-generator`.

## Use

Invoke the skill in Codex with:

```text
$test-case-generator
```

Example:

```text
Use $test-case-generator to turn this Jira story and PR diff into a structured test plan and actionable test cases.
```

## Share

This repo is ready to publish on GitHub for manual installation by other Codex users.
