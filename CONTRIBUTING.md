# Contributing

Corrections, price updates, and new playbooks are welcome.

## Changes to phone numbers and links

A changed digit in a helpline is the easiest way to turn this guide into a weapon. Any change to a phone number or web address must cite the official source it was checked against, and is checked by the maintainer against that official source before it is merged. This is a one-maintainer project, so check every number yourself.

## Guidelines

- **Cite prices.** Every price needs a source link and the month you checked it. Update [docs/costs.md](docs/costs.md) and any chart that uses the number.
- **Keep it person-agnostic.** No real names, addresses, account names, phone numbers, or details of anyone's devices or network.
- **Write for helpers, not experts.** Short sentences, plain words, numbered steps.
- **Keep the matrix honest.** If you change a score or a price, update all of these in the same change: [docs/protection-matrix.md](docs/protection-matrix.md), [docs/protection-charts.md](docs/protection-charts.md) (charts and the step table), [README.md](README.md) (chart and tier table), [prompts/context-pack.md](prompts/context-pack.md), [docs/costs.md](docs/costs.md), and [templates/protection-matrix-worksheet.csv](templates/protection-matrix-worksheet.csv).
- **Be kind.** Many readers arrive after losing money. No blame, in the text or in discussions. See the [code of conduct](CODE_OF_CONDUCT.md).
- **Flag harm fast.** If advice here could cause harm, open an issue with "urgent" in the title.
- **Use plain ASCII text** in Markdown and diagrams so files render the same everywhere.
- **Stay vendor-neutral.** The Microsoft setup is a worked example. When you add a product, add it to [docs/alternatives.md](docs/alternatives.md) by the job it does, and do not remove competing options. No affiliate links.
- **Link to official documentation** for any setup step, and prefer government and nonprofit sources for scam advice.
- **Free first.** If a free option does the job, list it before the paid one.
- **Keep prompts safe.** Prompts must never ask a reader to paste passwords, codes, or account numbers. Update [prompts/context-pack.md](prompts/context-pack.md) when a tier, score, or pack changes.
- **Test diagrams.** Mermaid blocks should render on GitHub before you open a pull request.

## Good first contributions

- A translation of a playbook to Google Workspace, Apple Business, or another MDM.
- Reporting contacts and free services for a country that is not listed yet.
- A fix for a broken link or an out-of-date menu path.

## How to propose a change

1. Open an issue describing the change and why.
2. Fork the repo, make the change on a branch, and open a pull request that links the issue.
3. Add a line to [CHANGELOG.md](CHANGELOG.md).
