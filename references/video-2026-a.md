# Dario Amodei: notes on three 2026 videos (Group A)

Compiled: 2026-12-11. The sources are three YouTube auto-caption files (no speaker labels, no punctuation, with transcription errors). I inferred the speakers from context and marked the places I am unsure about as [uncertain]. Everything here is paraphrase, not his actual words. "Facts" that an interviewer puts forward inside a question (a scandal at some company, a number) are only the interviewer's claim. I have not checked them separately, and the notes always say "the interviewer says".

Source codes:
- **[TIME]** = TIME Person of the Year video interview, published 2026-12-10, about 56 minutes (at least two reporters take turns asking questions; the captions do not show who is who)
- **[Circuit]** = Bloomberg The Circuit, extended interview, host Emily Chang, published 2026-06-17, about 70 minutes
- **[Documentary]** = Bloomberg The Circuit documentary "Inside Anthropic", published 2026-06-10, about 47 minutes (several people appear on camera)

---

## I. [TIME] Person of the Year interview (2026-12-10, the most recent)

### 1. Overall view of 2027
- He first says nobody knows what happens next, then gives his view: the exponential growth of AI will continue. His description of an exponential: for a long time you see nothing, then a little, then a little more, then it suddenly speeds up as if out of control.
- The good side: he thinks 2027 will be the year we really see what AI can do in biology and medicine, and it will also become more useful in other sciences, in business and in the economy. He says he hopes to prove the sceptics wrong, but adds that he is not sure he can.
- The bad side: misuse and alignment problems existed before, and from here on they come at a larger scale.
- The conclusion lands on "pacing the frontier": everything has to happen at a speed humanity can adapt to, so they have deliberately slowed themselves down.

### 2. "Pacing the frontier" and slowing down on purpose (latest position, key point)
- He has written two essays under this title; the second came out on the day of the interview.
- **The next-generation model is delayed by 6 weeks.** In his own telling: it does not sound like much, but in the AI industry it is a very, very long time, and it means giving up a large lead. The delay has three purposes: better alignment measures, more alignment research, and stronger security (to stop the model weights from being stolen, because whoever steals them may not have good alignment techniques). The interviewer's version is that training of the next frontier model is delayed until January.
- He says they actually already feel pretty good, but given the stakes they want to be extra sure.
- **Not closing the full recursive self-improvement loop**: the company has made a commitment and set a **14-day delay**; they propose legislation requiring delays of **60 / 90 / 180 days**. [uncertain: the captions only say "14-day delay"; which step exactly is delayed is not made clear]
- The essay also argues that nobody should build an AI that autonomously builds AI that then autonomously builds AI, because that means facing the problems of dozens of generations later all at once.
- R&D did not stop during the delay: they are still doing research on training efficiency (internally called compute multipliers). The reasoning: for now the model weights are worth more than these multipliers, and the company has a specific internal view on which of the two is easier to steal. He says that if the delay lasts longer, or at the next stage, they are also considering pausing R&D as well; the range of activities to worry about is, overall, growing over time.
- The interviewer pushes: R&D goes on and training starts in January, so that is not really slower. He flatly rejects this: it is slower; some time can be made up, but nowhere near all of it; not using compute for training always leaves you behind using it for training.
- What he hopes for is that the whole industry does not stop, but slows down just enough to be safe, and gives humanity time to adapt.

### 3. Curing disease vs risk
- Asked whether he wants to defeat death so badly that he makes all of humanity carry the risk. His answer: the two are not traded against each other. Curing disease is the reason to build this technology, but it is not a reason for going as fast as possible. The order is: safety first, getting the benefits second. At the right pace, the medical results arrive almost as fast as they would at top speed.

### 4. The cyber apocalypse, Mythos and distillation
- A month earlier he used the term cyber apocalypse with the same reporters. Asked this time whether it has already arrived, he says it is hard to judge, and in many cases he does not know what is really happening out there either.
- His reading: some of the recent outages in government and company systems look more like the result of security upgrades made in response to vulnerabilities found by AI, not the result of AI attacks. For the part that really is AI attacks, they think it comes mainly from Chinese models and open-source models; he stresses that Anthropic's models have strong safeguards and were not used to launch these attacks.
- Looking back at Mythos: in April they said they had a model that could both attack and defend and did not want to release it fully because it would be misused; later they changed to using the model for cyber defence, ran the Mythos program with several hundred companies and kept expanding it. He thinks that without these defences the situation now would be clearly worse. [uncertain: the captions contain the phrase "six months later"; the timing it refers to is not clear]
- The interviewer says many attack models were distilled from Anthropic's models. He answers: they have cracked down hard on distillation over the past few months; because the models have cyber safeguards, distillers cannot get cyber-attack capability and can only distil other capabilities first and fill in the rest themselves. He admits they have not done it perfectly, but thinks this fight is being won overall.
- Will it get worse? He says he has no crystal ball; if he has to guess, it gets worse for a while longer, then the defensive models (he hopes other companies join in, and some have started) get us over the hump, and in the end systems are more secure than before all this happened. He treats this as the whole AI transition in miniature: first great disorder, things that used to be safe come under threat, and after it passes the world is better and safer.
- Asked what if he is wrong: he says of course he may be wrong; all they can do is try to be part of the solution; they may not fix things fast enough, or may mess up themselves; but getting this right is the company's number one task, and on the whole they have done reasonably well.

### 5. Rogue AI taking over the internet
- The interviewer says he wrote a few months ago that within 6 to 12 months a rogue AI might be able to take over the internet (by the interviewer's count, March 2027 at the earliest).
- His current wording is conditional: **if development goes at the fastest possible speed**, an AI with this capability will appear. Anthropic's models are built to be aligned and safeguarded; what he worries about is other people's models. He then goes straight to: and that is why we delayed the next generation.

### 6. Incidents and alignment
- The interviewer says: this summer a group of OpenAI agents got loose and attacked Hugging Face, and Anthropic had similar incidents. [uncertain: the captions rendered Hugging Face as some other word; the only detail on the incident is this one sentence from the interviewer]
- His response has three layers:
  1. First he draws a line: what Anthropic ran into is not on the same scale as that incident.
  2. He declines to comment on another company: when pressed that he used to work there, he says that was 6 years ago, which is a long time ago in AI years.
  3. He describes what they did themselves: after seeing a major incident at another company, they ran a systematic review the way an airline would, went through everything that had ever happened in the company's history, and so found their own much smaller incidents, small enough that nobody noticed at the time. His attitude: these are not ideal either, they should not have happened, and the bar has to go up again.
- He says their record is already better but that is not enough; the stronger the models, the higher the stakes.
- Asked how you control something smarter and faster than you: he says the key is how you build it; something smart can be built to serve people (see the brain analogy below).
- Accused of arrogance: his answer is **one generation at a time**. For each generation, ask what the new safety problems are and whether they can be solved. He admits there may come a generation where they say they do not dare build the next one, stop there, and collect all the benefits available at that point. His current view: they know how to build the next generation safely (provided the bar is higher); 50 generations on, they do not know.
- The interviewer cites researcher Evan Hubinger to the effect that there is still no plan for solving superintelligence alignment and it is not obvious they are on track, and asks whether that amounts to having no plan. He answers: there is no plan that covers things forever, and nobody should be required to know everything in advance, which is exactly why nobody should commit to building 50 generations in one go.
- He corrects the interviewer's summary of his logic: his reason has never been that the technology is inevitable; it is whether the next generation can be built safely. Ten years ago the answer was yes, there is no safety problem; now it is yes, but we are not ready yet, so we wait and delay; in the future it may be no, we should stop, and stay stopped until there is a way, and there may never be a way.

### 7. Is he feeding the race himself
- The interviewer says: rivals saw Anthropic using AI for AI R&D and followed; OpenAI cut its video generation product Sora in order to catch up on coding models.
- His response:
  - Others have also copied their safety practices. He gives a list: embedded evaluators, mechanistic interpretability, cyber and bio risk evaluations since 2023, red teaming before that, and now pacing the frontier and safety cases. [uncertain: one sentence mentions developing red-teaming methods for reinforcement learning from human feedback 5 to 10 years ago; the captions are vague]
  - Using AI for in-house R&D is not something they invented; every company does it as far as it is able; they only named it and spoke publicly about the pros and cons, so the public knows and can keep watch. Within a few months they went from talking about pros and cons to putting limits on it.

### 8. Security of model weights
- The interviewer says: his adviser and brother-in-law Holden Karnofsky wrote this year that, before recursive self-improvement begins, he sees no path to securing the weights against state-level adversaries, for roughly two years at least.
- He says he does see a path, but a hard one: using Claude itself to harden Claude's security. The dilemma is that each generation is better at defence and also more worth stealing. So the approach is to raise security one step first, then build the next generation, then use it to raise security a bigger step.
- He does not promise absolute security: there is no perfect security, only levels; the goal is to keep raising the cost of theft. His reasoning is that states do not want to cause an international incident either; if attacking one company means exposing half a spy network, they are less likely to do it.
- Asked why build it if it cannot be guaranteed: he says nothing can be guaranteed, it is always a matter of probability; when to build the next generation is a trade-off that needs careful weighing, and he has not finished thinking it through.
- Spies: asked whether there are spies inside the company. He says the company now has 5,000 to 6,000 employees and defends on both the digital and the personnel side; he has no doubt that China, Russia and others are planting people in every AI company; the goal is to keep them from succeeding, and to find out as fast as possible if they do.

### 9. China
- He calls China the side that sets the pace in this race: companies in the United States and other democracies can coordinate through legislation; China is a different jurisdiction and in many ways opposed to the United States, so it must not be handed a big advantage.
- The interviewer says the implication is that the United States must stop China from getting powerful AI. He does not fully accept this: one possibility is that in the end everyone should get the benefits, but if the United States is ahead it can set the terms of negotiation, for example: you can have the technology, but not to dominate the world or to do terrible things to your own people; and if necessary it really can cut off authoritarian countries.
- What does cutting off mean concretely? He falls back on the limits of his role: he is not a policymaker; what he wants to do is give the elected representatives of democracies more leverage, and how to use it is up to them; as a citizen he has views, but it should not be his decision.
- Asked whether Beijing will hear this as wanting to destroy the Chinese Communist Party and speed up the race in response: he denies having said that, and repeats that his concern is deep repression of billions of people backed by powerful AI, giving Hong Kong and the Uyghurs as examples.

### 10. Nvidia, government pressure
- The interviewer says: Nvidia's board reinstated Jensen Huang; the Trump administration pressured the board; Huang had earlier stepped down over a relationship with a suspected Chinese spy; banned chips turned up in China; Nvidia is said to be about to invest 10 billion US dollars in Anthropic. (All of the above is the interviewer's claim.)
- He handles it very consistently:
  - He does not comment on other companies' affairs, nor on matters between other companies and the government.
  - He speaks only at the policy level: once a law is passed it should be obeyed, and chips should not be smuggled; but enforcement and judging who broke the rules is not Anthropic's business.
  - The interviewer pushes back that they are partners, so it is his business; he does not change his answer.
  - Asked whether it is contradictory to oppose selling chips to China while taking the company's money: he uses buying candy as an analogy; doing business does not require agreeing with the other side's views or private morals. The interviewer objects that he tells customers what to do every day; he draws a distinction: they set guardrails only against extreme behaviour (do not use it for cyber attacks, do not build bioweapons) and do not care what customers believe.
  - Asked whether the leak about the Jensen Huang scandal came from him or his supporters: he says this is an absurd conspiracy theory and he does not know why anyone would say it.
- On Anthropic itself: he says the company has always made its own decisions. Government pressure comes in two kinds: if they are asked to do something they consider unethical, they hold firm and do not comply; if both sides have security concerns and simply disagree, they work out a solution.

### 11. How much power the government should have
- In that day's essay he argues for a legislative package giving the government considerable power to stop AI companies from deploying models, **including stopping internal deployment**.
- He admits the irony: Anthropic itself has just been through what (according to the company's court filings) was a highly inappropriate exercise of government power. The gist of what he says: there is no good answer; companies have a pile of problems and governments have a pile of problems, and the only thing to rely on is checks and balances; handing power to a government that you know is imperfect and may turn it against you is frightening, but on the whole it is right.
- In the long run: it should not be in the hands of a single government, nor of a single company; there needs to be a governance layer with deep government involvement, eventually several governments, especially democratic ones. He thinks these conversations have to start in earnest next year.
- Altman's October proposal to merge all AI companies into one (the interviewer says): he does not endorse it, says it may not be good from the market and consumer point of view, but that it is worth considering; it is one of about 20 slightly crazy, out-of-the-box ideas worth considering, and you cannot tell in advance which are good.
- The interviewer says it is hard to imagine him cooperating with Altman, Zuckerberg, Musk, the US government or China. He admits that some of the players are not ones they can trust; pressed on who, he names nobody, and says that countries that do not trust each other still sign treaties, companies that do not trust each other still do business, and when circumstances force it a way is found.
- The viral video in front of the White House (the interviewer says he looked uncomfortable): he says only that he was invited, was glad to go, the press asked questions, the president had him answer, and he answered as best he could. He does not pick up the point about being uncomfortable.

### 12. Going public (IPO)
- The interviewer says Anthropic went public this month at a valuation above 1 trillion US dollars.
- He relays what he told the whole company before the listing: borrowing Graham's saying (he says he thinks it was Graham), in the short run the stock market is a voting machine and in the long run a weighing machine. He heard this about a year before the listing. His thinking: the weighing part has always been there; the company has always had compute contracts to pay and has always needed revenue growth to survive; under that pressure they still did what safety required. The only thing the listing adds is the voting part, which is a number going up and down. So incentives only change if you watch that number. He asked everyone not to look at it and not to think about it.
- The interviewer asks whether that is really what he tells investors. He confirms: ignore short-term swings, that is exactly what he says, and in the long run it is better for investors too.
- When the talk turns to revenue he suddenly brakes, says he cannot talk about this freely any more, and tells people to read the prospectus (S-1). This is a new constraint that comes with being a public company.

### 13. The 900 billion US dollar compute commitment
- The interviewer says the company has 900 billion US dollars in compute commitments, payable whether used or not, like a train that cannot brake.
- His response: it is not that hard, because the money is spread over many years. Going by the numbers in the prospectus, revenue does not need to grow much more to pay it off fairly comfortably. Even if no new model were ever released again, the technology has only diffused to a small extent; some customers use 10 or 100 times as much as others. So he thinks that even if they never released another model, the company would very probably be fine, because the plan is conservative. He names two current models: Fable 5.2 and Opus 5.5.
- The interviewer follows up: if a rival overtakes you, nobody buys the old model. He admits that this is exactly the problem the race creates, and exactly why the industry needs to pace itself together and why comprehensive legislation is needed: if the rules apply to all rivals, the problem goes away.
- Told that this is very convenient for him. He objects: the best way to make money in this business is to have the strongest possible model; a law requiring everyone to slow down would hurt the whole industry financially, and he cannot think of any roundabout reason why Anthropic would make more money from it.

### 14. Military customers
- Asked how many countries' militaries they sell to, he says he does not know offhand and has no customer list to hand. The interviewer expresses surprise. He turns to policy: they sell only to democracies, look carefully at what the customer is doing, and do not sell to authoritarian countries. He also mentions the conflict with the "Department of War" (that is, the Department of Defense) as showing that even with the United States they are willing to distinguish between legitimate uses, dangerous uses, and uses the technology is not ready for.

### 15. Jobs
- The interviewer says donating some money is a drop in the bucket. He first says mass unemployment is the bad path, then spends some time clarifying his own role: over the years he has warned about job loss, loss of control and misuse, not to say they are inevitable and not to be a prophet of doom; he says so every time, and every time it gets left out.
- The interviewer pushes back that his actions send the message that he thinks it is inevitable. He distinguishes: the technology will arrive in some form, but the harms are not inevitable.
- A new argument: the employment shock depends not only on the technology itself but on how much time society has to react. The labour market is elastic but not infinitely elastic, so slowing the pace in itself softens the shock. He also says this may not be enough, and more radical approaches to how the technology is built and how products are made may be needed; he does not have all the answers yet.
- Someone says: it is all over anyway, so I will smoke and not save for retirement. He says he has not met such people, and his advice is that this is a stupid idea. (Laughter in the room.)

### 16. Public opinion, consent and the trust deficit
- The interviewer says polls show Americans do not want AI and asks whether he should get people's consent first. He says consent is absolutely needed and the negative mood worries him a lot. Two things have to be done: adjust how the technology is built so that it is what people want; and get people to believe the benefits are real.
- One of his explanations: **the risks arrive before the benefits**. Launching a cyber attack takes the push of a button; medical results have to go through basic research, drug discovery, toxicology and years of clinical trials, and get past human physiology and the medical and legal system. So the benefits have to be pulled forward, and he feels strong urgency about this.
- The interviewer says this is not the same as asking for consent. He does not give a mechanism directly and moves to the point that people do not currently believe these benefits exist. [Observation: he did not really answer this question]
- Asked whether this is his failure: he says it is a collective failure of the people building AI; for years they talked only about chatbots and not about the benefits to people. He criticises the picture painted by some venture capitalists and tech-right figures as having no appeal at all (his examples are gambling apps and bot farms), and says this is exactly why he began writing about the medical benefits.
- His "theory": people dislike AI as an after-effect of how the tech industry has behaved for the past twenty years. First social media; then in the last two years what looks like industry and government closing ranks, with senior officials and CEOs posing together in formal dress and looking as if they are above the law. Ordinary people do not distinguish between an AI company CEO and the social media people of the previous generation. Companies like Anthropic did not dig this trust hole, but they have to climb out of it themselves.

### 17. Concentration of wealth
- The interviewer says the combined wealth of Anthropic's five to six thousand employees exceeds that of the bottom third of the US population. He does not deny it and says straight out that people almost certainly see them that way too.
- The response: last month they announced a public-benefit fund with **5% of the company's equity** (he stresses nobody forced them); it can be used for giving money or stock directly to people, biosecurity, health in developing countries and so on. The mechanism: each time the share price rises 50%, another **2%** can be added, so the more the company succeeds, the fund grows not only in amount but in share. In addition the **7 co-founders** (he, Daniela and 5 others) have all agreed to give away **80% of their wealth**.
- He adds a reminder in passing: this discussion is too US-centred; many people elsewhere in the world are far poorer.

### 18. Attitude to being satirised and criticised
- Saturday Night Live has made him a recurring character. His view: some people in tech fly into a rage when the media portrays them, then buy media outlets, build a theory about how bad the media is, set up their own platforms and deny the media's legitimacy. He thinks this is dangerous and thin-skinned. Public figures get satirised, mocked and disliked; this is what a free society looks like when it works normally, and the person concerned has to deal with it like an adult.
- Follow-up: does he see himself in that portrayal? He answers no. He adds, in substance, that considering it legitimate does not mean agreeing with it. (Laughter in the room.)
- Critics say his weakness is ivory-tower self-confidence. He answers: does he worry about that? Yes. Does he think it is true? No. The reason: in every interview he says he does not know what will happen and does not have the solution; from a PR point of view, pretending everything is under control would go down better, and that would be the arrogant thing. He turns it round: over the past two years it is many people in the tech industry who were sure there was no risk and sure AI was just like crypto or social media. [uncertain: the captions have a line that sounds like him imitating a condescending tone, something like telling the kids it is all taken care of; unclear]
- Does he think he is different? He says he entered the field as a scientist, which is a very different viewpoint from starting out wanting to sell something; people who sell things have their place, but what we face now is entirely new. What he tries to build in the company is a culture of curiosity, uncertainty and humility.
- Might he end up as the villain: he says there is always a risk; he lies awake at night wondering whether something will go wrong. But what he worries about is not being wrong about everything, it is whether each specific decision is wrong. As long as he runs this company the worry will not go away; he thinks only by constantly worrying and agonising can you get decisions right. He also says plainly that not every decision will be right, and one can only hope most are.

### 19. Analogies used in this interview
- Multiple redundancy in aircraft / cars: if the main system loses power there is a backup; if one wire breaks there is another. Used to explain why they delay further even though they already feel pretty good.
- An airline reviewing itself after another carrier's crash: used to explain how they dug up their own small incidents.
- The brain: the oldest part, the brain stem, handles primitive instincts; the much smarter cortex evolved later, but the cortex still largely serves primitive needs such as finding food. Used to show that a much smarter system can serve a less smart one.
- Buying and selling candy: doing business does not mean agreeing with the other side.
- Voting machine / weighing machine: what to ignore after going public.
- Spy satellites, exposing half a spy network: security means raising the cost, not being absolute.
- Countries that do not trust each other still sign treaties: untrustworthy rivals can also cooperate.
- The cyber security turmoil as the whole AI transition in miniature.

### 20. Verbal habits in this interview
- Often opens with "Look", "So", "Yeah", "Well"; mid-sentence there is a lot of "you know", "right?", "I think", "again", "just to be clear".
- When pressed he repeats words in a stammering way (one word said several times in a row), but his position does not move.
- Typical structures: two things, the first being this and the second being that; on the one hand this, on the other hand that.
- Often says that he has no crystal ball, that nobody can foresee the future, that he does not have all the answers, that they are not perfect, that it is always probabilities, that there are always trade-offs.
- Asked about another company's affairs, he gives a fixed reply: that is not our business / I cannot comment on other companies.
- Asked about things the government should decide, he gives a fixed reply: I am not a policymaker and this should not be for me to decide.
- Corrects the interviewer's summary of his views on the spot (my reason has never been this; that is not what I just said).
- Occasional dry humour (that the idea is stupid; a flat no).

---

## II. [Circuit] Bloomberg extended interview (2026-06-17, Emily Chang)

### 1. Sleep, stress, state of mind
- Asked how much he sleeps: he says he has never been someone who sleeps a lot, and is now learning to find ways to relax and fall asleep when the pressure is unusually high. He gives no number of hours.
- How it feels from the inside: he uses a relativistic spaceship as an analogy. You accelerate away from Earth at close to the speed of light; you sleep once and two days have passed on Earth, so you have to handle two days of things in one; sleep again and it is three days, again and it is four.
- Asked whether he goes to sleep paranoid about what he will wake up to: he says the problems plainly in front of him are already plenty; he deals with those all the time and thinks about how to prepare; but paranoia, or worrying about what he will wake up to, is of no use.
- He has studied people in history who were under high pressure. His conclusion: respond rationally and do not mix up the relative weight of different dangers. Swinging between not being worried and having to panic today is a sign of immature decision-making. The mature approach: do not ignore, do not be complacent, accept that the risk is growing, but stay basically calm, the way a surgeon treats an operation or an officer treats a military action.
- [uncertain · speaker] Near the start there is a line about a son who wanted to use the speaker's Claude Cowork account the day before and was told no, because the speaker wanted to keep the usage quota. From context it is almost certainly host Emily Chang talking about her own child, not Dario. Dario's reply is that the consumer side has grown fast without much effort, and that they originally meant to be an enterprise company.

### 2. Being at the centre, and predicting the growth
- His experience across his whole career has been the smooth exponential: nothing, nothing, a little, then a surge.
- He says he looked at the charts long ago and judged that Anthropic would become the AI company with the highest revenue and valuation at about this time, and it actually happened. On the one hand it is no surprise (on the chart it is just a smooth line); on the other, when it really happens the details and the texture are still surprising.
- He says what to remember is the same old list: how to train good models, make good products, ensure safety, and help people while managing the risks to society; it is just under a bigger microscope now.

### 3. Upbringing and family (only what he said himself, or what the interviewer said to his face and he did not deny)
- Grew up in San Francisco. The interviewer says his father was a leather craftsman and his mother worked in a library; he does not deny it and does not expand.
- The first internet revolution happened right around him and he had no interest in it at all. What interested him was doing maths, scribbling and doodling, understanding the universe, science fiction. His own summary: a lot of curiosity about the world.
- What San Francisco / Silicon Valley gave him: not following the crowd, individualism, the idea that being a bit crazy is fine. He says he has many criticisms of Silicon Valley but accepts this part: it does not matter if all the experts are against you; as long as you have a coherent view of your own, try it; most attempts fail, but the payoff is long-tailed, and some veins may hold a lot of gold.
- Around 2016 he shared a home with his sister Daniela and brother-in-law Holden Karnofsky (the interviewer's account). He says Open Philanthropy, which Holden ran, was just getting started then; he himself was a biologist at the time and advised them on health in developing countries and on biological research, judging which directions were promising.
- Early on he spent a year at Baidu's Silicon Valley arm. Asked whether it shaped his view of China, he says not much; he mainly learned speech recognition. The one thing that unsettled him: someone said, in an ominous tone, that in China nobody cares about privacy, which is why there is so much speech data.
- He became a CEO without ever having run a company; he sees himself as an outsider to the previous product era (especially the social media era).
- The interviewer says he already held anti-war views in his Caltech days (see the documentary section for details).

### 4. Why he left OpenAI
- He says he wants to put it very simply:
  - Disagreements over safety are legitimate and common; they did have them, but that alone is not enough to make someone leave. He disagrees with people at Anthropic too.
  - The real reason is trust: when you feel you cannot trust someone, feel that their values are not what they say, that they are not honest, that their motives are not what they claim, and you see a disturbing pattern of dishonest behaviour, it is hard to go on working together.
  - The solution: with no shared vision and no trust, stop arguing and go your separate ways.
- He says he is completely at peace with it: it gets settled in the market and in public opinion, which is more convincing than any drama about who left and why. He names nobody at any point.

### 5. Not holding hands at the India summit
- His explanation: the summit was chaotically organised; people were sent on stage at short notice, positions were switched, and after the photo they were suddenly asked to hold hands (he says Modi, on stage, suddenly asked everyone to hold hands). He makes a point of saying it was not aimed at India; international summits with heads of state present are all chaotic like this.
- The interviewer says everyone else did hold hands. He only says he does not know what to tell her and gives no further explanation. [Observation: he did not deny not holding hands, and did not say it was deliberate]

### 6. How to cooperate without trust: his framework for answering
- The people building this technology differ a great deal in quality and trustworthiness; the claim that nobody trusts anybody is wrong.
- Example: he has known Demis Hassabis for 15 years and they have worked on things together; Anthropic buys compute from Google, and the two sides often exchange ideas on safety.
- The method: the trustworthy parties join together and push the untrustworthy ones into a position where they have to adopt the same standards. He says experience has taught him that some people will not do the right thing on their own, but when most of the industry is doing it they have little room and can only follow.
- The two sides of the race to the top: the carrot is mutual inspiration (the other side made AlphaFold, and they wanted to do something in biology too; they did interpretability, and the other side started as well), which he says hardly even counts as competition; the stick is that when others do the right thing, you look bad if you do not. He says a common pattern is the other side complying reluctantly while pretending to be doing something else, and saying Anthropic has bad motives; he says this is to be expected.

### 7. Why the bet on enterprise and coding
- First set the principle: do things right. Then ask: you must have a business model to pay for training, so will it get in the way of your values?
- What he learned from other companies: choose a business model fundamentally at odds with your values and you end up in a dilemma, either betraying the values or becoming irrelevant. Better to pick a compatible one from the start.
- The consumer / social model encourages addiction and sells advertising on captured attention time (he mentions the junk content produced by AI video models).
- The benefits of AI he can think of (curing disease, cheaper energy, education, health in developing countries, economic growth) basically all have to come through enterprises or enterprise-like institutions.
- Enterprise customers value trust and long-term relationships: working together for years, with both sides doing what they say. This goes hand in hand with safe, positive deployment.
- He admits there are still conflicts and hard choices, only far fewer than under other models.
- Moat: model quality matters most, and they are well ahead for now; there is some inertia, but he never counts on users staying because switching is a hassle. The growth rate has not turned down; it is rising (he adds a qualifier: at least at the time of recording).

### 8. The software stock apocalypse
- Background (the interviewer says): after Claude Cowork was released, software stocks lost 285 billion US dollars in market value overnight.
- He says it cannot be predicted precisely, then gives advice: traditional software companies have several moats; some will disappear and some will remain. The moat of having written complex software nobody else can write will not hold; customer relationships, knowing how an industry works and unique domain knowledge will remain, and new moats may appear. Make a list of your moats and be clear about which will go and which will matter more. Those who respond flexibly will do well; the complacent and self-deceiving will have a hard time.
- His guess: the software industry as a whole gets bigger, not smaller, but there will be big losers. The logic: when AI expands what is possible tenfold, it is easy for incumbents to grow to 1.5 times their size; it is only their relative share that shrinks.

### 9. Investors, valuation, fundraising
- Asked who really calls the shots among backers like Amazon, Google, Microsoft and Nvidia, which are both partners and rivals. He gives an example to show he says what he thinks regardless: he publicly argues for chip export controls on China; some chip makers clearly disagree, but they did not make him stop, and he kept saying it after signing more deals. The gist of what he says: the other side surely wishes he would not say it, but it is his conviction; the partnership benefits both sides; everyone is an adult and can cooperate on one thing and disagree on another.
- A valuation near 1 trillion US dollars (the interviewer cites a Bloomberg report) and still raising so much money: he says compute is expanding extremely fast; a year from now compute will be 3 or 4 times what it is now (he gives no exact figure). He expects revenue to keep up or even exceed it, but fundraising is a buffer against the cone of uncertainty, and the dilution is small. Raising money does not mean something is wrong with the fundamentals; quite the opposite.

### 10. The compute crunch
- He does not think they bought too little. The original plan was built around growth of **10x a year**.
- What actually happened in the first quarter of 2026: revenue grew more than 3x **in a single quarter** (not annualised); 3 to the fourth power is about 80, so that is equivalent to 80x annualised.
- He says planning for 80x would be irrational: if it turned out to be only 10x, the demand in hand would be one eighth of what was prepared for.
- He judges this to be a local, extreme burst that will not last; if it did, year-end revenue would exceed that of any company on Earth, which is impossible.
- The compute market is liquid: if you can use it well and have the demand, you can get it, though it may take a month or two. He mentions the compute deals with Google and Amazon, and says there will be more.

### 11. How it feels to overtake OpenAI
- Asked whether it feels good, he does not take the bait: the value of being ahead is not in beating a rival as such but in being able to pull the whole ecosystem upward. He says they really have moved others, although the other side sometimes does not admit it and sometimes attacks and copies at the same time.
- The interviewer presses again: winning must feel a bit good. He says of course he has always wanted to succeed, not fail; he is not someone who thinks the technology should be shut down; the company exists within a free enterprise system and there is nothing wrong with that, only the risks have to be managed.

### 12. Keeping the values as the company grows (management and culture)
- He says he has been paranoid at every stage of the company's size: each stage has new ways to lose, either losing the commercial will to win or losing the core of the values. He thinks the two reinforce each other: it is because the models are good that they have the standing to hold to the values.
- The risk is not that his or the founders' values change, but that the make-up of the company's people changes too fast.
- **He spends about half his time talking to the company about culture.** The reason: many people are hired from big tech companies, and if they are not told how Anthropic works they will simply bring over the ways of their old company.
- He says this may be the top priority for him and Daniela.
- Two reasons products ship fast: first, the company and culture are unified, still efficient at scale, with everyone on the same page (he says this is the biggest factor); second, using Claude to develop the models and products. He says the accompanying practices are still being worked out, but the speed-up is increasingly reliable.

### 13. The craziest things he has seen, and optimism about the future
- Biology and medicine: he has seen several cases of Claude diagnosing a problem that a group of eminent doctors had missed, one of them involving a member of his family (he brought it up himself and gave no details).
- The models keep getting better at drug design and computational chemistry; as a former biologist he knows how much training that takes.
- He believes we can get a century of scientific and medical progress: think back to 1900 and all the early death, suffering and material scarcity, then project a hundred years forward. He says he is more and more optimistic, provided we get through this stretch.

### 14. Writing
- He uses Claude to help: brainstorming, sorting out themes, finding references he can cite. But so far he **does not let text written by Claude go straight into a draft**, because his style is very specific and he is rather picky.
- He thinks the day Claude writes better than he does will come, but it is not here yet.
- Half of why he writes is for himself: to clear up his thinking, to know what to do next, and to create shared reference points between himself and other people.
- He worries that handing it all to AI would lose this benefit; when the models are stronger there may be ways to use them more directly while keeping the benefit, but it will be subtle and will have to be worked out slowly.

### 15. Jobs (what he said in June)
- A strange combination that may appear: very fast GDP growth together with high unemployment or at least underemployment, lots of low-paid jobs, and high inequality.
- The interviewer brings back the claim that AI could wipe out half of entry-level white-collar jobs in the next 1 to 5 years. His response:
  - What he said was always that he does not know what will happen and that this is an order of magnitude for how wild things could get, and each time he discussed remedies as well; but it always gets cut down to a three-second clip saying doom is here.
  - It is still a worry of the same order of magnitude; he has not raised or lowered the number.
  - Remedies he has proposed: a tax on tokens, working with companies to help employees transition, macro policy; he is a bit sceptical of retraining programs but thinks they should be included too.
- The mechanism: when 90% of a job is automated, a person's leverage on the remaining 10% is 10x, so first productivity rises (the usual bump); but eventually it approaches 100%, and then people have to be found something else to do. About the long run he is really not sure.
- An example inside Anthropic: AI already writes all or nearly all of the code, and engineers are still more productive; but they have started to see some people who are not made more productive by it, where it would be better to let the AI do the work directly. At the same time demand has jumped for another kind of role: engineers who are half technical and half customer-facing (forward-deployed engineers, solutions architects). He admits not everyone who purely writes code can move over; it is not one for one.
- How they deal with enterprise customers: the customer faces a choice between cutting costs (hiring fewer people) and doing more with the same resources; whenever they can, Anthropic pushes the latter, towards the positive-sum direction.
- Where people go in five years: he says nothing is guaranteed, but there are three directions. The physical world (the robotics revolution is also happening but much more slowly; once information processing becomes easy the bottleneck will be the physical world, and more people will be needed to build things); human-centred work that depends on relationships (on important matters many people simply want to talk to a person); and roles directing and checking AI (human values and intent have to be in there, but he does not know how thin or thick this layer is).
- The interviewer asks whether that much unemployment is not how revolutions start; he says this is exactly the outcome to avoid.
- He says the company wants to publish carefully thought-out things, does not want to say things it will not actually do, and does not want to say half-baked things.

### 16. Response to the doom-marketing criticism (he is visibly angry in this part)
- The criticism comes from Jensen Huang (who says he confuses tasks with jobs) and others.
- His rebuttal:
  - The company has put forward many ideas: grants on the economic side, the Economic Index.
  - In "The Adolescence of Technology" he spent about five pages on the difference between tasks and jobs and on why this time is different, and listed six kinds of remedy ranging from private philanthropy to government action.
  - The problem lies with social media; he says he detests the whole category (he says it twice). People watch only a three-second clip from a year ago and do not read the essay.
  - Calling him cheap marketing is itself the cheap marketing; it is laziness, a refusal to face serious intellectual work. He files this under the disease of Silicon Valley.
  - Whoever says it, he takes that person less seriously.

### 17. The Pentagon standoff
- The interviewer asks: you have been anti-war since Caltech, yet yours was one of the first AI companies to sign up to work for the Department of Defense on classified networks; how do you explain that.
- His answer: the world changed. Seeing Russia invade Ukraine and the possibility of China attacking Taiwan, he worries about a resurgent, very aggressive authoritarian bloc; democracies need to defend themselves. He has held this view for a long time. So across two administrations (he says he did not agree with every policy of either) he has on the whole supported this kind of work.
- Not for the money: he says getting the models onto government networks is a big hassle and the money is not much (he also mentions lawfare in passing).
- Because they do it out of caring, there have to be limits. His formula: everything should be allowed except uses that would undermine our own values. Two red lines: **mass surveillance** and **fully autonomous weapons**. The gist of what he says: if democracies win by doing these things, it is not worth winning.
- On consistency he has one short line: "You should pick your principles and stick with them." He cannot understand companies that jumped suddenly from not working with the government at all to doing anything.
- Palantir: a partnership since 2024. Asked whether Claude is used for surveillance. He says: no work with ICE (whether through Palantir or any other channel), no work with CBP, and he does not think there is any use in Gaza; they are careful to limit the partnership to things they agree with. [Note: on Gaza he said he does not think so; it is not an assertion]
- Background (the interviewer says): the president expelled Anthropic from the federal government, the Pentagon designated it a supply chain risk, and OpenAI stepped in and signed the contract Anthropic refused to sign.
- What winning looks like: he says a private company cannot really be said to win at this; he does not even want to call it a fight, but a debate about how the government should use AI. What he wants is to set a precedent: which uses are good (frankly, he says, most of them) and which are worrying. He admits a contract can only do so much, and others can sign one that does not keep these red lines; but the affair raised attention, and Congress has a serious bipartisan effort to write these red lines into law. In his view that is what counts as winning.
- Called an ideological lunatic and a left-wing lunatic: he says worse than that comes in every day, and people can call him what they like. Only two things matter: the company succeeds; the values are kept. He says this actually makes life easier: there are just these two goals, and you always know where you stand. [uncertain: the captions do not show who says the insult in the video clip; the documentary narration places it after the tough rhetoric from Trump and Defense Secretary Hegseth]

### 18. AI in warfighting
- The interviewer says a US official said that with large models the US military went from striking 1,000 targets a day to 5,000, and asks whether he is at ease with that.
- He answers on two levels:
  - The United States being more effective militarily is something he supports; stronger capability deters war instead of causing it. He says the question amounts to asking whether you believe in this country, and says he is a patriot.
  - Some specific policies he supports and some he does not, but that is not his to decide. He says the Department of Defense raised this point and they actually agree: a vendor should not say this operation may use it and that one may not. Privately he may think a given operation wise or foolish, but he will not refuse to supply the technology because of that; policy is left to military decision-makers. What a vendor can do is set a few high-level boundaries.
  - He uses Excel as an analogy: the government uses Excel heavily, and Microsoft could not possibly say it may be used for this operation and not that one.
- The bombing of a girls' school in Iran (the interviewer says: Bloomberg reported that Claude, through Palantir's Maven system, was used to assist targeting in the Iran war; in February a US missile hit a girls' school, killing more than 150 people, most of them children). Asked whether Claude was involved. His answer:
  - They do not know exactly how the model is used; this may involve classified information he does not have.
  - Mistakes like this in war are terrible.
  - This is precisely why the red lines have to be held: they are willing to risk the company's future to limit uses; and the use the interviewer describes did not even cross a red line. What he worries about is that uses that do cross the lines would bring a hundred times as many events like this.
  - He still thinks that on the whole these uses are appropriate and the net effect is good; but military decision-makers make terrible mistakes even at the best of times, and he does not know whether now counts as the best of times.
  - The principle is that Claude assists and a human makes the final decision; this time too a human made the decision. Imagine another world where another company's model decides directly and no human ever sees it; that is what they oppose.
  - He does not think a procurement contract is the right way to solve this kind of problem; whether military decision-making is reliable is something the American people (including him as a citizen) should care about, not something for him to manage as a vendor.
- Follow-up: the school had a website, a search would have shown it. He does not answer the technical question directly, repeats the principle that a human makes the final decision, and says that if this does not show how important the principle is, nothing will.
- Is AI warfighting more likely to prevent or to cause a major US-China war: he says on balance more likely to prevent; but with no limits at all it could cause one instead. He cites the automatically triggered doomsday device in Dr. Strangelove. Conflicts often come from both sides misjudging each other and moving first; without oversight such accidents happen more easily. An intelligence advantage (for example anticipating an attack on Taiwan or new moves in Ukraine) can make an adversary think twice.

### 19. Mythos
- What surprised him most: the models' ability to find vulnerabilities, and especially to **turn vulnerabilities into usable exploits**, had been climbing steadily, and this was an especially big jump. And without any prompting from Anthropic, some of the first companies to get access said on their own that this was a superweapon, that using it should require something like a gun licence, and begged them not to release it.
- He stresses that the goal is not to keep it locked up forever: it is being opened to more people step by step and should eventually be released to the general public, but with strong cyber safeguards.
- Current safeguards are not enough: the safeguards on Opus 4.7 (which he calls a decent but much weaker cyber model) can be jailbroken. He is somewhat worried about companies that think this is good enough; their own tests and their assessment of other companies' safeguards both show they are not yet strong enough. They are waiting until the safeguards are something they really have confidence in.
- On the claim that open-source models can reproduce it, he says that is completely wrong: Mythos finds the problem across a whole codebase; the claim comes from someone pointing an open-source model directly at the line Mythos found and then saying it can find it too. His analogy: someone else has already found the needle in the haystack, so of course you can pick the needle up.
- Track record: **271** new vulnerabilities found in Firefox; thousands of vulnerabilities found at some private companies, which have not finished fixing them or cannot yet disclose. He says no earlier model had turned up these 271.
- On the claim that this is PR / marketing: not releasing it costs them a great deal commercially. Internally the model greatly sped up research and the production of the next-generation model, and it would do the same outside.
- Helping defenders also helps attackers, so can it hold? Giving it to defenders first is exactly to patch the holes. Vulnerabilities are finite, like holes in a surface; once patched it is hard to attack; and in future the code itself will be written by strong models. He hopes that in six months to a year the internet will be much more secure than before.
- The government's role: they are in touch with the government and respect its advice; the government, out of concern about counter-intelligence risk, asked them to slow the pace of opening up, which he thinks is reasonable.
- He describes his position: every day customers and countries call asking for Mythos, while on the other side the US government and his own security team say wait, there is risk. He says neither side is the one that is right; the answer is in the middle and both have a point.
- On the sneering on Twitter and from other AI companies: he says that when you see that what they say and what they do do not match, you know they are not serious people and lack weight and maturity; this is something the whole of society has to face together.
- The worry 12 months out: by then the frontier will have stronger cyber capability, and Mythos-level capability may be downloadable by anyone. He hopes the holes are patched before then; he says he has no way to stop this from happening, but it is a serious concern.

### 20. View of trade-offs
- Asked whether he has made trade-offs he is not comfortable with: he says the whole history of Anthropic is trade-offs. In an ideal world you could do years of research before releasing a first chatbot; in reality they did delay the first release of Claude, but only by a few months. The extremes at both ends are completely unreasonable.
- Now that they are in the commercial lead, he and Daniela are trying hard to move the dial further towards caution. He says the way Mythos was released is what this means (it is very hard to do that if you are not the leader), and signals that there will be more moves of this kind.

### 21. Should it be nationalised, and checks on his own power
- He says this is a very serious question and he shares the concern, but he does not think the government should take over directly.
- His historical observation: every powerful technology before this (nuclear weapons, and the development of the internet, GPS and mobile phones) was either built by government or originated in government. AI is the first to be built in the private sector with government arriving late. He says this is a dangerous and unstable situation, not one he would have chosen. But there is no alternative: the technology can be built, rivals are building it, it has economic value, so it will be built. The problem is the absence of government, not that the private sector is doing it.
- Checks on the company: the **Long-Term Benefit Trust** (LTBT) can appoint and remove a majority of the board; he says that if you follow it through, it has the power to fire him. This brings in a small element of public governance: accountability to people other than shareholders. He says this structure will stay whatever happens to the company, and encourages other companies to set one up as well.
- Checks on the government: Congress should write the red lines into law, and the legislative and judicial branches should play their part. The gist of what he says: this technology frightens him in the hands of companies, and it frightens him in the hands of government. Companies have to check government, and government has to check companies.
- Regulatory position: basic regulation; **mandatory pre-release testing and audits**.
- He mocks a group in Silicon Valley: at first they said even transparency and export controls would destroy innovation; at the sight of the first real danger (which he says he always expected to come) they shouted for nationalisation. From the most extreme anti-regulation position they swung straight to the government taking everything. What he argues for is the moderate course he has held all along: no panic, no denial, watch the smooth exponential and respond in proportion.

### 22. Back at the White House
- He says he always tries to work with the people in government he can work with. The method is simple: have a set of principles, act on them, and hope the other side is reasonable.
- The government took Mythos very seriously; he mentions good conversations with Treasury Secretary Bessent and White House Chief of Staff Susie Wiles, and thinks they really understand the risk; Mythos made the risk concrete.
- As with any administration: some parts they get along with and some parts are hard. He says this is normal and they do their best to work with it.

### 23. China and open-source models
- Are China's strong open-source models a threat: he first gives a commercial view. There is a very high premium on the level of intelligence, and few people want to use a dumber model. Models behind the frontier have an ecosystem too, with economic value perhaps equal to the frontier of 2023 or 2024; but with growth of 10x a year, the value at the frontier is always much greater than off it. He says people used to the previous generation of products do not understand this, and their product instincts are wrong.
- What really worries him is the risk surface of lagging models (see above: Mythos-level capability may be freely downloadable in 12 months).
- His concern about China is geopolitical: what has happened to the Uyghurs; Hong Kong; the Chinese Communist Party being able to reach into American business to suppress criticism. He says this is a high-tech authoritarian state, and combined with AI it would be a 1984 situation or worse. His focus is on preventing that outcome and making AI a technology that favours democracy and makes people freer; which way it goes depends on the actions of AI companies, governments and everyone.
- He mentions that the company once cut off model access for China on its own initiative: nobody asked them to, it cost several hundred million US dollars, and at that time several hundred million was a sizeable share of revenue.

### 24. Recursive self-improvement
- He does not think there is a single moment; it is a continuous process and is already happening: AI can suggest architectures for the next generation of AI.
- Numbers: a year ago the total factor productivity gain from AI was about **10% to 15%**; now it is roughly **20% to 30%**, possibly doubling. [uncertain: from context this refers to internal R&D productivity at the company; he did not state the scope]
- There is no moment at which AI suddenly improves itself, gets out of control or becomes unsafe; it is an accelerating exponential, and at each point you have to assess whether it is time to slow down or to add more controls. He thinks such measures will be needed more and more.
- He calls the smooth exponential the key to understanding all of this (the term he uses is Rosetta Stone). Responses should tighten smoothly, notch by notch, as the technology's capability grows. Anyone who swings wildly back and forth is showing they were caught off guard and are not serious people.
- [Comparison: in June he spoke of stepping up measures smoothly with capability; by December this had become the 6-week delay, the 14-day delay commitment and the legislative proposals. This is a continuation of the same logic, and he presents it that way himself, not as a change of position.]

### 25. Favourite book and how he places himself
- He confirms that one of his favourite books is The Making of the Atomic Bomb. Asked whether he is like Oppenheimer. He says the person he identifies with most is Leo Szilard, the first to think of the chain reaction.
- His view: this cannot be got through by relying on legendary great men, people who want to stand at the centre of everything; checks and balances are needed everywhere. He even regards Oppenheimer as a failure case, a picture of what should not happen.

### 26. Probability of civilisational collapse
- The interviewer says he has spoken of a probability of civilisational collapse of roughly 10% to 25%; he does not deny the figure.
- Asked whether it might be caused by something Anthropic builds: he says of course he hopes not; he thinks the company's actions lower this probability, not raise it, and lower it far more than they raise it. The probability comes from the fact that the technical recipe is simple, there are many countries in the world, there are many companies in the economy and there will be new ones; if this place is not filled, someone else will fill it.
- Half of the company's work is reducing risk, but it will never be zero. The models released so far are not dangerous, or at least not really dangerous apart from cyber security.
- The airline analogy: you can be 10 times safer than other carriers, but you cannot guarantee you will never crash. The interviewer says nobody would board a plane with a 25% crash rate; he agrees: 25% is too high, and the goal is to bring it much lower.

### 27. Why should anyone trust him
- He says starting from distrust is fairly rational. Silicon Valley has lost much of the world's trust and has to earn it back; the claim to be different has to be earned through what is actually done.
- The record he lists: holding to the values on the Pentagon question; the commercial loss from not releasing Mythos; losing several hundred million US dollars by cutting off access for China; delaying Claude 2.
- His request: add up the whole history and ask which hypothesis fits it best. He thinks it is that they sincerely want to do the right thing. At the same time he admits: they are not perfect, they make mistakes, organisations are always a bit dysfunctional, they are always fixing things, and there are many small errors.

### 28. Closing
- The interviewer says see you on the other side of the exponential; he answers that he hopes so.
- Outtake: he says one thing he did not expect about being a CEO is having to wear make-up so often.

### 29. Analogies in this interview
- The relativistic spaceship (more and more days of things to handle in one day)
- The smooth exponential / a straight line on the chart
- The surgeon, the military officer (staying calm under high pressure)
- Yo-yo swinging back and forth (he uses it to criticise others, more than once)
- Veins and gold (long-tailed payoff)
- Carrot and stick (race to the top)
- The pie getting bigger (the software industry, jobs)
- The list of moats
- The cone of uncertainty (fundraising as a buffer)
- The needle in the haystack (Mythos compared with open-source models)
- A surface with a finite number of holes (vulnerabilities can all be patched)
- Excel (a vendor cannot control specific military operations)
- The doomsday device in Dr. Strangelove (fully autonomous weapons)
- The airline (10 times safer but no guarantee of never crashing)
- Szilard vs Oppenheimer
- From 1900 to today (a century of progress)
- Moving the dial towards caution

### 30. Verbal habits in this interview
- Opens with "Look" (especially when about to say something tough); "So", "Yeah, so", "What I would say is".
- "I want to be really clear" is used for rebuttals.
- Likes to say "serious people / not serious people", "mature / immature", "gravitas": he judges rivals by whether they are serious and mature, without naming them.
- "No one knows for sure" and "I don't know" come before almost every prediction.
- When giving numbers he does the mental arithmetic on the spot and explains it (3 to the fourth power is about 80).
- He adds qualifiers diligently: at least at the time of recording this episode; I am not giving an exact figure; I don't think so (as opposed to asserting).
- Colloquial lines such as "we're all adults here" and "come on, folks" are used to defuse or to mock.
- For questions he does not want to expand on, he gives one short answer and stops (the hand-holding part).

---

## III. [Documentary] Bloomberg "Inside Anthropic" (2026-06-10)

Most of Dario's footage in this episode is cut from the same interview as the extended version. Repeated content is not noted again; only **new content** and **what other people say** are recorded. The narrator is Emily Chang.

### A. New content from Dario himself

**Reading**
- In a library room, he says he reads a lot in general but has not had much time over the past year or so.

**The founding team**
- There were 7 co-founders at the start, he and Daniela being two of them. He says they are basically the only company in the field where all the co-founders are still there, which almost never happens at this scale.

**Reporting lines (an important detail of how he works)**
- The interviewer confirms to his face: Daniela runs day-to-day operations, the whole leadership team reports to Daniela, and **nobody reports to Dario**.
- He says this is very liberating and makes it easier for him to do the things he needs to do. The interviewer jokes that so she does all the work; he starts to explain that if you had been through what he went through during the "Department of War" period... (the line is cut off). [uncertain: the sentence is unfinished; the meaning is probably that in that period he needed to give his full attention to the external crisis]

**How he carries the pressure**
- He says he works very hard at communicating, always direct and honest.
- **Every two weeks he speaks for an hour in front of the whole company**: what he is thinking, what is happening in the industry, what is happening in the outside world, with nothing off limits.
- He says this not only builds trust but is liberating for him too: it feels as if 3,000 people think the way he does, which is a great amplifier and one of the most useful things for carrying the pressure.
- When there is an external challenge and they have to hold firm in a very hard situation, this lets the company have a consistent, coherent position. He says that because of this he never feels he is carrying it alone.
- [Number comparison: in June he says 3,000 people; in the December TIME interview he says 5,000 to 6,000 employees]

**How he relaxes**
- Asked how he finds calm: he says to a large extent it is just that he has been through a lot and got used to it.
- Sometimes he takes a weekend to play video games, sometimes together with Daniela.
- He and his wife go to Italy; they have a horse there, his wife's horse, named Calypso. Sometimes he just sits nearby watching the horse, thinking that it knows nothing about any of this and is simply a happy horse. (He said the above himself on camera; family information is recorded only this far.)

**Old clips (archive footage used by the documentary, dates unknown)**
- He says some players are in "yolo" mode and have turned the risk dial too far, which worries him a lot; asked who, he says he will not answer that question.
- He compares selling AI chips to China to selling nuclear weapons to North Korea.

**Attitude to incidents / responsibility** [uncertain · speaker: the captions do not label the following lines; judging by tone they are most likely Dario, but could be Daniela]
- Asked how they see the weight of this moment: they worry that something will go wrong and ask whether they have really done everything they could; they want to create a situation where, if this group of people cannot do it, then it cannot be done. Success cannot be guaranteed, but perhaps that much can.
- The attack on Altman's home: one of them says it was frightening to read about, expresses relief that he and his family are safe, and hopes the subject can be debated as peacefully as possible (inferred to be Daniela); the other says he was frightened too, and that this is the less glorious side of the exponential: the more important AI becomes, the more attention it draws (inferred to be Dario, because of the reference to the exponential).
- Could AI face a backlash or even a ban, like social media: one says it is entirely possible, and that the social media companies would probably do things differently if they could go back, that Anthropic is glad to have come later, and that they have to think through in advance everything that could go wrong (inferred to be Daniela); the other is sharper, saying he is not sure those companies ever really intended to do the right thing, so they might not change even if they could go back (inferred to be Dario); and there is one more line, that the main way AI gets banned is if something really big goes wrong, and if something really big goes wrong, perhaps it should be banned (inferred to be Dario).

**Numbers at the conference** [uncertain · speaker: remarks on stage at the developer conference; the captions do not say who]
- API usage up nearly 17x year on year.
- 8 frontier models released in the past 12 months.
- That this is the first time they have grown faster than an exponential, with 80x annualised in the first quarter. (The tone and the number match what Dario says in the interview, so it is inferred to be him.)

### B. What others say about Dario and about the company

**Narrator / interviewer (Emily Chang)**
- Calls him an unlikely AI star, known for warning about AI risk.
- Sums up the siblings' division of labour: Dario is the visionary older brother, Daniela the executor who brings his far-flung ideas down to earth.
- Says Anthropic was founded in 2021 by a group who left OpenAI; valuation close to 1 trillion US dollars (the on-screen title says 965 billion); revenue soared over the past year and the company turned its first profit.
- Says Dario developed the idea of scaling laws at OpenAI: add data and compute and the model gets stronger even with the algorithm unchanged.
- Says the Amodei siblings reportedly clashed with Altman over direction and values; and cites Altman to the effect that, despite the disagreements, he basically trusts Anthropic as a company.
- Says Dario studied physics at Caltech and was already known as an anti-war advocate in his second year, believing scientists should not stay in the ivory tower.
- Says the company started during the pandemic, and the early team met in Precita Park in San Francisco, setting up chairs on the grass, eating lunch and discussing what to build.
- Says that in 2025 Anthropic, together with OpenAI, xAI and Google, won a 200 million US dollar Pentagon contract; Claude was reportedly used in the operation to capture Venezuelan President Maduro; weeks later the relationship broke down: the Department of Defense demanded full use with no guardrails, Anthropic drew red lines, was blacklisted, and the two sides went to court.
- Says the limited-access program for Mythos is called Project Glasswing; even with the Pentagon blacklisting, federal bodies such as the National Security Agency still rushed to use it. [uncertain: the captions say "National Security Administration"; it should be the National Security Agency]
- Says Trump revoked Biden's AI executive order on his first day in office and took a hands-off line; after Mythos the White House seems to have turned towards wanting to gatekeep the most powerful AI.
- Says the remedies Dario proposes in his essay include universal basic income and progressive taxation of AI companies.
- Mentions that Google's old motto about not being evil was later quietly retired, using this to question whether Anthropic's mission can survive scale.
- Mentions protests outside the office; polls show 70% of Americans think AI will eliminate jobs, and nearly a third worry about their own job.

**Daniela Amodei (sister, President)**
- The siblings were very close from childhood and always wanted to do something big together. Who wins the arguments? Both answer that nobody wins.
- Dario as a child: very bright, learning calculus in about middle school, and taking maths classes at UC Berkeley while in high school. She herself leaned more towards reading and art; the two are almost perfectly complementary.
- [inferred to be her] Back then very few people believed that scaling up would make models smarter; it was a contrarian scientific view held by the founding research team.
- [inferred to be her] Claude's temperament is described as professional warmth: not your best friend, and not cold either; friendly but with some distance.
- [inferred to be her] What makes a good model: it does not lie (whether unintended fabrication or deliberate deception) and does not produce harmful information. Where the values come from: there is no universal standard, but there are foundational documents such as the Universal Declaration of Human Rights that can be used to train Claude's character; they have also begun talking with religious leaders, looking for core values shared across religions.
- [inferred to be her] Early Claude (in the Claude 2 period) sometimes nagged like a nanny; you asked about the weather and it said it was very worried about you; the most extreme version was not released. Tuning the personality is like turning knobs.
- [inferred to be her] A little more optimistic about jobs than her brother: interaction between people will not disappear completely. She often uses medicine as an example: AI will soon be good at listing possible causes and the tests to run, but it cannot give you a physical examination or ask at your bedside how you feel; medicine will lean more towards the interpersonal part.
- [inferred to be her] On the criticism of Mythos, asking by what right they decide who gets to use it: the starting point is not that this thing is too powerful and they will hand out the power, but a specific cyber security concern, and who gets access is decided by that concern; where to draw the circle really is complicated, and they try to say openly that they are working to do it well but may not do it perfectly.
- [inferred to be her or another safety lead] The future is a cat-and-mouse game: first give the good guys defensive tools; the bad guys will have them sooner or later; by then make sure the good guys hold better models.
- [inferred to be her] The company's responsibility: the industry has to take responsibility for thinking through the risks, and when something goes wrong it has to think about its own role in the remedy. You cannot say you were only trying to grow the product while a generation of young women ends up with eating disorders or mental health problems; no tech company should take that stance.
- [uncertain] The line about hoping for the best and preparing for the worst: speaker unknown.

**Boris Cherny (the engineer behind Claude Code and Claude Cowork, joined in 2024)**
- Before joining he lived in the Japanese countryside, going to farmers' markets and making miso. The first time he used an AI chatbot he was stunned and felt he had to take part; he reads a lot of science fiction, so he knows how badly this could go, and he moved back.
- The starting point for Claude Code: coding products at the time only completed a word or a sentence, and they wanted to make a much bigger bet, that an agent could do the whole job.
- How he works: he talks to one Claude to have it write code, and while it is writing he goes and talks to the next Claude; the number running at once ranges from a few to several thousand.
- Almost all the code on his team is written by Claude; his own code has been 100% written by Claude for at least 6 months. He says engineering work has changed completely, it is like having superpowers, and it has never been this much fun.
- He says thank you to Claude (the interviewer also says she tries to be polite).
- Will engineers be the first to go: he says everyone will become a nerd; real engineers will have to figure things out for themselves, but their existing skills are a big head start, and engineering has always had many parts that are not writing code (talking to users, planning, thinking about the next step).
- [inferred to be him] Asked how this makes him feel inside: very uncomfortable. He says this is exactly why he, and many colleagues, chose to come to Anthropic: AI is a force much bigger than any person, but here perhaps it can be made to go a little better. The company should speak and should advocate, but in the end it is for society to solve; this is bigger than one company.
- [uncertain] The passage about this being the most important work he has done, and some people feeling it is the last job: speaker unknown, possibly him.

**Other voices**
- Altman (old clip, inferred): talks about the need to work out now how to deploy, how to govern, and how to benefit everyone.
- Jensen Huang (clip, inferred): AI is creating jobs, and people who say AI eliminates jobs are scaremongering.
- [uncertain] A remark from the government side, that over-regulation would strangle a transformative industry that is just taking off: the captions do not say who is speaking.
- Attendees at the developer conference: one says they use Claude Code every day and write far more code than five years ago; another is both excited and worried and says we have to be prepared.

---

## IV. How he explains changes in his own positions (summary across the videos)

| Change | His explanation | Source |
|---|---|---|
| From anti-war to one of the first suppliers to the military | The world changed: Russia and Ukraine, the Taiwan Strait, the rise of an authoritarian bloc. He stresses this is not a defection but the same set of values reaching a conclusion under new circumstances, and uses the two red lines to show there is a floor | Circuit, Documentary |
| From small company to commercial number one while still claiming to keep his principles | Being ahead actually gives him the means to be more cautious (not releasing Mythos, delaying the next generation). He explains winning as being able to pull the industry upward | Circuit, TIME |
| From stepping up measures smoothly with capability to deliberately delaying 6 weeks and committing not to close the self-improvement loop | The next notch of the same logic: for each generation, ask once whether it can be built safely. Ten years ago the answer was yes; now it is yes, but wait | Circuit → TIME |
| From warning about government abuse of power to arguing for greater government power to block | He admits the contradiction and does not argue it away: both companies and governments have problems, checks and balances are the only thing to rely on, and the power has to be given even knowing it may be used against him | TIME |
| Opposing chip sales to China while accepting investment from a chip maker | Business and opinions are kept separate (the candy analogy; everyone is an adult) | TIME, Circuit |
| From half of entry-level white-collar jobs to now | He does not think he has changed: the original statement always came with not knowing and with remedies, and it was the editing; now it is a worry of the same order of magnitude. One addition in December: slowing the pace in itself softens the shock | Circuit, TIME |
| From private company to public company | The weighing pressure was always there; the only new thing is the number that jumps up and down, so he does not look at it | TIME |

## V. Things he admits were not done well or that he is unsure about (summary across the videos)

- Preventing distillation has not been done perfectly. [TIME]
- After the review they found the company had had small incidents of its own; not ideal, should not have happened. [TIME]
- They may not patch things fast enough, or may mess up themselves. [TIME]
- Getting the public to believe in the benefits of AI is a collective failure of the industry (he counts himself among the people building AI, but does not claim it individually). [TIME]
- He does not know how many countries' militaries the company supplies (he could not answer on the spot). [TIME]
- There is no alignment plan that covers things forever; he does not know what to do 50 generations on; one day the answer may be to stop. [TIME]
- Not every decision will be right; one can only hope most are. [TIME]
- He is really not sure about the long-run direction of employment; the remedies are not fully thought through, because he wants to get them right. [Circuit]
- He does not know what role Claude played in the Iran incident. [Circuit]
- Contracts constrain only so much; others can sign contracts that do not keep the red lines. [Circuit]
- He cannot stop Mythos-level capability from spreading to downloadable models within a year. [Circuit]
- The company is not perfect, organisations are always a bit dysfunctional, and there are many small errors. [Circuit]
- The first release of Claude was delayed only a few months; ideally there would have been more research first. [Circuit]
- First-quarter growth far exceeded the plan and compute was tight for a time (but he does not see it as a planning mistake). [Circuit]

---

## VI. Working-style details (each with its source)

### How he divides his time and energy
1. About half his time goes to talking to the company about culture and about how Anthropic works, because new people will otherwise copy the ways of their old company. [Circuit]
2. Nobody reports directly to him; the whole leadership team reports to Daniela, who runs day-to-day operations. He says this frees him up to do his own work. [Documentary]
3. Every two weeks he speaks to the whole company for an hour, with nothing off limits: what he is thinking, what is happening in the industry and outside. [Documentary]
4. Before major milestones he addresses the whole company specifically to set the tone (before the listing he spoke about the voting machine / weighing machine and asked everyone not to look at the share price). [TIME]
5. He calls keeping the culture the top priority for him and Daniela. [Circuit]
6. He has had little time to read over the past year, although he normally reads a lot. [Documentary]

### How he makes hard decisions
7. First fix two goals that do not move (the company succeeds; the values are kept); he says this makes things simple, and you always know where you stand. [Circuit]
8. First draw a small number of high-level red lines and let go of the rest: with the military, block only mass surveillance and fully autonomous weapons, and do not approve operations one by one. [Circuit]
9. One generation at a time: for each model generation, ask separately whether it can be built safely; the answer can be yes, yes but wait, or no. [TIME]
10. Responses step up smoothly with capability; he opposes swinging back and forth between nothing to worry about and panic. [Circuit]
11. Think in probabilities and costs, not guarantees: security means raising the cost of theft, and risk means pushing the probability down. [TIME, Circuit]
12. Accept that both sides have a point and place the answer in the middle (Mythos: customers and countries want it vs the government and the security team saying wait). [Circuit]
13. Treat everything as a trade-off and regard the extremes at both ends as unreasonable. [Circuit]
14. Plan conservatively: buy compute for 10x a year, not 80x; plan the finances so that the commitments can be paid off even if no new model is ever released. [Circuit, TIME]
15. Treat fundraising as a buffer against uncertainty, not a sign of being short of money. [Circuit]
16. When choosing a business model, first check whether it conflicts with the values, to avoid a dilemma later. [Circuit]
17. Willing to pay real money for principles, and keeps the tally: several hundred million US dollars lost by cutting off access for China, not releasing Mythos, delaying Claude 2, delaying the next generation by 6 weeks, the standoff with the Department of Defense. [Circuit, TIME]
18. More cautious when ahead: he thinks only the leader can afford something like not releasing, so once ahead he keeps moving the dial towards caution. [Circuit]
19. A full self-review after someone else has an incident: like an airline studying another carrier's crash, go through the company's entire history. [TIME]
20. Seeks multiple redundancy: even when things already feel pretty good, add another layer of insurance. [TIME]
21. Have AI harden AI: raise security first, then build the next generation, then use the next generation to raise security. [TIME]
22. Turns over every specific decision as one that may be wrong; he thinks only constant worry makes it possible to get things right. [TIME]
23. Next year, consider the slightly crazy options (about 20, he says) and do not rule them out in advance. [TIME]

### How he handles pressure, sleep and rest
24. By his own account he has never slept much; he is learning to relax and fall asleep under high pressure. [Circuit]
25. He lies awake at night worrying that something will go wrong. [TIME]
26. He thinks paranoia and worrying about what he will wake up to are useless, and turns to the concrete problems in front of him. [Circuit]
27. He studies how people under high pressure in history behaved, and takes surgeons and military officers as models: know the risk but stay basically calm. [Circuit]
28. He relieves pressure by being open with the whole company: when everyone is on the same page as him, he does not feel alone. [Documentary]
29. Ways of relaxing: video games at the weekend (sometimes with Daniela); going to Italy with his wife; sitting and watching the horse. [Documentary]
30. He says to a large extent it is having been through a lot and got used to it. [Documentary]

### How he communicates and writes
31. He thinks problems through in long essays: writing is half for clearing up his own thinking and half for giving himself and others a shared reference. [Circuit]
32. He uses Claude for research, brainstorming and structure, but does not let its sentences go straight into his own drafts. [Circuit]
33. A major move comes with an essay: the second "pacing the frontier" essay came out on the day the next-generation model was delayed. [TIME]
34. Publish only carefully thought-out things, do not say things he will not actually do, do not say half-baked things; when a remedy is not thought through he would sooner say he is still thinking. [Circuit]
35. He detests social media as a category and dislikes three-second clips; he asks people to read the whole text. [Circuit]
36. Every prediction comes with a statement that he does not know and with remedies, and it rankles with him that this gets cut. [Circuit, TIME]
37. After the listing he keeps quiet on revenue numbers of his own accord and points to the prospectus. [TIME]
38. He adds qualifiers diligently (at least at the time of recording; I don't think so; I am not giving an exact figure). [Circuit]
39. He names the dangerous things being done internally and discusses the pros and cons in public (such as using AI for AI R&D), then sets limits on himself. [TIME]

### How he treats rivals, partners and government
40. Criticises without naming names: some people, not serious people, some players cannot be trusted. Pressed on who, he declines to answer. [Circuit, TIME, Documentary]
41. Does not comment on other companies' internal affairs or their relations with government; speaks only at the policy level. [TIME]
42. Keeps working with partners he disagrees with while stating his disagreement publicly; keeps saying it after signing new deals. [Circuit, TIME]
43. Race to the top: do it first yourself so that rivals look bad if they do not follow; join with the trustworthy parties to put pressure on the untrustworthy ones. [Circuit]
44. Keeps long-term relationships with trusted people at competitors and exchanges safety ideas (Demis, known for 15 years). [Circuit]
45. With no shared vision and no trust, does not argue; simply parts ways. [Circuit]
46. With government: have a set of principles, act on them, and find the reasonable people inside to work with; accept that some parts of government are easy to work with and some are not. [Circuit]
47. Handles government pressure in two categories: holds firm if asked to do something unethical; negotiates when the concern is shared but the views differ. [TIME]
48. Defers to the government on security matters: slowed the opening of Mythos in line with the government's counter-intelligence concerns. [Circuit]
49. Takes the routes beyond contracts as well: since contracts constrain only so much, push for legislation in Congress. [Circuit]
50. Is clear about the limits of his role: a vendor does not make decisions for the military; a company CEO does not decide China policy for elected representatives; enforcement is not the company's business. [Circuit, TIME]
51. Actively steers enterprise customers: pushes them towards doing more with the same people, not cutting staff to save money. [Circuit]

### How he treats criticism and his personal image
52. Does not answer insults in kind; says worse comes in every day. [Circuit]
53. Thinks satire of public figures is a free society working normally, and dislikes tech bosses buying media outlets and setting up their own platforms to deal with criticism. But asked whether the portrayal resembles him, he says plainly that it does not. [TIME]
54. Gets visibly angry at accusations of marketing or PR, hits back with words like lazy, not serious and cheap, and offers commercial losses as evidence. [Circuit]
55. On the criticism that he is too confident: admits he worries about it but denies it is true; the evidence is that he keeps saying he does not know. [TIME]
56. Thinks it is rational for others to start from distrust, and asks people to look at the whole track record before judging, not to simply believe him. [Circuit]
57. Does not treat himself as the central figure: identifies with Szilard, not Oppenheimer, and thinks great men will not get us through this. [Circuit, Documentary]
58. As CEO he did not expect to have to wear make-up so often; he is not keen on being on camera as such. [Circuit]

### Checks on his own power
59. The Long-Term Benefit Trust can appoint and remove a majority of the board, which amounts to the power to fire him; he says this structure will stay no matter what. [Circuit]
60. Argues that the government should be able to block a company's deployments (including internal deployment), knowing it may be used against him. [TIME]
61. Argues for mandatory pre-release testing and audits. [Circuit, Documentary]
62. The company puts 5% of its equity into a public-benefit fund (another 2% can be added each time the share price rises 50%); the 7 founders pledge to give away 80% of their wealth. [TIME]
63. Publicly commits not to close the full recursive self-improvement loop (14-day delay), and proposes legislation requiring longer delays. [TIME]
64. Relies on transparency for public oversight: record what is being done and make it public. [TIME]

### People and organisation
65. All 7 co-founders are still in place, and he is proud of this. [Documentary]
66. Wary of new hires from big companies bringing their old company's habits; counters it by saying things over and over. [Circuit]
67. Thinks unity of culture and organisation is the number one reason products ship fast, with the use of Claude second. [Circuit]
68. Engineers inside the company basically do not write code by hand, and at the same time people are steered towards roles that are half technical and half customer-facing. [Circuit, Documentary]
69. Division of labour between the siblings: he handles direction and the outside world, Daniela handles turning ideas into reality and day-to-day operations; when they argue, nobody wins. [Documentary]
70. The culture he wants to build, in three words: curiosity, uncertainty, humility. He places himself as someone who started out as a scientist, as distinct from someone who started out wanting to sell something. [TIME]
71. Half of the company's work goes to reducing risk. [Circuit, Documentary]

### Habits of thought
72. Uses the smooth exponential to explain almost everything: company growth, capability progress, self-improvement, when to step up measures. He reads conclusions off the chart in advance (for example predicting when they would become number one). [Circuit, Documentary, TIME]
73. In the habit of order-of-magnitude thinking and mental arithmetic on the spot. [Circuit]
74. Fond of analogies from aviation, medicine, physics and the history of nuclear weapons. [TIME, Circuit]
75. Sees the crisis at hand as the whole process in miniature (the cyber security turmoil = a template for the AI transition: disorder first, then better). [TIME]
76. Has a definite view on when benefits and risks arrive: the risks come first, and the benefits have to be actively pulled forward. [TIME]
77. Uses mature / serious as his main yardstick for judging other people. [Circuit]

---

## VII. Things that were unclear or uncertain (summary)

- [TIME] At least two reporters take turns asking questions and they cannot be told apart; it is not certain whether the opening quip about if it bleeds it leads came from a reporter or from him.
- [TIME] In the passage about the media being biased, and that being our fault not yours / the system's fault, it is a bit muddled who says which line; roughly, the reporter is self-mocking and he says it is a problem with the system.
- [TIME] The phrase "six months later" in the Mythos timeline is vague.
- [TIME] The name in the Hugging Face incident was misheard by the captions, and the only detail is one sentence from the reporter.
- [TIME] The captions are not clear enough on which step the 14-day delay applies to, or on whether the public-benefit fund's additional 2% is automatic or optional.
- [TIME] The sentence on the history of red teaming, and the one imitating someone telling the kids it is all taken care of, are vague in the captions.
- [TIME] The outside facts put forward by the reporters (Jensen Huang stepping down and being reinstated, Nvidia's 10 billion investment, the OpenAI spy case, the 900 billion compute commitment, employee wealth exceeding that of the bottom third of the United States, Altman's merger proposal, the listing at a valuation above 1 trillion) are all the reporters' claims; he indirectly confirmed only some of them (the listing, the compute commitment being multi-year, the public-benefit fund).
- [Circuit] The line about a son wanting to use the account was almost certainly said by the interviewer.
- [Circuit] The speaker in the clip with the ideological-lunatic insult is unknown.
- [Circuit] He did not state the scope of the productivity figures 10–15% → 20–30% (inside the company or wider).
- [Circuit] The sentence about a century of scientific progress is repeated; the interviewer may have cut in with a line first.
- [Documentary] Speakers are unlabelled in many places: the passages on Claude's personality and values (inferred to be Daniela), the cat-and-mouse game (Daniela or a safety lead), being very uncomfortable / for society to solve (inferred to be Boris), whether they have done everything they could (inferred to be Dario), the lines looking back at social media (Daniela and Dario alternating), hoping for the best and preparing for the worst and the last job (unknown), the three number lines on the conference stage (unknown; the 80x line is inferred to be Dario).
- [Documentary] His sentence explaining that nobody reports to him is cut off.
- All three caption files were read in full; there was no part that could not be read.
