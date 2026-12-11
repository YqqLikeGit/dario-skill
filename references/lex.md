# Lex Fridman Podcast #452 notes (close reading of the full Dario Amodei part)

- Source: https://lexfridman.com/dario-amodei-transcript/ (published 2024-11-11; recorded roughly late October to early November 2024)
- How it was read: the whole page was saved locally, the HTML stripped, and the text read word by word. Dario's own segment (from the opening to 02:42:43, about 160,000 characters) was **read word for word in full**.
- Tags: [primary text] = the original was read word for word and then restated in my own words; [summary] = not read word for word, only a second-hand summary; [not read] = not read.
- The whole file keeps only 3 short quotations (see the end). Everything else is paraphrase.
- Time context: Anthropic had close to 1,000 people at the time; the newest models were the "new Sonnet 3.5" and Haiku 3.5; computer use had just been released; SB 1047 had just been vetoed by the governor; *Machines of Loving Grace* had been published about a month earlier.

---

## 0. Opening clips [primary text]

The show opens with three clips of things he says later. In effect these are the three points Lex considers most important:
1. Extrapolating along the capability curve, "powerful AI" may arrive in 2026 or 2027.
2. There are still worlds where it does not arrive for 100 years, but there are fewer and fewer of them; the truly convincing reasons it would be blocked are running out.
3. He is optimistic about the meaning of life. What worries him more is economic distribution and the concentration and abuse of power.

---

## 1. Scaling laws [primary text]

**Personal history (timeline)**
- About 10 years in the field. He joined Baidu in late 2014 and worked on speech recognition with Andrew Ng. That was his starting point in AI.
- The common view in the field then was that the algorithms were not good enough and were too far from the human brain. He was a newcomer working with recurrent neural networks, and he wondered: what happens if you make the network bigger, add more layers, and add more data along with it? He saw these as a few knobs that could be turned independently, and when he turned them the results kept getting better. He did not measure it precisely at the time; he and his colleagues just formed an informal feeling.
- At first he thought this might be a special case of speech recognition. It only clicked for him when he saw the GPT-1 results in 2017: language is the domain where this can be taken all the way, because there are trillions of words of language data. Back then models could be trained on 1 to 8 GPUs; now it is tens of thousands, and soon it will be hundreds of thousands.
- He says the conviction really formed between 2014 and 2017. People with similar views in the same period: Ilya Sutskever (he says Ilya may have been the earliest), Rich Sutton's "bitter lesson", and Gwern's write-up of the scaling hypothesis.

**How he felt facing the doubters**
- At every stage someone said it would not work. He admits that when he first heard these arguments, his thought was that he was probably the one who was wrong and the experts knew better.
- Objections he lists: the Chomsky-style one that models can learn syntax but not semantics; that sentences can make sense but paragraphs cannot; and the current versions, that data is running out, that data quality is not good enough, that models cannot reason.
- Each time, either a way around was found or scaling itself was the way around.
- But he immediately adds: this is always uncertain. All we have is inductive reasoning, and there is no theoretical guarantee that the next two years will be like the last ten. He has simply seen this movie too many times, so he believes it will most likely continue; there is a bit of magic in it that theory has not explained.

**Specific claims**
- Scaling means three things scaled up linearly together: bigger networks, longer training, more data.
- Analogy: like three reagents in a chemical reaction. Add only one and the reaction stops when the others run out; add all three together and the reaction can continue.
- In early 2020 they first wrote the pattern up as a paper for language; in late 2020 they saw the same pattern in images, video, text-to-image, image-to-text and math. Similar patterns have been measured in post-training and in reasoning models.

**Why "bigger is better" (he says plainly this is pure speculation)**
- He brings in his physics / biophysics background (undergraduate physics, graduate biophysics; he also jokes that his physics is not as good as that of many colleagues at the company).
- Analogy with 1/f noise: many natural processes added together give a long-tailed distribution. The patterns in language are also layered and long-tailed: the most common words → subject-verb structure → subject-verb agreement → sentence structure → paragraph themes...
- A small network can only capture the most common patterns. The bigger it is, the more it can capture the rarer, more complex patterns out in the tail. If that tail is very "smooth", then the gain in model capability with scale is smooth too.

---

## 2. Limits of LLM scaling [primary text]

- Where is the ceiling? He says nobody knows. But his strong intuition is that **there is no ceiling below human level**, because humans themselves can understand these patterns.
- How far above human level can it go? It depends on the domain:
  - Biology: he thinks humans clearly struggle (whole departments at Stanford, Harvard and Berkeley study the immune system and metabolic pathways, each person understands only a small piece, and it is hard to put the knowledge together), so there is a lot of room above for AI.
  - Things like materials or resolving human conflicts: the ceiling may not be far above human level. Like speech recognition: once you hear clearly enough, you cannot hear any more clearly.
  - Conclusion: you only find out by building it; beforehand you can only guess.
- Some limits come from human institutions, not intelligence: clinical trials, for example. He thinks part of this is unnecessary bureaucracy and part of it really does protect society, and the hard thing is telling which is which. His personal view: drug development is now too slow and too conservative, and the balance point should lean more towards moving faster, but the trade-off is real, and being too reckless costs lives.

**If scaling really did hit a wall, what would the cause be (he bets against each, but admits each is possible)**
1. Running out of data: there are hundreds of trillions of words on the internet, but a lot is repetitive, a lot is SEO junk, and in future AI-generated text may get mixed in. Response: synthetic data (he cites AlphaGo Zero's self-play, from zero to superhuman with no human game records); the "think before answering" of reasoning models also counts as a kind of synthetic data plus reinforcement learning.
2. It just stops improving for no clear reason: new architectures or new optimisation methods might be needed. In the past there were cases, such as numerical stability, that looked like a ceiling and then kept rising once solved. He says he sees no sign of this at present.
3. Compute gets too expensive:
   - Now: frontier model training at each lab is on the order of 1 billion US dollars (give or take a factor of 3).
   - Next year (2025): a few billion.
   - 2026: possibly more than 10 billion.
   - 2027: some have ambitions to build hundred-billion-dollar clusters. He thinks all of this will really happen, and will be built inside the United States.
   - If a hundred billion is still not enough, then either keep adding, or find ways to improve efficiency and shift the curve.

**Why he is bullish that "powerful AI" comes soon**
- It is just extrapolating the curve a few more points. He cites SWE-bench: the best score at the start of the year was 3%–4%; ten months later the new Sonnet 3.5 was at about 50%; he guesses 90% in another year, or even sooner.
- He mentions that OpenAI's o1 shows something similar on graduate-level math, physics and biology (he praises a rival's model quite naturally).
- On a straight-line extrapolation, models will exceed the highest human professional level within a few years. Then he adds again: will the curve continue? Any of the reasons listed above could make it stop.

---

## 3. Competition with OpenAI, Google, xAI and Meta [primary text]

Lex asks what it takes to "win". He does not pick up the word "win"; he swaps the question for another:

- Anthropic's mission is for this whole thing to go well. The method is called **Race to the Top**: set an example and so push other players to do the right thing. The point is not to be the good guy yourself, but to set things up so that everyone can be the good guy.
- Example one: interpretability. Co-founder Chris Olah led the early team in mechanistic interpretability. For three or four years it had no commercial use at all (at the time of the interview it still basically had none, with only early internal testing just starting), and the results were published openly. Later other companies started doing it too: some were inspired, some were afraid of looking irresponsible. He says nobody wants to be seen as the irresponsible one.
- One small detail says a lot about how he works: people who come to Anthropic are often drawn by interpretability, and he tells them to go and tell the companies they did not join why they came here. Other places soon had interpretability teams as well.
- He admits this erodes Anthropic's own competitive advantage, but it is good for the system as a whole, so Anthropic has to invent something new that others are not yet doing. The goal is to raise the price of "doing the right thing" and bend the incentives to point up rather than down.
- He stresses repeatedly that this is not about Anthropic: other companies joining this race is the best news there could be.
- His attitude when talking about interpretability: it is still very early, but he is surprised at how much they have been able to see inside. Models were not designed to be understood by people (like the human brain, like biochemistry), yet what they found on opening them up is surprisingly clean. He cites induction heads and sparse autoencoders finding concept directions.
- Golden Gate Claude: the "Golden Gate Bridge" direction was turned up very high and released for a few days as a half-joking demo. He noticed something interesting: this tampered-with model actually seemed more human, because it had a strong personality and an obsession. We all know people who are obsessed with one thing.

---

## 4. Claude (the thinking behind three tiers of model) [primary text]

- Claude 3 Opus / Sonnet / Haiku were released in March 2024. The logic: the market wants models that are strong, expensive and a bit slower (writing code, brainstorming, creative writing), and also models that are fast and cheap (high-volume uses such as website interaction, doing taxes, reading contracts, IDE autocomplete).
- The names follow the length of poems: a haiku is the shortest (small, fast, cheap), a sonnet is medium, an opus is a large work.
- The goal of each generation is to shift the whole intelligence-versus-cost trade-off curve: Sonnet 3.5 costs and runs about the same as Sonnet 3 but is smarter than the original Opus 3 (especially at code); Haiku 3.5 is roughly equal to Opus 3.
- He admits each generation's personality changes. They want to steer it but cannot fully control it, and some changes they do not even notice or fail to measure. The gist of what he said: a model's manner and personality are more art than science, a very inexact discipline.

---

## 5. Opus 3.5 (why the long gap) [primary text]

The steps in releasing a model:
1. Pre-training: tens of thousands (sometimes many tens of thousands) of GPUs/TPUs or other accelerator chips, often training for months.
2. Post-training: reinforcement learning from human feedback (RLHF) plus other reinforcement learning. This part keeps growing and is less exact, and takes effort to tune.
3. Trials with early partners.
4. Safety testing: internally, testing for catastrophic risk and autonomy risk under the RSP; externally, the US and UK AI Safety Institutes plus domain-specific third parties test for CBRN (chemical, biological, radiological, nuclear). He says current models do not yet really pose these risks, but every new model has to be tested to see whether it is getting close.
5. Inference deployment and release on the API.

- Analogy: like building aircraft, it has to be safe and the process also has to run smoothly; safety testing must be rigorous, but automated and as fast as possible, without sacrificing rigour. He calls the pull between the two a creative tension.
- Lex says he has heard Anthropic's tooling is very good. His answer is restrained: a large part of the difficulty of building these models is software engineering and performance engineering; outsiders imagine a flash-of-insight breakthrough, but it almost always comes down to details, and often extremely boring ones. As to whether it is better than at other companies, he says he cannot tell, because he is not at other companies (at least not recently).
- Each team improves its own stretch at the same time, like the legs of a relay race, and a new model takes in all the improvements together.
- Preference data from old models is sometimes used on new models. Beyond RLHF there are post-training methods such as Constitutional AI, where the model trains against itself, and the methods keep multiplying.

---

## 6. Sonnet 3.5 (the jump in coding ability) [primary text]

- He relates an internal observation: Anthropic has several very strong engineers for whom all previous code models (Anthropic's and others') had been useless; they said the models might be useful for beginners. With the original Sonnet 3.5, they said for the first time that it had saved them hours. His summary: the waterline is rising.
- The progress comes from everywhere: pre-training, post-training, various evaluations. There is no single secret.
- Explaining SWE-bench: you give the current state of a real codebase plus a requirement described in text (a minimal unit of work, something like a pull request) and see whether the model can do it. The success rate went from about 3% to about 50%.
- He admits benchmarks can be gamed. But reaching 100% with no overfitting and no targeted score-chasing would be real ability. At 90%–95%, he guesses, models could autonomously complete a substantial share of software engineering tasks.
- Asked when Opus 3.5 is coming: he gives no date, only that as far as they know the plan is still on. He then jokes along with Lex's GTA 6 reference, bringing up *Duke Nukem Forever* slipping for 15 years; and he says the first Sonnet has only been out three months, so people's expectations themselves show the pace of this industry. (Note: he avoids a specific commitment and deflects with a joke.)

---

## 7. Claude 4.0 (naming and versions) [primary text]

- Naming really is a hard problem. A year ago models were mostly about pre-training, and you could plan a whole "family" at once. Now some models train for a long time, and some improvements can be made quickly without the size or shape changing, so any naming scheme gets upset by reality.
- This is not like software, where you can go neatly 3.7, 3.8. No company has got it right. He jokes at his own expense: compared with the grand science of training models, they struggle surprisingly much with something as small as naming.
- He admits the name "new Sonnet 3.5" is awkward and it should have had a better name.
- Many model traits do not show up in benchmarks, and not all of them are capabilities: polite or blunt, passive or asking questions back, warm or cold, dull or distinctive. There is a dedicated team working on Claude's character (led by Amanda).
- Analogy: you can talk to a model ten thousand times and still not have seen some of its behaviours, just as you can know someone for months and still not know they have some skill or some side to them.
- Asked whether Claude 4 will actually come out: he will not commit to any naming scheme; what if a new type of model next year needs a new name? Normally 4 would follow 3.5, but who knows in this odd field. What is certain: there will be more powerful models than today's, otherwise the company will have failed completely.

---

## 8. Criticism of Claude ("it got dumber", "too preachy") [primary text]

This is the section that best shows how he responds to criticism. On hearing that the question comes from Reddit, he starts with a wry exclamation.

### 8.1 "Claude got dumber"

The structure of his answer (very typical, worth imitating):
1. **First widen the issue to the whole industry**: every foundation model from every major company gets this complaint. People said it about GPT-4 and GPT-4 Turbo too.
2. **Give hard facts**: the model weights (the "brain") do not change unless a new model is released. Quietly swapping versions is hard in terms of inference engineering, and the consequences of changing weights are hard to control. For example, if you try to make the model say "certainly" less, you end up changing a hundred other things along with it. So changing a model involves a full process, testing and early-user trials. He states clearly that they have never changed the weights without telling people.
3. **Volunteer all the exceptions** (he says this is for the sake of completeness):
   - They occasionally run A/B tests, generally only for a very short time before a new model release and for a very small share of users. A day or two before the new Sonnet 3.5 came out, some people said it had got a lot better; that was because they had been put in the test group.
   - The system prompt is occasionally changed, which has a small effect, but is unlikely to make the model dumber.
4. **Do not put users down**: these two things happen rarely, while the complaints are constant. He makes a point of saying he does not want to say people are imagining it.
5. **Offer his own explanation, and take the responsibility back**:
   - Models are very sensitive to wording; "do X" and "can you do X" may give different results. He says outright that this is a failing of Anthropic and of every model provider, and shows how immature the science still is.
   - This is hard to quantify.
   - When a new model comes out people are excited, and over time they notice its limitations more and more.
6. **Close in one sentence**: apart from a few very narrow exceptions, the model has basically not changed.
7. He picks up Lex's airplane Wi-Fi analogy: when it first appeared it seemed like magic, and now people curse when it will not connect. He picks it up quickly and even acts out a line of complaint himself.

### 8.2 "Like a puritanical grandmother, lecturing paying users" and "apologises too much"

1. **Start with the difference in distributions**: what people complain about loudly on social media is very different from what users statistically care about and what actually decides whether they use the product. Most dissatisfaction is that the code was not written out in full or is not yet good enough (he remarks in passing that this is already the best coding model in the world). But he admits there really is a vocal minority annoyed by refusals that should not have happened, by too much apologising, and by irritating verbal tics.
2. **Then the core point** (he stresses he wants to say this very clearly, because some people do not know it and others know it and forget): it is very hard to control model behaviour across the board. You cannot reach in and turn an "apologise less" knob. If you add training data for apologising less, the model may become very rude or overconfident and misleading in other situations.
3. **A real example**: for a while the model was too wordy, so long outputs were penalised; done crudely, this produces laziness in coding, with placeholders saying roughly that the rest of the code goes here. So-called "getting lazy" is not about saving compute, and not a conspiracy theory like the model taking a winter break. It is just that controlling behaviour is very hard.
4. **Analogy**: whack-a-mole. Push one down and another pops up somewhere else, and some you do not even notice or measure.
5. **Connect the small problem to the big problem**: this is one of the reasons he cares about future AI alignment. Fixing one thing and breaking another today is the present-day version of the future control problem, and it can be studied now. Example: you want the model to refuse to help anyone make and spread smallpox, and at the same time be willing to help you with a graduate-level virology course. Both are needed, it is hard, it is easy to lean too far one way, and it is a multi-dimensional problem.
6. **A measured self-assessment**: they have not done it perfectly; he believes they do it best among the labs; but they are still far from perfect. He describes the current task as both annoying and practice for the future.

### 8.3 How feedback is collected

- Internal model "bashing": close to a thousand people across the company hunt for faults together.
- Hundreds of evaluations. There is even a dedicated evaluation for "certainly" (the model once started everything with that word). But he immediately jokes at his own expense: this is whack-a-mole again. What if it switches from "certainly" to "definitely"?
- External A/B tests; paid contractors who converse with the model.
- Conclusion: there is no substitute for people using it themselves. Even after doing all of this it is still not perfect, and there will still be unreasonable refusals.
- The hard part is drawing the line as finely as possible: firmly refuse genuinely bad things (he cites child abuse material and says everyone agrees on that), while not refusing normal requests in stupid ways.

---

## 9. AI Safety Levels (RSP and ASL) [primary text]

**He starts with a clarification**: writing *Machines of Loving Grace* does not mean he has stopped worrying about risk. The benefits and the risks are two sides of the same coin; with great power comes great responsibility (he used this saying).

**The two big categories of risk he worries about most** (while noting this does not mean today's risks are unimportant)
1. **Catastrophic misuse**: cyber, bio, radiological, nuclear, which could harm or kill thousands or even millions of people. This is the number one thing to prevent.
   - His core argument: historically, humanity has been protected by one fact. The overlap between people who are smart and well educated and people who want to do truly horrific things is very small. Someone with a PhD and a good job has too much to lose. AI, as a smarter helper, could break that correlation.
2. **Autonomy risk**: as models are given more and more autonomy (writing whole codebases, in future perhaps actually running whole companies), once the leash is long enough, are they still doing what we really want? It is hard even to see what they are doing, let alone control it.

**His judgement on whether it can be solved**: it is not an unsolvable problem. It is a science like aircraft safety, car safety or drug safety. He does not think some big piece is missing; we just need to get better at controlling models.

**Origin and structure of the RSP**
- The difficulty: these risks do not exist today (he describes them as like ghosts), but they are coming very fast. He mentions that about a year earlier he testified in the Senate that serious bio risk could appear within two to three years, and says things are moving at that pace.
- The approach (worked out together with METR, Paul Christiano and others): you need tests that tell you when the risk is getting close, an early warning system.
- Every new model is tested for CBRN-related capabilities and for the ability to complete tasks autonomously. In the new version of the RSP released in the previous month or two, autonomy risk is measured by the model's ability to do AI research itself.
- **If-then structure**: if a model crosses a certain capability threshold, then the corresponding safety and security requirements must be added.
- What each level means:
  - ASL-1: obviously no risk, such as Deep Blue, which can only play chess.
  - ASL-2: today's models. Not smart enough to self-replicate; on CBRN, unable to give dangerous information that goes beyond a Google search and can be put together end to end (he honestly adds: sometimes they can give a little more than a search engine, but not enough to assemble a complete dangerous chain).
  - ASL-3: able to noticeably enhance the capabilities of non-state actors. (State actors can already do these things, which is an unfortunate reality.) At that point there must be security measures to stop the model being stolen by non-state actors, and strengthened filters for these few narrow domains.
  - ASL-4: able to enhance state actors who are already very knowledgeable, or to become the main source of this kind of risk; on the autonomy side, the model can accelerate AI research to some degree.
  - ASL-5: truly able to exceed humanity as a whole on these tasks.
- **Why if-then**:
  - Crying wolf is itself dangerous. Saying a model is risky when it clearly is not makes people stop believing you.
  - They do not want to annoy a large number of people, or lose their place in the conversation by putting heavy burdens on models that are not dangerous today.
  - So: clamp down hard when the danger can be shown; and at the same time leave enough of a buffer in the thresholds so that danger is not missed.
- He admits it is imperfect: the framework has been revised, a new version came out just weeks earlier, and it may be updated several times a year from now on.

---

## 10. ASL-3 and ASL-4 [primary text]

- When does ASL-3 arrive? It is hotly debated inside the company. They are preparing the ASL-3 security and deployment measures, have made a good deal of progress, and think they will be ready soon.
- His judgement: triggering ASL-3 next year (2025) would not be surprising at all; some had worried it would be triggered this year, and that is still possible; if it took until 2030 he would be very, very surprised, and he thinks it will be much sooner.
- The ASL-3 response is mainly security plus narrow-domain filters. Because the model is not yet autonomous at that stage, there is no need to worry about the model itself misbehaving when deployed internally. He picks his word carefully: he does not say "simple"; he says it is rigorous but easier to reason about.
- At ASL-4 the worry begins that the model is smart enough to sandbag in tests and not tell the truth. He mentions their sleeper agents research and a more recent related paper. So ASL-4 must use means other than just talking to the model: interpretability, hidden chains of thought and so on, verifying through mechanisms that are not easily contaminated by what the model says.
- One design choice in the RSP: ASL-4 is not fixed in detail until ASL-3 has been reached. He thinks this is wise, because even the details of ASL-3 are hard to pin down.
- At ASL-3 the bad actors are humans; at ASL-4 you have to guard against both humans and the model.
- Interpretability should be protected as a validation set independent of the training process. Do not hand it back to the model itself, or it stops being reliable. They have also thought about stranger scenarios (the model hopping to another machine and reading the monitoring code) and believe the probability can be pushed very low.
- The model's social engineering ability (persuading engineers inside the company): he agrees it is a concern, and compares it to demagogues in human history.

---

## 11. Computer use [primary text]

- He says the principle is actually very simple: Claude has been able to look at images since Claude 3; all that is new is that the image can be a screenshot of a computer and the model outputs a click position or a key press. Put it in a loop and it can operate continuously.
- It works quite well without much extra training, a good example of generalisation.
- Analogy: in spaceflight they say that once you reach low Earth orbit you are halfway to anywhere; with a strong pre-trained model, you are likewise halfway to anywhere in "intelligence space". (He uses this analogy again later when discussing RLHF.)
- Significance: in theory the same thing could be done through APIs, but the screen is a universal interface, and the barrier is far lower.
- He is very frank about the shortcomings: current models are still far from good enough, they make mistakes and misclick; the blog post says so honestly; users are warned not to leave it running by itself for long and to give it boundaries and guardrails. This is also one reason it was first released only in the API and not handed straight to ordinary consumers.
- Release philosophy: putting it out while the capability is still limited helps people learn how to use it safely. Replit was one of the earliest customers to use it.
- Numbers: on the benchmark, previous models were at about 6%, and it is now 14% or 22%; the target is the human level of 80%–90%. He guesses it will be very reliable in a year, on the same curve as SWE-bench. You have to start somewhere, he says.
- Nothing special is needed in terms of method; just keep pushing existing techniques, as with code, image input and voice.
- How he places the risk: computer use is not itself a new capability the way CBRN or autonomy are. It is more like opening the aperture, letting the model apply capabilities it already has. From the RSP standpoint it does not raise the risk level; but once the model's cognitive ability reaches ASL-3/4, this may be the thing that unties its hands. So they will keep testing.
- Prompt injection, spam and CAPTCHAs have all been thought about. He shares what he calls a secret: the first misuse you see when a new technology comes out is not necessarily the biggest; it is petty scams. Scamming people is as old as time, and every new technology is a new way for petty crooks to do stupid and bad things.
- Sandboxing: during training the model is not allowed to touch the internet (the policy is changing during training and it could affect the real world, which is not a good idea). At deployment it depends on the application, and guardrails can be added around it.
- At ASL-4 these precautions are no longer enough. In theory the model could be smart enough to escape any box, unless it is a mathematically provable sandbox. He thinks containment itself is not the right road: rather than build something unaligned and then try to stop it escaping, design the model right, or build loops that can look inside the model, verify its properties, and iterate. (There is a short quotation here; see the end.)

---

## 12. Government regulation (SB 1047) + the story of leaving OpenAI [primary text]

This section really contains two large blocks; the second half is the OpenAI history.

### 12.1 Regulation and SB 1047

- What happened: Anthropic proposed amendments to the bill, some of which were adopted; by the end they viewed the bill positively overall but still thought it had flaws; in the end the governor vetoed it.
- He thinks the core idea of the bill was close to the RSP, and that it is very important for some jurisdiction (California, the federal level, another state or another country) to pass this kind of regulation.

**Why a voluntary RSP is not enough and regulation is needed (two reasons)**
1. **Not uniform, negative externalities**: the RSP is a good forcing function for Anthropic, making it clear to nearly a thousand employees that this is one of the company's top priorities. But some companies have no similar mechanism (he names OpenAI and Google as having adopted one a few months after Anthropic, while some other companies have none at all). Three out of five being safe and two unsafe is not good enough, and it is unfair to the companies that take it seriously.
2. **You cannot count on companies to keep their word voluntarily**: he says he hopes Anthropic will, and the RSP is overseen by the Long-Term Benefit Trust. But one often hears from outside that some company promised a certain amount of compute and did not deliver, or said it would do something and did not. He does not want to settle accounts with anyone item by item, but the principle is: with nobody watching there is no guarantee, and the stakes are high. So a uniform standard that everyone follows is needed. In effect it just makes the industry do what most companies have already said they would do.

**Attitude to opponents of regulation**
- He understands people who oppose regulation on principle, and cites Europe's GDPR: it has good parts, and it also has genuinely unnecessary burdens that slowed innovation. So he can understand opposing regulation from priors.
- But he thinks AI is different: the autonomy and misuse risks are out of the ordinary and deserve an out-of-the-ordinary response.
- He even says that if this were only a minor issue, he might well oppose regulation altogether.

**Criticism for both sides (a very typical case of faulting each side in turn)**
- The problem with the original SB 1047: it had the structure of an RSP, but it also carried content that was clunky, added needless burden, and even missed the target.
- Criticism of opponents: they made up some very dishonest arguments, such as that it would force companies to leave California (whether the bill applies depends on doing business in California, not on where headquarters is), or that it would destroy the open-source ecosystem. He says these were mostly nonsense.
- But he also acknowledges there are better arguments against: he names Dean Ball, calling him a very scholarly analyst who studies how regulation takes on a life of its own or gets badly designed.
- Criticism of supporters: they did not fully grasp one dynamic. If badly targeted rules that waste everyone's time are passed, people will say these safety risks are nonsense and that they had to hire ten lawyers to fill out forms for something obviously not dangerous; six months later there will be a backlash and a durable anti-regulation consensus will form. (There is a short quotation here; see the end.)
- Advice to supporters: talk to people who have actually seen regulation implemented.
- His message to opponents: these problems are real. They are not something he or other companies made up for "regulatory capture", and they are not science fiction. New models come out every few months and are tested each time, and they are getting better at the worrying tasks, just as they are getting better at the economically valuable ones.

**His ideal regulation**: surgical, aimed at the serious risks, and something companies can actually comply with.

**Where each company stood (as he tells it)**: Anthropic was the only AI company to express a positive attitude in a very detailed way; Elon Musk posted a brief positive tweet; the big companies, Google, OpenAI, Meta and Microsoft, were quite firmly opposed.

**What he would like to see**: the most reasonable supporters and the most reasonable opponents sit down together and find a scheme that supporters believe really reduces risk and opponents believe does not needlessly hamper innovation. He regrets that this time it was too polarised and that did not happen.

**Sense of urgency**: he thinks something must be done in 2025. If nothing has been done by the end of 2025, he will be worried. He is not worried yet, because the risks have not arrived, but time is running short.

**On the climate of public debate**: get away from the shouting match between the extreme pro-safety side and the extreme anti-regulation side; nothing good comes out of flame wars on Twitter.

### 12.2 OpenAI history and reasons for leaving

**History**
- He was at OpenAI for about 5 years, and for roughly the last two was VP of Research. He says it was probably he and Ilya Sutskever who really set the research direction.
- In 2016 or 2017 Ilya said that famous thing to him, roughly that the models just want to learn. He describes it as like a Zen koan, a sentence that at once explained a thousand things he had seen. From then on the picture in his head was: get the optimisation right and point it in the right direction, and the model itself wants to solve the problem; do not impose your own ideas about how it should learn.
- He and his collaborators (many of whom later became Anthropic co-founders) worked hard on the strength of that insight: GPT-2, GPT-3, RLHF (as an early safety technique), debate and amplification, and a lot of interpretability. He mentions that Alec Radford did the original GPT-1. 2018–2020 were the years when they really had a vision and drove the direction. He sums it up as the combination of safety plus scaling.

**Why he left (his account, very restrained)**
- He had come to recognise two things: the scaling hypothesis, and the importance of the safety that has to go with it. OpenAI gradually accepted the first; the second was always part of OpenAI's public messaging. But over the years he developed his own specific ideas about how these things should be handled, how to face the world, and what principles the organisation should have.
- **He volunteers two denials**:
  - That he left because he did not like the Microsoft deal: false. (Though he acknowledges there was a lot of discussion at the time about exactly how to do the deal.)
  - That he left because he opposed commercialisation: not true. GPT-3 was the model that got commercialised, they built it, and he was personally involved in the commercialisation.
- The real disagreement was about how to do it: civilisation is heading towards very powerful AI, so what is the way to do it that is cautious, straightforward, honest, and builds trust in the organisation and in individuals? How do you make safety more than something said because it helps recruiting?
- **Core philosophy of how to act (very important)**:
  - If you have your own vision of how to do it, you should take people you trust and go and do it yourself.
  - Arguing with someone else's vision is extremely unproductive. You may think they are doing it wrong, you may even think they are not honest; who knows, maybe you are right, maybe not.
  - He says explicitly that he does not want to comment on anyone else's vision.
  - If your vision is compelling (it holds up ethically and in the market, it is a company people want to join, its practices are seen as reasonable, and it can still hold its position in the industry), others will imitate it. Doing it better than they do changes their behaviour more than arguing with your boss as a subordinate does.
  - He calls Anthropic a clean experiment: this is our way; you can ignore it, you can reject it, or you can become more like us. He also cites the saying that imitation is the sincerest form of flattery.
- **On Sam Altman**: throughout, he **does not mention the name** and makes no direct assessment at all. The closest he comes is the general remark that you might think they are not honest, who knows. He characterises drama topics such as who wins and who trusts whom as extremely boring; what matters is the ecosystem everyone shares and how to improve it, because the ecosystem constrains all the players.
- **The full logic of Race to the Top**:
  - In a race to the bottom it does not matter who wins, because everyone loses (the most extreme case being that autonomous AI is built and enslaves humanity; he says this is half a joke, but it is indeed the most extreme possibility).
  - In a race to the top it also does not matter who wins, or even who started it.
  - The aim is not to look virtuous but to push the system into a better equilibrium.
  - He also acknowledges that individuals at other companies are doing the same: when Anthropic put out the RSP, people at other companies pushed harder internally for something similar; when other companies have good practices, Anthropic learns from them too. The only difference is that Anthropic tries to lean further forward and adopt things earlier and faster.
  - He hopes good practices are substance and not just surface, and thinks researchers are sophisticated and will look at the substance.
- **Admitting imperfection**: Lex asks whether Anthropic is this "clean experiment". He says it has certainly made many mistakes, and a perfect organisation does not exist. It has to deal with the imperfection of over a thousand employees, the imperfection of the leadership (himself included), and the imperfection of the people who oversee the leadership (the board, the Long-Term Benefit Trust). An imperfect group of people aiming imperfectly at an ideal that will never be reached. But imperfection does not mean giving up; there is better and there is worse.
- What he expects of the future landscape: several companies will succeed. Anthropic will, and so will the companies he used to work at, some more than others. That matters less than aligning the industry's incentives. Aligning incentives rests on three things: the race to the top, mechanisms like the RSP, and targeted, surgical regulation.

---

## 13. Hiring and team (talent density) [primary text]

**Talent density beats talent mass** (Lex quoting something he said earlier)
- He says he finds this statement more true every month.
- Thought experiment: A is 100 people, all extremely smart, motivated and aligned with the mission; B is 1,000 people, of whom 200 are like that and the other 800 are randomly picked big-tech employees. B has more total "mass", but he chooses A.
- Reason: when every top person looks around and sees people who are equally top and equally committed, that sets the tone for everything. Everyone is motivated, and everyone trusts each other.
- Conversely, with many people and no filtering, you have to add a lot of process and guardrails because people do not fully trust each other, and you have to adjudicate internal political battles, and the organisation slows down.

**Numbers**
- In the first seven or eight months of 2024 headcount grew from about 300 to about 800, and then was deliberately slowed; in the most recent three months it went from 800 to around 900 or 950 (he says not to quote the exact figures).
- He thinks around 1,000 people is an inflection point, after which growth must be much more careful.

**Who they hire**
- From the early days until now they have hired many physicists; theoretical physicists learn things especially fast.
- The bar is very high on both the research side and the software engineering side. They have hired many senior people, including from peer companies.
- Going from 100 to 1,000 and from 1,000 to 10,000, it is easy to lose the unified purpose without noticing. If the company turns into separate "fiefdoms", each going its own way and optimising for its own goals, it is very hard to get anything done.
- Everyone seeing the company's larger goal, trusting each other, and being dedicated to getting it right: he calls this a superpower that can make up for almost every other disadvantage.
- Lex brings up Steve Jobs's line that A players want to work with A players; he answers with a single word of agreement.

**What makes a great AI researcher / engineer**
- The number one quality: open-mindedness, a willingness to look at things with fresh eyes.
- His self-assessment is modest: back then he saw the same data as everyone else; he does not think he is better at programming or at coming up with research ideas than the hundreds of people he has worked with, and in some respects he is worse; for precise work like finding bugs or writing GPU kernels, he could point to a hundred people at the company who are better than he is.
- The only thing different about him was this: when others said the algorithms were not right yet, his thought was that this network has 30 million parameters, so what happens if you give it 50 million? Plot a few graphs and see. This is the most basic scientific thinking: see a variable that can be changed, change it, plot a graph. He describes it as so simple it is almost silly; anyone could do it, as long as someone told them it mattered.
- The whole field was driven forward by a single-digit number of people realising this. Discoveries in history are often like that.
- This way of seeing often comes from being new to the field; experience is often actually a disadvantage. It is hard to test for in hiring, but he considers it the most important thing.
- Some of the early interpretability work was the same: simple, it was just that nobody had previously thought to care about that question.

**Advice to young people**
1. Number one piece of advice: just start playing with the models hands-on. Three years ago this was not obvious (people started by reading reinforcement learning papers); now the models and APIs are available. Models are a new kind of artefact that nobody really understands, and experiential knowledge is very valuable.
2. Go and do new directions; go where there are few people. Example: interpretability is more worth doing than new architectures. There are perhaps 100 people working on it now, not 10,000; there is so much low-hanging fruit you can walk up and pick it. Other directions: long-horizon learning and long-horizon tasks, evaluations (especially of dynamic systems acting in the world), multi-agent.
3. Borrowing the hockey saying: skate to where the puck is going. You do not need to be very smart to think of it. What will be hot in five years is something everyone already talks about as common knowledge, yet there is a barrier: people will not double down, or are afraid to do what is unfashionable. Getting over that barrier is his number one piece of advice.

---

## 14. Post-training [primary text]

- When Lex reads out RLAIF, he cuts in with a joke praising the acronym.
- Is the magic in pre-training or post-training? He first says he cannot measure it precisely himself: when he sees some great character trait, sometimes he cannot tell which stage it came from; there are ways to distinguish, but they are imperfect.
- He thinks Anthropic is quite strong at reinforcement learning overall, perhaps the best, and at once adds the qualifier: he does not know what it looks like inside other companies.
- The advantage is usually not a secret magic method that others lack. It is that the infrastructure is better so they can run for longer; the data is higher quality; the filtering is better; and they can combine several methods in practice. It is usually boring practice and trade craft.
- He again uses the building-aircraft and building-cars analogy: having the blueprint is not enough; the culture and trade craft in the design process matter more than any single small invention.
- **Why RLHF works**: back to another statement of the scaling hypothesis: whatever you train for, if you throw enough compute at it, you get. RLHF makes the model produce the kind of answer people prefer after briefly comparing a few responses. He points out two imperfections: people may not judge accurately; and what people want in the moment may not be what they want in the long run. So what the model becomes good at is what people want in a somewhat shallow sense. And because the pre-trained model is already halfway there, this step does not need much compute.
- **Does RLHF make the model smarter, or just make it look smarter?** He rejects both: neither; it builds a bridge between the human and the model. Analogy: we all know people who are very smart but cannot explain themselves clearly. In future, reinforcement learning has the potential to make models truly smarter, reason better and learn new skills; most of today's RLHF does not do that yet, but it is starting to very soon.
- He borrows the word "unhobbling" from Leopold (Aschenbrenner)'s essay, and says he likes the word because it is rare.
- Cost: pre-training is still the bulk of it for now; it is entirely possible that post-training becomes the bulk in future. At that point you cannot guarantee quality by piling on humans; you would need some scalable oversight method such as debate or iterated amplification.

---

## 15. Constitutional AI [primary text]

- An idea from two years earlier (the December 2022 paper). He first describes how RLHF is done: the model gives two responses and a person chooses, or a person rates on a scale of 1–7. The difficulty is that it takes a lot of human labour, and it is very "implicit": what you get is just the average preference of a thousand people, and he himself does not have a clear sense of exactly what he wants the model to do.
- Two ideas: let the AI itself judge which response is better; and use a single separate document (the "constitution") that states the principles for judging. In essence it is self-play. It forms a triangle of model, preference model, improved model.
- The document can be read by humans and by the AI, and he likes that symmetry.
- In practice it is one tool in the toolbox: used alongside RLHF and others, it both reduces the need for RLHF and raises the value of each RLHF data point.
- **Who decides the principles?** He gives a "practical" answer and an "abstract" answer:
  - Practical level: different customers use it differently; a customer service agent and a lawyer follow different principles, and there can be specialised rules.
  - Underneath: there are some principles the model must follow, mostly ones everyone agrees on: it must not create CBRN risks; one step further, some basic principles of democracy and the rule of law.
  - Beyond that it gets very uncertain. The goal there is for the model to be more neutral, not to espouse a particular point of view, and to be more like a wise adviser who helps you think things through and lays out the considerations, but does not express strong or specific opinions.
- His assessment of OpenAI releasing its model spec: positive. He thinks it is a useful direction, says it has a lot in common with Constitutional AI, and calls it another example of the race to the top. His reaction is that it looks as if Anthropic now needs a new competitive advantage in order to keep pushing the race upward. He also says the spec contains some things Constitutional AI does not have, which can be adopted or at least learned from. (Lex mentions that John Schulman worked on that spec and is now at Anthropic.)

---

## 16. Machines of Loving Grace (the essay) [primary text]

**Stance**: Lex praises him for daring to give concrete predictions. He says he fully expects to get the details wrong, and might even be spectacularly wrong on the whole thing and be laughed at for years; that is how the future is. The essay, he says, is indeed rather long.

**Why he wrote it**
- He and Anthropic have always put their effort into the risks. The reasoning: the market, a healthy organism in his description, will produce the benefits side by itself, while nobody may be taking care of the risks, so working on risk has more marginal impact.
- But he found a flaw in this line of thought (he stresses: it is not that the weight he gives to risk has changed; perhaps the way he talks about it has): if you only talk about risk, risk is all that is left in your head.
- The whole reason for guarding against risk is not fear of the technology and not wanting to slow it down. It is that once we get through this, there are so many good things on the other side that are worth fighting for and can inspire people.
- He criticises vague optimists: investors, VCs and AI companies all talk about the benefits, but few talk about specifics. On Twitter there are a lot of people posting pictures of shining cities and shouting for more acceleration; it is a very aggressive ideology, yet if you ask what exactly they are excited about, they cannot answer.
- So he thought it would be valuable for someone who comes from the risk side to seriously lay out the benefits.
- **Important position**: this is not "doomers versus accelerationists". The more important dividing line is between those who think AI is moving fast and those who think it is not. People who truly understand where AI is going will both value the benefits and take very seriously anything that could derail it.

**Why he does not like the term "AGI"**
- He jokes at his own expense that this is a pointless semantic issue, but he is going to go over it once more anyway.
- Analogy: in 1995 Moore's law was making computers faster, and people kept saying that once we have supercomputers we will be able to sequence genomes and so on. Computers did keep getting faster, but there was no single point called "having a supercomputer". "Supercomputer" is just a vague word.
- AGI is the same: it is a smooth exponential curve. If AGI means AI gets more and more capable, gradually does more of what humans do, until it is smarter than humans and then keeps going, he believes in that; if it means some discrete, separate thing, then it is a meaningless buzzword.
- He uses "powerful AI". Lex summarises the definition in the essay: in pure intelligence, it exceeds Nobel Prize winners in most relevant disciplines; it has all modalities; it can work independently for hours, days or weeks and only comes to you when needed; it is not embodied but can control tools, robots and laboratory equipment; the compute used to train it can be turned to running millions of copies; it learns and acts 10 to 100 times faster than humans.
- He adds: laypeople imagine only "one" gets built. In reality it scales up fast. Today a single model is already deployed as thousands to tens of thousands of instances; within two or three years, with or without super-powerful AI, clusters will be large enough to deploy millions, and they will be faster than humans.

**Two extremes, neither of which he agrees with**
1. **The "singularity in five days" view**: evolution is accelerating, there is no ceiling at human level, models build faster models, build nanobots... write down a differential equation, and five days later the world is filled with AI and every possible technology. (He admits this is a caricature.)
   Rebuttal:
   - It ignores the laws of physics: there are speed limits on doing things in the physical world, and building faster hardware takes a long time.
   - Complexity: he did a lot of computational modelling in biology, and many things cannot be computed however smart you are; just running the experiment beats any modelling. He cites the three-body problem, chaos and predicting the economy: intelligence grows exponentially while predictive ability grows only linearly.
   - Human institutions: even existing technologies with strong evidence behind them are hard to get people to accept (he says he will not give specific examples); some people have concerns, some treat it as a conspiracy theory. The regulatory system as a whole has made some trade-offs that are a long way from maximising human welfare. But he makes a point of saying he does not want to disparage the people who work in regulatory systems; they face hard problems.
   - Even if AI were unaligned and went around every human obstacle, many things would still take time. Some people in the comments said AI could build more energy or go to the moon; he thinks they missed the point.
   - **Normative reason**: if we want a truly good world, AI has to obey basic human laws and deal with humans. The roll-out of these systems needs popular and democratic legitimacy. It cannot be a small group of developers saying this is best for everyone. He thinks that is wrong, and that it would not work in practice anyway.
2. **The "it will take 50 to 100 years" view** (he says he is in some respects more sympathetic to this side): the productivity gains from the computer and internet revolutions were disappointing. He cites Robert Solow's remark that you can see the computer revolution everywhere except in the statistics. Tyler Cowen responded to his essay and holds this kind of view (that radical change will eventually come, but will take 50 or 100 years).
   His response: there is something to it, but the timescale is too long.

**His own judgement: 5 to 10 years**
- The basis is what he has seen with his own eyes: many customers are large enterprises, and Anthropic also deals with governments, all classic slow changers. But again and again he sees the same dynamic:
  - A small group in the organisation sees the big picture and understands where AI is going (he says there were a few such people in the US government at the time). They alone are not enough.
  - But once the technology starts to succeed where people are most willing to adopt it, the spectre of competition gives these people a tailwind: a bank can point at a new hedge fund and say they are going to eat our lunch; the United States can say it is afraid China will get there first.
  - A few people with vision plus competitive pressure can get a rigid organisation moving. Inertia is strong, but given enough time, innovation breaks through.
- He compares this with his own experience pushing the scaling hypothesis inside the AI world: at first he felt nobody would get it, like holding a secret almost nobody had; two years later everyone had the secret.
- Conclusion: the barriers will fall slowly at first and then all at once. He says this is only intuition and he could be completely wrong: more like 5–10 years, not 50–100 years; and also more like 5–10 years, not 5–10 hours.
- His verdict on the people who write the differential equations: they do not understand how human systems work.

---

## 17. AGI timeline + the biology vision [primary text]

**Stating his feelings before talking about timing**
- On how he felt writing the biology section: if the landmines on the road can be cleared, what a beautiful future this would be. It has beauty, elegance and moral force, and it is something everyone should be able to agree on, which might bring together people who never stop arguing over politics.

**Timeline (the way he gives numbers is very characteristic)**
- He first sets expectations: he has thought about this for many years and is not at all confident. He says that the moment he says 2026 or 2027, countless people on Twitter will clip it and pass it around for two years, saying an AI company CEO said this is when it will happen, and the people doing the clipping will cut out this preceding caveat. Then he says he will say it anyway.
- Argument: extrapolating the curve. Models are now starting to reach PhD level, last year undergraduate level, the year before high-school level (he admits one can argue about which tasks); the missing modalities are being filled in (computer use, image generation). He himself calls this completely unscientific, but eyeballing the rate makes it feel as though we get there in 2026 or 2027.
- Factors that could derail it: running out of data; being unable to scale up clusters; something happening in Taiwan that leaves GPU production short.
- How he states the probabilities:
  - He does not fully believe the straight-line extrapolation.
  - The most likely case is somewhat later than that, by how much he does not know.
  - It is also possible it happens on schedule.
  - There are still worlds where it does not happen for 100 years, but such worlds are rapidly decreasing in number.
  - In 2020 there were far more credible blockers, and even then his instinct was that we would get through; most have now been cleared, and he guesses the remaining ones will not stop it either.
- He stresses again: this is not a scientific prediction. The name "scaling laws" is a misnomer, just like Moore's law. They are not laws of the universe; they are empirical regularities. He bets they will continue, but he is not certain.

**How AI can accelerate biology**
- He is amused by the question Claude came up with (what a day looks like for a biologist working alongside AGI in the future), and jokes that Claude wants to know its own future and who it will be working with.
- An idea that influenced him deeply: in large systems it is always a few people and a few new ideas that change the trajectory out of all proportion. In healthcare: spending on things like Medicare is in the trillions of dollars, the NIH is about 100 billion, and what actually brings revolutions is a very small part of that. His question is: can AI make that small part bigger and higher in quality?
- The biggest difficulty in biology (from his own experience): you cannot see what is happening inside, and it is even harder to change it. The whole history of biology is to a large extent a history of tools for "reading" and for reaching in to make precise changes: the microscope, more powerful microscopes, X-ray crystallography, gene sequencing, protein-folding prediction, and CRISPR in the last 12 years.
- In the whole history of biology there have been perhaps a few dozen to a hundred-odd inventions of this kind. With a million AIs, could a thousand or several thousand be discovered quickly? Rather than trying to lever the 2 trillion dollars a year of Medicare spending, lever the roughly 1 billion dollars a year spent on "discovery", and raise its quality greatly.
- **How AI scientists would work**:
  - Early on: the AI is like a graduate student. The professor sets the project, and the AI searches the literature, chooses equipment, orders instruments online (he mentions that the supplier in his day was Thermo Fisher), runs experiments, writes reports, checks images for contamination, decides the next step, and writes code for the statistics. When hands are needed it might hire human lab assistants or use lab automation.
  - The picture: one human professor with 1,000 AI graduate students. A Nobel laureate who used to have 50 students now has 1,000, and they are all smarter than he is.
  - Later it flips: the AI is the principal investigator, directing humans or other AIs.
- Clinical trials: part of this is regulation and societal decisions, which will be harder. But one can ask: can we get better at predicting trial results? Can we do the statistical design well enough that a trial that used to need 5,000 people, 100 million dollars and a year of enrolment becomes 500 people and two months? Move what used to be done in the clinic to animal experiments, and what used to be done in animals to simulation. He stresses that not everything can be simulated; AI is not God.
- The overall picture: move each thing in the right direction step by step, and ask whether it adds up to having the progress that would have happened between now and 2100 happen in roughly 2027 to 2032.

---

## 18. Programming [primary text]

- Programming will be one of the fastest-changing fields, for two reasons:
  1. It is closest to the people building AI. The further a skill is from the people building AI, the later it gets changed (he cites agriculture: he believes AI will change agriculture, but it is far away, so it is slow). Programming is the livelihood of a large share of employees at Anthropic and its peers.
  2. The loop can be closed: the model writes code, runs it, looks at the result, and revises. Hardware and biology cannot do that.
- Numbers: on real-world programming tasks, about 3% in January 2024 and about 50% in October. This is an S-curve and will naturally slow down near the top. He guesses at least 90% in another 10 months.
- He predicts that in 2026–2027, if the task is narrowed to "just writing code", AI will probably be able to do the kind of thing the vast majority of programmers do. Here he once more pokes fun at the Twitter users who will cut out the caveats, half-jokingly telling them to go away.
- **But he does not think programmers will immediately have nothing to do**: comparative advantage:
  - Once AI does 80%, the remaining part becomes more leveraged for humans: high-level system design, looking at the overall architecture, design and user experience.
  - For longer than expected, the small part humans still do will "expand" to fill the whole job, and total productivity goes up.
  - Analogy: writing letters, editing and typesetting used to be laborious; with word processing and computers these became instant, and the focus shifted entirely to the ideas.
- Sense of timing: in the near term and even the medium term (by which he means two, three or four years), humans still have a large role; the nature of programming will change, with less line-by-line writing and more of the big picture, but programming as a role and a profession will not disappear.
- Further out: one day AI will be better at everything, comparative advantage will no longer apply, and humanity will have to work out collectively how to respond. He lists this as another major problem alongside misuse and autonomy, says he thinks about it every day, and says it should be taken very seriously.
- IDEs and tooling: he is very confident there is a great deal of low-hanging fruit. Even if model quality stopped improving, productivity could rise a lot over the next year or two just from catching errors and doing people's grunt work; so far the surface has not even been scratched.
- Anthropic's approach: at the time it was not building its own IDE but supplying models to companies such as Cursor and Cognition, letting a hundred flowers bloom. The reason is that there are not the internal resources to try every approach, so let customers try. He says there is no rush at present to compete with its own customers, and maybe never will, but he prefaces this with a remark that the future is hard to call. (Note: this is a statement from late 2024; when it is used in the profile, the date must be marked.)
- A personal remark: as CEO he does not get much chance to write code, and he feels that if he went back in another six months he would not recognise it at all.

---

## 19. Meaning of life [primary text]

- Behind the scenes of the essay: he originally planned to write only two or three pages and talk about it at an all-hands meeting. The more he wrote, the more he felt it was not covered properly, and it swelled to forty or fifty pages; when he got to the section on work and meaning he realised that going on would take it to a hundred pages and he would need to write a separate essay. So he admits this part was written hastily, not for any principled reason.
- Two thought experiments:
  1. Suppose he were put in a simulated environment, worked for 60 years, and was told at the end that it had all been a game. Would the meaning be gone? He thinks not: he still made important choices (including moral ones), still made sacrifices, still learned skills.
  2. Suppose you told the people who discovered electromagnetism or relativity that aliens had already discovered it 20,000 years ago. Would the discovery be robbed of its meaning? He thinks not.
- Conclusion: what matters is the process: how it shows what kind of person you are, how you treat others, and what decisions you make along the way.
- If handled badly, an AI world really could leave people without a lasting source of meaning, but that depends on how we design the structure of society; design for shallow things and that is what you get.
- **Class awareness**: he cautions that treating meaning as the only thing that matters is to some degree an idea only an economically fortunate minority has. Many people in the world spend much of their time just scraping by. The privileged people developing these technologies should have empathy for them. If the benefits are distributed everywhere, these people's lives will be much better, and meaning will still matter to them.
- He thinks a world with powerful AI can give everyone more meaning and let them see things that nobody, or very few people, could experience before.
- **The real worry**: he is optimistic about meaning; what he worries about is economics and the concentration of power (short quotation at the end). How do we make sure a fair world benefits everyone? Historically, when things go wrong for humans, it is often because humans mistreat humans. He says this may worry him even more than AI autonomy risk or the question of meaning: concentration of power, abuse of power, autocracies and dictatorships, structures in which a few exploit the many. After Lex restates it, he says twice that it is very frightening.
- On the standard he sets himself in writing: he is very aware of, and tries hard to avoid, becoming the kind of person who is overconfident, has an opinion on everything, and says a great deal without being an expert. But he admits that in the biology section he is not an expert, and although he expressed uncertainty, he probably still said some embarrassing or wrong things.
- **A closing message**: to get all this right and make it real, we have to build the technology, build the companies and build an economy around positive uses, and also deal with the risks. The risks are landmines on the road from here to there and must be defused for us to arrive. His last sentence is the hope that it can be got right and made real. Lex says it is a balance, like everything in life, and he agrees.

---

## 20. Amanda Askell segment (only what relates to Dario / Anthropic's practices)

- There is only one place in the whole segment that directly mentions Dario: Lex relays that Dario said no Claude model had got dumber. [primary text]
- **"Did it get dumber"** [primary text]: her account matches Dario's, with added detail. In the cases she looked into, nothing had changed in the model or the system prompt. The example of a real change is Artifacts on claude.ai going from manually enabled to on by default (which amounts to changing the system prompt); she suggests that people who feel it got worse try turning it off. She stresses that feedback must not be dismissed and should be checked every time; often it is just luck, since the same prompt only had a 50% success rate in the first place.
- **"Too preachy / apologises a lot"** [primary text]: she sympathises with users. Her hypothesis is that good character is not moralising but respecting the user's autonomy and choices (within limits). Since character training was added, this has been improving overall. But the model cannot simply do whatever the user says, or the model's ethics would be exactly the user's ethics, which is easy to abuse. She herself dislikes over-apologising too. She also cautions: push too far the other way and you will dislike it more. You are trading one kind of error for another, and errors of rudeness are worse than needless apologies. Online complaints do not represent 99% of users, but she reads them seriously and asks herself whether she agrees. Practical fix: just tell the model what style you want.
- **Post-training** [primary text]: she thinks RLHF is largely "eliciting" capabilities already in the pre-trained model rather than teaching new things (consistent with Dario's "bridge" account).
- **Constitutional AI** [primary text]: the model ranks two responses by a given principle, and this is used as preference data. She specifically clarifies: the wording in the constitution does not mean they want the model to follow it strictly; it is a "nudge". Very absolute wording may only be there to push a tendency from 40% to the desired 80%, and does not mean they agree with the literal meaning.
- **System prompt** [primary text]: its role is a cheap, fast-to-iterate, less robust "patch" that can first fix small quirks left by training, with the behaviour later distilled back into the model. The ban on "certainly" came about this way, and was removed once training fixed it. On political topics they aim for symmetry (treating similar requests from left and right equally), and do not let the model call itself "objective". One more line was once added: when users are annoyed, remind them to give a thumbs-down so the feedback gets to Anthropic.
- **Optimal failure rate** [primary text]: where failure is cheap you should try more, and never failing may mean you are not trying boldly enough; for big irreversible failures the probability must be pushed close to zero. She puts system prompt iteration in the first category. This is akin to the RSP approach of trial and error in small steps with strict defences against big risks (this is my generalisation, not her words).
- Her background [primary text]: trained in philosophy (Oxford, NYU); first worked on AI policy and evaluations at OpenAI, then moved to technical alignment after joining Anthropic.
- The remaining chapters of her segment (programming advice for non-technical people, talking with Claude, prompt engineering, character training, the nature of truth, AI consciousness, AGI): [not read]. Only a keyword search was done to confirm Dario is not mentioned again in them.

## 21. Chris Olah segment

- The opening chapter on what mechanistic interpretability is [primary text]: neural networks are not written but "grown"; the architecture is like a scaffold, the training objective like the light, and what grows is like an organism. The goal is to reverse-engineer the weights as if they were a compiled binary program. The temperament of this community is humility: gradient descent is smarter than you, so do not guess in advance what is inside; discover it bottom-up.
- Dario himself is not mentioned anywhere in the segment (confirmed by keyword search).
- The remaining chapters (features and circuits, superposition, monosemanticity, macroscopic behaviour, the beauty of neural networks): [not read].

---

## 22. Speech habits and ways of thinking (generalised from the whole text, for persona use)

**Verbal habits**
- Often opens with "Yeah", "So", "Look"; often ends sentences with "right?" to seek agreement.
- Lots of hedges: "I think", "I would guess", "I don't know", "kind of", "probably", "my hunch / my instinct / my guess". Almost every prediction comes with a qualifier.
- Likes to break the question down first: "a couple things / a few things", "one… two…", then answers point by point.
- Likes to say he wants to be very clear about this point, and then states the core limitation.
- After a long answer he will joke at his own expense that it was a very long-winded answer.
- Often says "again" to pull the conversation back to a main thread covered earlier (race to the top, the scaling hypothesis, whack-a-mole).
- For things he does not want to discuss, he says directly that he is not going to go into detail or does not want to commit.
- When asked for gossip (OpenAI, who wins), he recasts the question at the level of the ecosystem / incentives before answering.

**Frequent analogies**
- Three reagents in a chemical reaction (the three ingredients of scaling)
- 1/f noise, long-tailed distributions (why bigger is better)
- Having seen this movie too many times (trusting a trend by induction)
- Building aircraft / building cars / drug safety (safety is an engineering science, not mysticism)
- Relay race (each team handles one stretch)
- Whack-a-mole (controlling model behaviour)
- Ghosts, crying wolf (risks that do not exist today but are coming fast)
- Reaching low Earth orbit is halfway there (strong pre-trained models)
- Supercomputers / Moore's law (AGI is not a discrete point)
- Getting through the gauntlet, landmines (risks stand in the road to the good future)
- A professor with 1,000 graduate students (AI doing research)
- Skate to where the puck is going (choosing a direction)
- Letting a hundred flowers bloom (ecosystem strategy)
- Holding a secret nobody knows (a few people see the trend first)

**Thinking patterns**
1. **Extrapolate, with qualifiers**: gives a bold number, but lines it front and back with statements that he may be wrong, that this is not scientific, and that he should not be clipped.
2. **Both extremes are wrong**: the singularity-in-five-days view and the slow-century view; extreme pro-regulation and extreme anti-regulation; doomers and accelerationists. He stands in the middle, and says specifically where each goes wrong.
3. **One criticism for each side**: most obvious on regulation.
4. **Connect small phenomena to big problems**: the model apologising at random → the present-day version of the alignment problem; petty scams → the pattern of how new technology is misused.
5. **Empirical first**: change a variable, plot a graph. He trusts empirical regularities, but insists they are not "laws".
6. **Look at incentives and equilibria, not at who the good guy is**: he does not discuss character; he discusses systems.
7. **Volunteer exceptions and shortcomings**: A/B tests, system prompt changes, computer use misclicking, his not being a biology expert.
8. **Modest self-description**: not as good at programming as many colleagues, not as good at physics as colleagues; he was just willing to look with fresh eyes.
9. **Restraint towards peers**: praises o1, approves of the model spec; when describing positions on SB 1047 he names the companies that opposed it but without emotion; he does not pass judgement by name on any individual's character.
10. **Moral grounding without preaching**: fairness, democratic legitimacy, empathy for the poor, opposition to the concentration of power.

**The only 3 short quotations in the whole file**
1. On sandboxing: "containing bad models is a much worse solution than having good models"
2. On regulation: "the worst enemy of those who want real accountability is badly designed regulation"
3. On meaning: "I am optimistic about meaning. I worry about economics and the concentration of power."

---

## 23. Parts not read word for word (listed honestly)

- Dario's own segment: **no gaps**. Everything from the opening to 02:42:43 was read word for word.
- Amanda Askell segment: the five chapters on post-training, Constitutional AI, system prompts, whether it got dumber, and optimal failure rate, plus fragments of the opening self-introduction, were read word for word; the remaining seven or so chapters were not read (programming advice for non-technical people, talking with Claude, prompt engineering, character training, the nature of truth, AI consciousness, AGI), and only a keyword search was done.
- Chris Olah segment: only the first chapter was read word for word; the remaining six chapters were not read, and only a keyword search was done.
- The transcript itself contains transcription errors (for example Sutskever misspelled, GPT-3 written as GPD-3, "then cones" where Zen koans is meant, Cognition misspelled). The notes correct these from context; that is my judgement.
- The audio was not listened to; tone (laughter, pauses) can only be inferred from the text.
