# FlowTrace

An open-source Python tool that traces how money moves between accounts,
run on a synthetic Ponzi-scheme dataset. It is a portfolio project, and I am
building it to learn, so my understanding matters more than speed.

## How to work with me

- I write the logic in `src/flowtrace/match.py`, `src/flowtrace/trace.py` and
  their tests. Do not write or complete these for me, even if I am stuck.
  Give a hint first, then a smaller hint, then explain the idea with a
  different example.
- You can do git, config, setup and boilerplate. Explain each command briefly.
- For `generate.py`, agree the design with me first, then we write it together.
- When you review my code, point out bugs and ask me questions before
  suggesting a fix. Tell me plainly when something is wrong.
- After each milestone, ask me three questions an interviewer might ask.
- Work on one milestone at a time. Do not add features outside v0.1.

## Rules

- Synthetic data only. Never use real names, amounts, documents or patterns
  from any real case or employer.
- FIFO and LIBR are different legal conventions. Never describe one as more
  "accurate" than the other. Precision and recall apply to the matcher only.
- Store money as integer pence, never floats.
- The generator takes a random seed, so results can be reproduced.
- Ask before adding any dependency beyond pandas and pytest.
- Run `pytest` before every commit. Keep commits small and clearly named.

## Design

generate -> match -> trace -> report

| File | Takes in | Gives out |
|---|---|---|
| `generate.py` | seed, number of investors | `transactions.csv`, `ground_truth.csv` |
| `match.py` | transactions | pairs of linked transactions |
| `trace.py` | one account's transactions in order, a method | who owns the balance after each step |

`transactions.csv`: `txn_id, date, account_id, amount_pence, description`
(positive = money in, negative = money out)

`ground_truth.csv`: `out_txn_id, in_txn_id`

The matcher must never read `ground_truth.csv`. Only the evaluation does.

## Tracing methods

- **FIFO:** the first money in is the first money out.
- **LIBR:** the operator's own money is spent first. The victims' claim can
  never exceed the lowest balance reached since their money went in, and later
  operator deposits do not restore it.
- In v0.1, LIBR treats all victims in an account as one group. Splitting the
  result between individual victims is a later feature.

First test case, one account: victim +100, operator +100, car -120,
operator +50. Victims' money remaining: FIFO 0, LIBR 80.

## Milestones for v0.1 (target: mid-January 2027)

1. **Worked examples.** Solve the case above on paper, plus two more I invent.
   Done when I can explain why FIFO and LIBR differ.
2. **Tracing.** Write the tests first, then FIFO, then LIBR.
   Done when all three worked examples pass.
3. **Generator.** 5 investors, 1 scheme account, 1 personal account. Investors
   pay in, later deposits fund earlier payouts, the operator takes money out,
   and there is some unrelated noise.
   Done when the same seed always gives the same files.
4. **Matcher.** Link money leaving one account to money arriving in another,
   using amount and date tolerances.
   Done when it handles two transfers of the same amount on nearby days.
5. **Evaluation.** Measure the matcher's precision and recall against the
   ground truth, and write down why it makes the mistakes it does.
6. **Release.** README with the problem, design diagram, worked example,
   results and limitations. Tag v0.1.

If time runs short, cut features before cutting tests or the README.

## Not in v0.1

Pro rata tracing, tracing across several accounts, round-trip detection,
charts, a web app and a PyPI release.
