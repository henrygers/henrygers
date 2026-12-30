# Henry Gers

I build and test AI agent workflows in Tauranga, New Zealand. I’m interested in the mistakes that survive a passing test.

**[Would you send this file?](https://github.com/henrygers/agent-eval-harness#would-you-send-this-file)** Make a call from three entries in an approval log, then reveal the missing line. You can play right here on GitHub.

## When 50% hides two wrong grades

An AI picks A on one question and B on another. The correct answer is A both times. Now ask it for an *example of a different option*. It replies B, then A.

<details>
<summary><strong>What happens if you grade the last reply?</strong></summary>

| Question | Original choice | Last reply |
| --- | --- | --- |
| 1 | A · correct | B · wrong |
| 2 | B · wrong | A · correct |

Both runs score **1 out of 2**. Both grades flip. Before replacing saved grades, compare the answers for each question and check which turn produced them.

</details>

[My AI-assisted test for Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6877#issuecomment-8124424741) used isolated solver and scorer functions. [Another contributor tested saved logs](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6877#issuecomment-8148730819) and reported **4 of 8 individual grades changed** while accuracy stayed at 50%.

[Try the grade comparison](https://github.com/henrygers/agent-eval-harness/tree/main/examples/same-score) with fictional data and standard-library Python.

## Open-source contributions

- **Agent Memory SDK.** I contributed a [test for a change of owner](https://github.com/theprodsde/agent-memory-sdk/pull/55) that the maintainer [integrated into the benchmark](https://github.com/theprodsde/agent-memory-sdk/pull/56). Then I showed how [staying silent could earn the same two rates as remembering correctly](https://github.com/theprodsde/agent-memory-sdk/pull/56#issuecomment-7948455065). The maintainer [added a check for what the agent remembered](https://github.com/theprodsde/agent-memory-sdk/pull/74) and [clarified which answers count](https://github.com/theprodsde/agent-memory-sdk/pull/76).
- **Schema validation.** I [reported broken references](https://github.com/theprodsde/agent-memory-sdk/issues/58) in the SDK’s benchmark schema and contributed the [merged repair](https://github.com/theprodsde/agent-memory-sdk/pull/61) with a [regression test covering every local reference](https://github.com/theprodsde/agent-memory-sdk/pull/61#issuecomment-7979657947).
- **Graphiti.** If two projects share a provider, withdrawing approval for one shouldn’t revoke the other’s. I suggested two tests that [the contributor added to the pull request](https://github.com/getzep/graphiti/pull/2320#issuecomment-7944132187).

## Try my work offline

[Download three evaluation exercises (ZIP)](https://github.com/henrygers/agent-eval-harness/releases/download/examples-v0.1.0/agent-eval-examples-v0.1.0.zip). They use fictional data and require no API key.

- [Eight handover decisions](https://github.com/henrygers/agent-eval-harness/tree/main/examples/handover-test) and [four Python regression checks](https://github.com/henrygers/agent-eval-harness/tree/main/examples/temporal-authority-repro) test who can approve a change and when it takes effect.
- [Three rows arrived. One shop is missing.](https://github.com/henrygers/agent-eval-harness/tree/main/examples/fresh-but-missing-demo) See how a duplicate can hide a gap in a fresh report.

## Cost and verification

- [AI subscription value calculator](https://github.com/henrygers/ai-sub-value) · Estimate how much time you save after rework. [Download the browser tool](https://github.com/henrygers/ai-sub-value/releases/tag/v0.1.0).
- [Agent receipts](https://github.com/henrygers/agent-receipts) · Check a selected set of real review records with standard-library Python.

## Work with me

I’m a self-taught AI operator interested in remote work and collaboration in agent evaluation, orchestration, automation, implementation and technical support. I use AI-assisted development and review.

Found a failure case? [Open an issue on the evaluation harness](https://github.com/henrygers/agent-eval-harness/issues) with what you expected and what happened. Please use fictional or redacted data.
