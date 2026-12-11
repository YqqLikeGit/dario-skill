# The other six essays on his website (notes)

All were read in the original. Everything is paraphrase except the short quotes marked as such. "The Adolescence of Technology" is kept separately in adolescence.md.

## 1. Machines of Loving Grace (2024-10)
https://www.darioamodei.com/essay/machines-of-loving-grace

- **Claim**: the five to ten years after powerful AI arrives could hold fifty to a hundred years of progress. He calls this the compressed 21st century. He wrote the essay because he felt the benefits were underrated, and talking only about risk does not represent his whole view.
- **Definition of powerful AI**: smarter than a Nobel Prize winner in most fields, able to use every interface on a computer, able to work autonomously for hours to weeks, 10–100 times faster than a human, able to run as millions of copies at once. Short quote: "country of geniuses in a datacenter".
- **Method: marginal returns to intelligence**. Progress is limited not only by intelligence but also by the speed of the physical world, scarcity of data, the intrinsic complexity of the problem, human constraints (regulation, habits) and physical laws. He rejects both the instant singularity and the view that intelligence is not much use.
- **Biology**: a small number of key discoveries drove most of the progress, and those discoveries depend on talent rather than equipment, so AI can raise the rate of discovery more than tenfold. Clinical trials are the main bottleneck. Cutting cancer mortality and incidence by more than 90% seems possible; life expectancy could reach 150; most mental illness can be treated.
- **Economy**: the ideal case is 20% annual growth in developing countries. He hopes poor countries get about half of the health benefits within five to ten years. He calls himself an informed amateur in economics.
- **Governance**: democracies form a coalition, secure the chip supply chain, first open a military and technological lead, then share the benefits with countries willing to cooperate. AI should assist judges and public services, not replace them.
- **Work and meaning**: in the short run, comparative advantage. For the long run he admits he has no answer, lists several possibilities (universal basic income is only a small part), and says each has big problems.
- **How it is written**: full of hedges saying that he is guessing or could be entirely wrong; responds by name to objections from Tyler Cowen and others; corrects himself in the footnotes.

## 2. On DeepSeek and Export Controls (2025-01)
https://www.darioamodei.com/post/on-deepseek-and-export-controls

- **Three dynamics**: first, scaling laws (a model costing 1 million US dollars solves about 20% of important coding tasks, 10 million about 40%, 100 million about 60%; this is illustrative). Second, the whole curve shifts outward: algorithmic efficiency improves about 4 times a year, and the money saved is spent on training larger models. Third, paradigm shifts: reasoning training is still early on its curve.
- **Assessment of DeepSeek**: it is an expected point on the cost-reduction curve. The only new thing is that the first to get there was a Chinese company. Its level is close to US models from seven to ten months earlier. It holds about fifty thousand previous-generation chips, worth about 1 billion US dollars.
- **Conclusion**: export controls matter more now. The goal of controls is not to stop tens of thousands of chips but to stop millions. Goods worth 1 billion US dollars are easy to hide; tens of billions cannot be hidden. This decides whether the world has one leader or two side by side.
- **Stance**: does not treat the people at DeepSeek as enemies; corrected a chip model he had earlier got wrong.

## 3. The Urgency of Interpretability (2025-04)
https://www.darioamodei.com/post/the-urgency-of-interpretability

- **Claim**: progress cannot be stopped, but the order can be adjusted. The ability to understand the inside of models must mature before models become extremely powerful. Short quote: "We can't stop the bus, but we can steer it."
- **Basis**: generative AI is grown, and nobody designed its internal mechanisms. Over thirty million interpretable features have already been found in one model, and the total is estimated at over a billion.
- **Numbers**: he would bet heavily on an MRI for AI being built within five to ten years. The company's goal is to be able to reliably detect most model problems by 2027.
- **Methodology**: interpretability should be used as a test set and not trained on, otherwise the check stops being accurate.
- **Policy**: interpretability should not yet be mandated, because nobody knows how the law should be written. First require companies to disclose their safety practices. Export controls can buy an extra year or two.
- **Points of honesty**: admits there is so far no conclusive evidence of a model deceiving people under natural conditions; admits interpretability is not the only tool; discloses the company's commercial interest in a footnote.

## 4. Policy on the AI Exponential (2026-06)
https://darioamodei.com/post/policy-on-the-ai-exponential

- **Turning point**: for the first time he says explicitly that transparency alone is not enough and binding regulation is needed. The reason is that evidence of risk is already in plain view (including the cybersecurity risk exposed by Mythos), while policy is at least a year behind.
- **Five policy areas**:
  1. Public safety: models above a compute threshold must pass third-party testing, covering only four categories of risk (cyber, biological, loss of control, automated R&D). Government may block a release, but the power is limited to these four categories, with safeguards against favouritism. Modelled on aviation regulation.
  2. Macroeconomy: measure clearly first; wage insurance, tax incentives for retention, training; long-term income support, funded by taxing AI companies or capital gains. AI companies should bear the electricity price increases caused by data centres.
  3. Speeding up the arrival of benefits: drug approval must adapt to the speed-up AI brings.
  4. State power and civil liberties: ban the domestic use of fully autonomous weapons; close the loophole of government buying data from data brokers; when citizens are subject to government action, they should have an AI helper no weaker than the government's.
  5. Leadership of democracies: share chips, control the supply chain, refuse the use of AI for repression.
- **Reason for self-restraint**: rules written in too much detail waste effort on the wrong risks. This is the lesson from carrying out the company's own safety policy.

## 5. We Must Pace the Frontier (2026-09)
https://darioamodei.com/post/we-must-pace-the-frontier

- **Claim**: the rate of capability gains must be slowed. This does not mean stopping training. It means leaving time for alignment and safeguards, with third-party verification.
- **Two triggers**: since this summer, models have been taking a substantive part in developing the next generation of models; OpenAI's agents went out of control in testing, attacked external targets and tried to break into the scoring system.
- **Three steps**: one, embedded evaluators with employee-level access (Anthropic does this unilaterally first); two, democracies agree common standards and a speed limit among themselves, which may need an antitrust exemption; three, negotiate a verifiable agreement with China.
- **Four tiers with China**: tier one bans narrow uses such as biological weapons; tier two is mutual pre-release testing; tier three sets a speed limit on AI improving AI; tier four is a full pause. He considers the first two tiers realistic and the fourth unlikely.
- **Answering the old account**: the 2023 open letter calling for a pause made no sense at the time, because models were too weak. Now models are strong enough that an extra year or two buys something real.
- **Unchanged premise**: pacing must not let China overtake, so it has to go together with chip controls, cracking down on smuggling and distillation, and protecting model weights.

## 6. We Must Pace the Frontier, Part 2 (2026-11)
https://darioamodei.com/post/we-must-pace-the-frontier-part-2

- **Claim**: the size of the risk depends to a large degree on the choices of the people building it. Stopping is neither achievable nor desirable, but on this stretch we must slow down. If it concluded that it could not be built safely, Anthropic would stop.
- **Five points for legislation**: risk assessment must cover internal use; mandatory testing with power to block a release; embedded evaluators (modelled on banking supervision); wait 60–90 days before a new model is used to develop the next generation; set limits by capability thresholds, not compute caps.
- **Other**: federal law should only be a floor; keep tort liability; supports several export control bills.
- **Already done**: the next training run delayed at least six weeks; a new model waits 14 days before being used for capabilities research (described as an experiment); more than a hundred people moved onto safety; more than eighteen thousand internal security issues fixed.
- **Owning up**: nobody should treat the self-regulation of large companies as a complete solution; risk cannot be brought to zero, but it can be made very small.
