# Personal Finance

**Turn payment exports, income and balance snapshots into a reconciled monthly report.**

[简体中文](README.zh-CN.md) · [Skill](SKILL.md) · [MIT License](LICENSE)

Personal Finance is an Agent Skill for monthly personal bookkeeping. It separates consumption, refunds, internal transfers, and reimbursements, then generates a self-contained interactive HTML report. Your records live in the private location you configure.

## Install

Clone this repository into your host's skills directory as `personal-finance`, or import the root skill in a compatible host. Keep `SKILL.md` and `references/` together.

## First use

Ask your agent to use Personal Finance for a month. Provide your preferred private Git repository or local folder, reporting time zone and currency. The skill asks for relevant statements, off-platform income, balances, and reimbursements. See [storage setup](references/storage.md) for configuration. This repository distributes the workflow only.
