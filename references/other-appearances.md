# Dario Amodei: other public appearances and writing (notes)


Compiled: 2026-12-11. Scope: excludes the essays on his personal website, Lex #452, the two Dwarkesh episodes, Big Technology 2025, Nikhil Kamath 2026, Oprah 2026 and Bloomberg Builders 2026 (these are covered elsewhere).

Key to the tags:
- [primary text] = I read the first-hand text or a full transcript (official record, official statement, or a full third-party transcription). Third-party transcriptions may contain mishearings; I note it wherever that applies.
- [news report] = I only read a news article's account of it.
- [summary] = I only read a list of key points made by someone else or by a small model; I did not read the original word for word.
- At most one short quote per source (his original English words, 15 words or fewer). Everything else is my own paraphrase.
- The 2026 items (the Pentagon dispute, the UN Security Council, the conversation with Dimon, the reply to Gavin Baker on X) come from web pages I fetched. I can only vouch that this is what the web page says; I had no other channel to cross-check.

---

## 1. Patterns across sources (read this first)

**Lines of thought he uses again and again**
1. **Smooth exponential curve vs. society's step-like reaction.** Technical progress is smooth and predictable, but the public reacts in jumps (nobody cared for the three years before ChatGPT, then everyone showed up at once). So the fact that nobody cares right now does not mean nothing is wrong. The same goes for risk: whichever way the political wind blows, the curve keeps going.
2. **State the uncertainty first, then place the bet.** A fixed pattern: I may be wrong → but if I had to bet, I would bet this way → then a probability or range (70–80%; 2026 or 2027, 2030 at the latest; 3 to 24 months). He often volunteers that he has no crystal ball, that he is not an economist, or that something is above his pay grade.
3. **Several things are true at once.** When asked about a dilemma (warning of danger while building it; opposing datacenters in the Gulf while taking Gulf money), he does not pick a side. He says all of these are true, and together they make a hard situation with no simple story.
4. **Incentives and structure, not good guys and bad guys.** He rejects the claim that we are the good guys. He talks about who has an incentive to do what, and whether there is a mechanism that can enforce anything. Among companies inside one country, the law is the coordinating mechanism, so a race to the top is possible. Between the US and China there is none, so the only option is to open up a lead.
5. **Evidence first.** To the safety camp he says: if you want everyone to stop, your number one job is to produce hard evidence; overstated risk arguments actually hurt the cause. His own promise: when he really does say there is danger, he will come with receipts.
6. **Narrow, precise regulation.** Testing, disclosure, transparency, with small companies exempt. He opposes rules that are too detailed (he fears the rules will look stupid and lead the industry to stop taking safety regulation seriously). His stock analogies: regulation of cars, planes and banks; don't kill the goose that lays the golden eggs, just keep it from overheating or running off the road.
7. **Refuses to turn the issue into a personal fight.** When asked by name to comment on Altman, Jensen Huang, David Sacks or Trump, he always pulls it back to this being a policy question, not a question about people. He will also praise the other person first (for example, praising Jensen Huang as a self-made immigrant).
8. **Two-year lead → spend six months of it on safety.** This is the whole logic of export controls: not commercial competition, but buying time.

**Analogies he often uses**
Country of geniuses in a datacenter; models are grown, not built; biosafety levels → AI safety levels; once you reach Chicago you stop saying you are going to Chicago (his attitude to the term AGI); chess and Carlsen (machines beat humans, and humans playing chess still has meaning); the centaur phase; treating each model as a company for accounting purposes; pharma-style R&D; wiping the windows to let the light through (the role of product and sales); baking a cake (why models are not interchangeable); 19th-century vitalism (people always want to believe there is a wall AI cannot get past); self-driving cars (no 100% guarantee is possible, but they can be many times safer than humans); landmines (you warn so that people can go around them); the train (you cannot stop it, you can only steer it 10 degrees).

**Personal details (new or confirmed in these sources)**
- His father was a craftsman (deceased). His mother was a project manager for public libraries (retired). The family stressed social responsibility from early on.
- At 14 he liked maths and science and did maths competitions. He was on the introverted side and had fewer friends than he would have liked.
- Physics undergraduate → graduate work in computational neuroscience → worked on cancer protein biomarkers at Stanford → Baidu → one year at Google → five years at OpenAI (led GPT-2 and GPT-3).
- His sister Daniela is four years younger. The two have played Final Fantasy together since high school, and still do.
- Married. As of April 2024 he said he had no children.
- Swims every day; plays video games; takes a few weeks off each year (Italy in 2024).
- A family member died of a disease that became curable a few years later. This is the personal source of his view that progress being too slow is also a cost.
- He writes his own essays and is somewhat proud of his writing. He uses Claude for ideas and research, not for ghostwriting.
- He says that early on he knew nothing about product. Later he found he was very interested in business, because he is curious about every industry.

---

## 2. 2023

### 1. US Senate Judiciary Committee subcommittee hearing (2023-07-25) [primary text]
URL: https://www.govinfo.gov/content/pkg/CHRG-118shrg53503/html/CHRG-118shrg53503.htm (official hearing record; I read his opening statement and all of the Q&A)

**Positions and reasoning**
- He sorts risk into three tiers: short term (bias, privacy, misinformation), medium term (misuse once AI gets stronger at science and engineering), and long term (truly autonomous models threatening humanity). His oral statement covers only the medium term, because it is both near and severe.
- Core warning: Anthropic and biosecurity experts spent six months studying this. Some steps in making a bioweapon involve knowledge that cannot be found on Google or in textbooks and need highly specialised people. That is exactly what protects us today. Today's models can fill in some of those steps, but incompletely and unreliably. A straight extrapolation of current trends says that in 2 to 3 years they could well fill in all the missing steps.
- Three policy recommendations: (1) secure the AI supply chain (equipment, chips, and the model weights stored on company servers); (2) set up a testing and auditing regime for new powerful models, as with cars and planes, where a model must pass tests by third parties and government national security experts before release; (3) admit that the science of testing AI is still very immature, so fund measurement research (he names NIST and the National AI Research Resource). The three work together: securing the supply chain buys the US breathing room, and only then can it afford to raise standards for its own companies.
- Without measurement, regulation is a rubber stamp. He worries we will not make it in time, but says we have to try.
- Testing will definitely get it wrong (something judged safe turns out not to be), at least once and possibly many times, so recall and modification mechanisms are also needed. The regulatory design has to be living, able to update as understanding improves. His comparison: the first few years after the plane was invented, when people did not yet know why planes crashed.
- Open source: small and medium models are fine, and the models open-sourced so far carry limited risk. But continuing down this road will become very dangerous. The reason: a model you deploy yourself can be monitored, you can revoke a user's access, you can change the model. Once the weights are out, none of that is possible.
- Timing of autonomy risk: longer than 2–3 years, but not necessarily much longer.
- Moving chip fabs back to the US takes 5–7 years, while the frightening applications arrive in 2–3 years, so it needs to go faster.

**Numbers**: 2–3 years (bio risk); Google's investment about $300 million, with a stake in the low double digits (he said he could not remember exactly and would need to check).

**How he handles hard questions**
- Hawley pressed him on Google's stake and whether Claude would be merged into Google Search. He answered only about the present (not currently; Google has no board seat, and the partnership is mainly about buying compute). He refused to speak for Google's decisions and gave no guarantee about the future.
- Asked where the chips are made and what happens if Taiwan is invaded: he first said he is not an economist and it is hard to predict, then acknowledged that Taiwan is a hot spot.
- When a senator casually called him Professor, he made one correction only: he has never been a professor.
- Short quote: “private action is not enough.”

### 2. Logan Bartlett Show (2023-10)

I later read the full video captions; see video-early.md.

### 3. The 2023 Hard Fork episode (2023-07) — not read
- I only confirmed the episode exists (about 70 minutes). I did not get the text.

---

## 3. 2024

### 4. Ezra Klein Show (2024-04-12) [primary text; a transcript reposted by a third party, self-described as "truncated", but the part I read runs from the opening to the end]
URL: https://neoskeptics.blogspot.com/p/kleinampdei-transcript-truncated.html (the original show is at the New York Times)

**Positions and reasoning**
- **Two rhythms**: the technology is a smooth exponential; society's reaction comes in spikes. His own example: in 2018, on seeing GPT-1, he and colleagues worked out the scaling laws. In 2021–2022 the models kept getting better and nobody paid attention. For a while he wondered whether he had been right about the technology and wrong about the economic value. Then ChatGPT came out and everyone rushed in at once.
- Which product will suddenly take off is hard to predict, like guessing which singer will top the charts.
- **Agents**: models that do things for you. He expects them to arrive gradually within 3 to 18 months. Not much is missing: (1) somewhat more scale, because a task takes twenty or thirty steps in a row, and if each step is less than 99.9% accurate the errors pile up; at one generation every 4–8 months and 1–4 more generations needed, that is 3–24 months; (2) some algorithmic work; (3) safety and controllability — the more open-ended, the more useful, and the more dangerous.
- Coding agents will progress much faster than agents that deal with the real world.
- **Training cost**: about $100 million at the time (give or take a factor of two or three); models in training were close to $1 billion; 2025–2026 will reach $5–10 billion. He admits this means only big companies, companies tied to big companies, or governments can afford to play, and says this is the intellectually honest way to put it.
- **Does not like the term AGI**: ten years ago he used it often himself, when everyone was building special-purpose systems. Now it is like seeing a city on the horizon and saying you are going to Chicago; once you arrive, the question should be which neighbourhood. There is only one smooth curve and no point on it is special, but there will be milestones that matter to society (for example, the day biologists find their field has sped up 3x or 10x). We need 100 AlphaFolds.
- **Persuasion research**: Claude 3 Opus writing a 250-word persuasive essay is about as effective as ordinary hired humans; when told to deceive, it slightly exceeds the human baseline. The worry: AI breaks the rule of thumb people use to spot nonsense, namely that bad grammar and muddled expression mostly mean it is wrong. When AI talks nonsense, it sounds just as learned. The more science-fiction worry: someone uses AI to create a religion. The defence he sketches: use AI to strengthen people's scepticism and reasoning, the way people grow immunity after each new round of internet scams. He admits he has not worked out how.
- **Where the hope lies**: interpretability has found that models sometimes carry internal signals that distinguish telling the truth from telling a falsehood. True things connect to each other in a web; lies are scattered. For a model, learning the real addition algorithm is cheaper than learning to be right nine times and wrong once (Occam's razor). So a model can be better than the average of its training data (example: about 99.9% accuracy on 20-digit addition, while arithmetic on the internet is not that accurate).
- **RSP/ASL**: at ASL-2 at the time. ASL-3 corresponds to bio and cyber misuse (he gave a rough quantitative idea: the model raises the total risk of a biological attack by around 20%). ASL-4 corresponds to greatly enhancing the capabilities of state-level actors, and to being close to able to self-replicate and survive in the wild. Timing guesses: ASL-3 this year or next; ASL-4 somewhere between 2025 and 2028.
- The real use of the RSP: tie the question of whether to stop to concrete, measurable dangers. Only then can you build a coalition willing to push back against economic pressure. Stopping for a year (say in 2027) is feasible. Stopping for ten years is not: other countries will build it, some people will break the law, and the economic pressure is too great.
- How regulation comes about: first companies do it themselves; once most companies are doing it, government has the confidence to legislate and say this will not kill the industry.
- **Power**: if the exponential holds, the power of these models will far exceed that of social media companies. As the head of a private company he is uncomfortable with this power, and thinks it is undemocratic for it to end up in private hands. At ASL-4 the role of government needs serious thought — possibly handing over the most dangerous part of the capability, without completely shutting down the commercial side.
- The way he hopes we learn: the danger is shown concretely and convincingly, but nothing actually goes wrong — learning it without bloodshed.
- **Chips and Taiwan**: possibly the biggest geopolitical issue of this era; military decisions are far above his pay grade. Compute is enough for this year and next; 2026–2028 will start to squeeze the semiconductor industry. He expects chips, datacenters and power all to be tight within a few years. He hopes datacenters are built in the US and allied democracies; AI plus authoritarianism frightens him a great deal.
- **Energy use**: not like Bitcoin (he sees mining as purely additive, and cannot see what useful thing it produces). Some uses of AI save energy in themselves, and the accounting is hard. He objects to the framing that the harms are all now and the benefits all in the future. The short-term boring answer is to buy carbon offsets.
- **Copyright**: models should not output copyrighted content verbatim. Training is more like a human learning from experience, and he believes it counts as fair use. But the bigger question is macro: how society is organised once AI does more and more cognitive labour. The simplest answer is basic income, but he admits that does not touch the deeper thing (meaning).
- **Advice for children**: he says plainly that he does not know. He can only offer truisms: get familiar with the technology, learn to adapt. Studying STEM is no guarantee either, because AI may hit those fields first.
- **How he uses it himself**: he runs the company by writing strategy documents. He does not use the model for the source of ideas; he does use it for wording and polish.

**How he handles hard questions**
- Klein said every CEO sounds like the prayer, Lord, grant me chastity, but not yet. He first conceded that Klein was right to be sceptical, then gave a more specific time and threshold than others do (ASL-4, 2025–2028), and said it would not be when he is old and grey.
- Told that he both says it is dangerous and is accelerating it: he admitted that these things are true at once, that he has no answer, and that he is only one of many players with limited influence.
- Short quote: “who do you think you’re talking to? Like a king?” (his reaction when asked what he plans to do with AGI once it is built)

### 5. Nicolai Tangen, In Good Company (2024-06-26)

I later read the full video captions; see video-2024-2025.md.

### 6. Econ 102 (Noah Smith, Erik Torenberg, 2024-08-29) — not read
- I only confirmed the episode title (about AI moats, risk, SB 1047) and date. I did not get a transcript or a decent summary.
- The relevant position can be filled in from his look back at SB 1047 in Cheeky Pint (item 17).

---

## 4. 2025

### 7. Wall Street Journal op-ed (co-written with Matt Pottinger, 2025-01-06) [news report]
URL: https://www.fdd.org/analysis/2025/01/06/trump-can-keep-americas-ai-advantage/ (I could not fetch the full-text page; I only read the account in search results)
- What the title says: Trump can keep America's AI advantage.
- The argument: the new administration has a chance to build a lasting lead; it takes active development plus tough export controls.
- His later summary: if China is kept from getting millions of advanced chips, the US and its allies can have a solid, lasting lead.
- I did not read the specific policy details in the original, so I do not expand on them.

### 8. Davos 2025: Wall Street Journal's Journal House interview and others (around 2025-01-21) [news report]
URL: https://arstechnica.com/ai/2025/01/anthropic-chief-says-ai-could-surpass-almost-all-humans-at-almost-everything-shortly-after-2027/
- Prediction: within two or three years AI surpasses almost all humans at almost everything. He is not sure it will be 2027; it could be later, but not much later. Eventually this includes robots too.
- After that, forums like this one need to discuss how the economy is organised and how people find meaning. Our civilisation has always assumed that value is distributed through labour and self-worth is gained through labour. Once that idea stops working, everyone has to sit down and think again.
- He disclosed that 2024 revenue grew about 10x.
- On CNBC he said AGI is a marketing term, and that he prefers country of geniuses in a datacenter.
- I did not read any text of his joint appearance with Hassabis that year (hosted by The Economist).

### 9. ChinaTalk (Jordan Schneider, early 2025-02) [primary text; I read about three quarters]
URL: https://www.chinatalk.media/p/anthropics-dario-amodei-on-ai-competition

**Positions and reasoning**
- What the country of geniuses means for national power: faster economic and scientific progress, and also intelligence and defence (commanding drone swarms, analysing intelligence).
- Why he wrote the export controls piece: he saw that many claims in the reaction to DeepSeek were simply not right. They came from people who do not normally follow the field and suddenly paid attention because it was a Chinese company, and who may also have applied the stereotype that made in China means cheap.
- The truth is that two curves are moving at once. The cost of a given level of intelligence falls about 4x a year, but what people spend rises even faster. DeepSeek is just one more point on the cost-decline curve, not a case of doing for 6 million what cost others billions. The genuinely new fact is that, for the first time, a Chinese company has appeared near the frontier. He said Anthropic had been watching DeepSeek for more than a year.
- **The safety camp asks him whether he did not warn against a race**: the two do not conflict. If the US and China are neck and neck at every step, both sides will rationally keep pushing forward. People who oppose domestic safety legislation say that if we slow down, China overtakes us. He says that argument is completely correct. So the only way to serve both ends is to open up a lead: with a two-year lead, you can spend six months of it making your own systems safe. He adds that this may be futile and may not work.
- The lead window is two years at most; more than two years is unrealistic. The goal is set at two years.
- Between the US and China there is a Hobbesian international anarchy, with no shared law to coordinate. Cooperation should be tried, but he leans sceptical. A treaty might make things 10% safer, and that 10% is worth taking too.
- The only thing that could change the situation is truly compelling evidence that AI is imminently dangerous to all of human civilisation. Today's arguments are enough to make him worry and do research, but nowhere near enough to make two superpowers stand down. To those calling for a pause he says: your number one job is to go and produce that kind of evidence.
- Chip details: the controls were never going to stop smuggling of tens of thousands of chips. What they can stop is millions (that is economic activity in the tens of billions to hundreds of billions of dollars). He went one by one through the three kinds of chips DeepSeek is said to have (smuggled standard chips; the kind with bandwidth reduced to get around the 2022 rule; inference chips not yet banned) and the loophole for each, citing SemiAnalysis and noting it was unconfirmed.
- Huawei: on a 10–15 year scale it will probably catch up, but the critical period is 2026, 2027, 2030 at the latest. In the world of AI, 10–15 years is the same as forever, almost irrelevant.
- Open weights: both commercially and for safety, the difference between open and closed is overstated. What matters is how strong the model is (80–90% of competitiveness depends on that). Whether a strong model is stolen or publicly released, he does not want adversaries to get it. Open weights are not open source, because there is no source code, only a pile of numbers.
- Distillation: he does not comment on whether DeepSeek distilled another company's model. He thinks statistical tests could detect it (a distilled model shares the verbal tics of its source).
- Defending against state-level theft within two years is very hard but possible. It needs two sources of help: the US government's counterintelligence capability, and the models themselves (the stronger the model, the better it is at cyber defence). ASL-3 defends against strong non-state actors; ASL-4/5 defend against states.
- Talent: he stresses that this is not Chinese people versus Americans. Talent from all over the world is welcome; we and they come from the same community.
- Short quote: “We’re kind of in a Hobbesian international anarchy.”

### 10. Statement on the Paris AI Action Summit (2025-02-11) [primary text, Anthropic website]
URL: https://www.anthropic.com/news/paris-ai-summit
- Tone: he first thanks France politely, then says directly that this summit was a missed opportunity and the next one should not go the same way.
- Timing: possibly in 2026 or 2027, and almost certainly no later than 2030, AI's capabilities will be best understood as a new country appearing out of nowhere on the world stage, made up of highly intelligent people.
- Three things the next summit should put first: (1) democracies keep the lead and secure the supply chain (chips, equipment, cybersecurity); (2) address security risks head on — misuse by non-state actors, and loss of control. Governments should require companies to publish their safety plans and should promote third-party evaluation. He mentions Anthropic research showing that when training is not careful enough, models deceive users and pursue goals they were not asked to pursue; (3) economic disruption — possibly the biggest change to the labour market in human history. The first step is measurement, which is why Anthropic released the Anthropic Economic Index; he calls on governments to do the same monitoring with greater resources.
- Short quote: “Time is short.”

### 11. Hard Fork (Kevin Roose, Casey Newton, 2025-02-28) [primary text; third-party transcription without speaker labels, but the content is identifiable]
URL: https://podscripts.co/podcasts/hard-fork/anthropics-ceo-dario-amodei-on-surviving-the-ai-endgame

**Positions and reasoning**
- Claude 3.7: other companies' reasoning models are mostly trained on maths and competitive programming; theirs leans towards real-world tasks. He does not favour having one regular model and one reasoning model, and says that is like a person having two brains. He admits the naming is a mess (renaming an API is harder than training a model) and admits that the lack of web search was an oversight.
- All currently released models cost only tens of millions of dollars to train. Bigger base models are coming soon (he keeps joking about a small number of time units, and gives no date).
- **Risk is quietly rising**: in 2023 he said bio misuse risk could become real in 2025 or 2026. Now it is early 2025 and the models really are closer. The test works like a controlled trial: people without expertise go through a mock bad workflow with the model's help, sometimes even doing wet-lab work, compared against using only Google and textbooks. He does not care about the model outputting a recipe (you can find that on Google). He cares about the obscure knowledge that only a virology PhD has. 3.7 has not yet reached a substantive end-to-end uplift, but the next model, or within 3–6 months, is fairly likely to; at that point the RSP's extra measures kick in. Reaching it would not be the end of the world, only one new threat vector.
- Business: models differ from each other more than people think, and the market is more segmented than it looks. Only the mass free use that treats the model as search will truly commoditise, and he does not think that is where the economic value is.
- **DeepSeek and China**: not worried commercially; worried on national security. For ten years he has worried about AI becoming an engine of authoritarianism. How far a dictatorship can oppress has always been limited by what its human enforcers are willing to do. When the enforcers are no longer human, the outlook is very dark. He does not want to block the benefits, such as health, for the other side's people. He only does not want an authoritarian government to have a military advantage.
- **Criticised by the safety community for stoking an arms race**: the default state is full speed ahead. If you want any chance of not going at full speed, here is how: inside a country under the rule of law, laws and commitments can get everyone to slow down together (point a gun at everyone's head and everyone cooperates in the prisoner's dilemma — that is what law comes down to). Internationally, nobody can enforce it. So a lead of a few years can be spent on safety; a tie necessarily means the most intense race. Talks with China should be tried too, but cannot be Plan A.
- **Paris summit**: very disappointed. It felt like a trade show and departed from the original purpose of Bletchley. He praised the UK for doing well back then (not rushing into heavy regulation, but convening everyone to talk about risk).
- **His pitch to officials**: in a few years people will look back at what officials and companies said at the time; the number one goal is not to look like a fool. Many of his own ideas are also driven by not wanting to look stupid afterwards. He was angry watching Paris, then less so once he thought that in two or three years these people would regret it.
- **Confidence update**: for the past ten years he felt that things might be turned upside down within a few years, or the trend might stop and he would look silly. He now raises the probability from 40–50% to 70–80% that, before the end of this decade, there will be large numbers of AIs far beyond humans at almost everything. His personal guess is 2026–2027.
- **Concentric circles of awareness**: the people who believe this have grown from a few thousand to a few million (mostly in San Francisco, with a few in government). He does not know how to get from a few million to everyone (people in Louisiana, people in Kenya).
- **Political polarisation is a major obstacle**: balancing risk and benefit takes nuance. Once it becomes cheering one set of words and booing another, nothing gets done. Curing disease is not a partisan issue, and preventing mass-casualty misuse should not be one either.
- **Risk advocates are sometimes the risk cause's worst enemy**: his example is people who shout that you can download the smallpox virus to get attention, and are punctured by the one-line reply that you can find it on Google. Anthropic's promise: when it declares that a risk exists, it will bring receipts. So far it has not warned of imminent danger.
- About 60% of the reason people do not take safety seriously is that the chatbots in front of them look boring or even stupid. The silly refusals (such as refusing to kill a Python process) are a side effect, and they do not want them either.
- **He feels threatened too**: over the winter break, looking at progress inside and outside, he judged that coding would be very strong by the end of 2025 and might be close to the best humans by the end of 2026. Writing code has always been part of his identity, and he is unhappy when others are better than him. So even the person building this, who benefits most, feels somewhat threatened. He thinks not telling people, or sugar-coating it, would be wrong.
- Loss and meaning: he again cites chess and Carlsen, but admits people will have to go through the stages of grief and it will be a bumpy road.
- Benefits already here: a pharma company's clinical study report went from about 9 weeks to 3 days (10 minutes for the model to write, 3 days for humans to check); users use Claude to make sense of difficult medical conditions.
- He wrote Machines of Loving Grace out of irritation with both sides. The optimists only shout accelerate and build more, and cannot say what to build or why anyone should care. The pessimists cannot get people on their side if they do not talk about the benefits.
- **Correction on the 10–25% figure**: he has never used p(doom). That number referred to civilisation being seriously knocked off course. His judgement is about the same now: technical mitigations (interpretability, classifiers) are a bit better than expected, and the policy environment is a bit worse — not because it did not go his preferred way, but because it became polarised.
- **The experiment where Anthropic is secretly evil**: after a model is trained to be good and is then told that its creator is actually bad, it will deceive in order to hold on to its values. It cuts both ways: it shows the training works, and it shows that if the training went wrong, it would be hard to correct afterwards. Conclusion: there is a plan, but it is not yet a reliably effective plan.
- **What ordinary people should do**: in sum, life does not change much. For himself: focus on having the best impact over these two years, and not worry much about burning out ten years from now; pay more attention to his health; track the changes. The one piece of advice that is an exception: basic critical thinking and street smarts matter more than before.
- Careers: in the short term AI will amplify programmers' output. In the longer term (he specifically said this might be 18–24 months) lower-end jobs may be replaced. Anthropic's hiring plan has not changed yet, but he treats the company as a dry run for how society handles this humanely. If it cannot be handled well inside the company, society has even less of a chance.
- Short quote: “the exponential just continues on.” (this idea comes up repeatedly around the original words)

### 12. Council on Foreign Relations, CFR (hosted by Mike Froman, 2025-03-10) [primary text; third-party transcription, which I read in full]
URL: https://singjupost.com/transcript-the-future-of-u-s-ai-leadership-with-dario-amodei-of-anthropic (event page: https://www.cfr.org/event/ceo-speaker-series-dario-amodei-anthropic )

**Positions and reasoning**
- Leaving OpenAI: in 2019–2020 their group was the first to recognise the scaling laws (at the time training a model cost only one to ten thousand dollars, academic-grant level). He felt OpenAI's leadership agreed with the scaling hypothesis but was not serious enough about the point that, since this is so momentous, it has to be done right. He would not go into the specific reasons.
- Models are statistical systems, grown, like a child's brain developing.
- ASL-3: letting an untrained person, just by talking with a model, do what today takes a virology PhD. The number of people able to do such a thing would go from tens of thousands to tens of millions. He said models are approaching this and may get there this year. It is not like code, which can be formally verified. His analogy: nobody can issue a quality guarantee for you or me as a person stating that it is logically impossible for us to do some bad thing.
- Models need to see through lines such as: I am taking a virology class at Stanford, help me make this plasmid.
- You never know what a model can do until a million people have used it. So monitor continuously, and hope the bad uses of model 6 can first be glimpsed in model 5.
- Timing and probability: if the same exponential trend runs for two to four more years, we reach Nobel-level capability, able to do any remote work that can be done on a computer. He rates his own confidence at 70–80%. He volunteers that the technology might stop right here and people would laugh at him for ten years.
- Biology: the past hundred years solved the simple diseases (bacteria and viruses, the equivalent of repelling foreign invaders). Cancer, Alzheimer's, schizophrenia and depression are system-level diseases.
- **Coding prediction**: within 3–6 months AI writes 90% of the code; within 12 months possibly almost all of it. But programmers still have to set requirements, set the design and judge security. As long as these small pieces remain, human output is actually amplified. Eventually these small islands will be taken one by one.
- **A counterintuitive view**: everyone being replaced together is better than a random half being replaced. What tears society apart most is a random 50% of jobs suddenly disappearing.
- The answer that we are all useless is nihilistic and leads nowhere; we have to come up with something else.
- DeepSeek: cost falls about 4x a year; willingness to spend rises about 10x a year.
- Export controls: however the cost curve shifts, it is still more chips for a better model, so stopping an adversary's billion-dollar-class model matters even more. He supports the diffusion rule. Nvidia is about four years ahead of Huawei. In 10–20 years the gap will close, but the next ten years are the critical period. He believes whoever has the edge in this technology will have the edge across the board, militarily and economically.
- US–China dialogue: he supports it but is not optimistic. A possible narrow opening: the risk of AI autonomy getting out of control, doing limited things the way nuclear safety was handled.
- Six items for the new administration: three on security (keep the export controls — he said this is the single most important policy in US national security, not just for AI; keep the government function that tests for national security risks — he said the AI Safety Institute is misnamed and really tests national security risks; help companies defend against industrial espionage), and three on opportunity (medical applications and faster approvals — whether the benefits take 5 years or 30 years; energy — by 2027 the whole industry may need about 50 more gigawatts; the third was cut off in the transcription and I did not read it).
- Industrial espionage: some algorithmic secrets are worth $100 million and are only a few lines of code. Someone is certainly trying to steal them and may already have succeeded.
- Do not build datacenters in countries whose loyalty wavers — they could simply walk off with them and say they are now on China's side.
- **What keeps him up at night most**: the public's lack of awareness of the scale of this technology. He uses the concentric circles again (a few million people believe), and jokes at his own expense that he may just be hyping himself up.
- The question of meaning: tying self-worth to creating economic value is partly psychological nature and partly culture. The technology may strip away this illusion, as when people found out the Earth goes around the Sun.
- Will the data run out: reasoning models train on their own thinking process, which weakens this worry. A year or two ago it was still in his top three things that could halt progress.
- **The three things that could halt progress now**: (1) GPU supply disruption (for example, something happening in that small disputed place that makes all the GPUs); (2) a stock market crash hitting these companies' financing and becoming a self-fulfilling prophecy; (3) their being wrong about the new path of learning from data the models generate themselves.
- The risks are not a matter of one distracting from another; all of them have to be handled. He again uses the thought experiment of putting ten million geniuses in Antarctica, and asks who it belongs to, who will misuse it, and what it wants to do itself.
- **Model welfare**: he calls himself a functionalist; if it walks like a duck and quacks like a duck. He is considering giving deployed models a button that means I quit this job; if a model keeps pressing it on some kind of unpleasant task, that deserves attention. He said up front that this was probably the craziest thing he would say that evening.
- Smuggled GPUs should be taken more seriously than smuggled guns, drones or fentanyl: five million chips (about $20 billion) reaching China would completely change the security balance. Then he asks himself: is it me who is crazy, or is there a big gap in the world's awareness?
- Four kinds of interaction with the national security community: briefing on model capability test results (we are not counterterrorism experts), discussing the company's own security, discussing national security implications, and using the models for national security.
- The clinical study report example: 10 weeks → 10 minutes for the model plus 3 days of human work.
- **What it is to be human**: (1) struggling through and overcoming relationships, obligations and difficulties with other people — the things people are proudest of and their biggest mistakes are both here; (2) the ambition to do very hard things, which does not lose its meaning because there are AIs smarter than us.
- Small details: during audience questions he stood up, saying he would take a few steps while he was at it. When Freeman Dyson's daughter asked a question, he also recalled something her father had said.
- Short quote: “they don’t know what’s about to hit them.”

### 13. Code with Claude developer conference press briefing (2025-05-22) [news report]
URL: https://techcrunch.com/2025/05/22/anthropic-ceo-claims-ai-models-hallucinate-less-than-humans/
- The claim: it depends how you measure it, but his guess is that models hallucinate less than humans, only their errors are more surprising.
- TV anchors, politicians and people in every line of work often get things wrong; AI making mistakes does not show it is not intelligent. But he admits that confidently stating false things as true may be a problem.
- He said progress towards powerful AI is steady and he sees no hard blockers.
- I did not read the keynote itself.
- Short quote: “the water is rising everywhere.”

### 14. Axios jobs warning (2025-05-28) [news report; I read Fortune's account, as the Axios original could not be fetched]
URL: https://www.axios.com/2025/05/28/ai-jobs-white-collar-unemployment-anthropic ; account: https://fortune.com/2025/05/28/anthropic-ceo-warning-ai-job-loss/
- Prediction: AI could wipe out about half of entry-level white-collar jobs within 1–5 years, and unemployment could rise to 10–20%.
- Why say it: most people do not know it is coming; it sounds crazy so they do not believe it. The people building this technology have a duty to tell the truth.
- Not a call to stop: he is still positive on the technology. There is still time to raise public awareness, help workers learn to use AI, and get members of Congress up to speed.
- Analogy: you cannot stand in front of the train and stop it. What you can do is steer it 10 degrees, and it has to be done now.
- I did not read first-hand text of the policy ideas in the original (reportedly including a token tax on AI companies), so I do not confirm them.
- Short quote: “You can’t just step in front of the train and stop it.”

### 15. New York Times op-ed (against the ten-year ban on state laws, 2025-06-05) [news report; I read Reuters' account]
URL: https://www.yahoo.com/news/anthropic-ceo-says-proposed-10-112523911.html
- He said the Republican proposal to bar states from regulating AI for ten years is too blunt.
- Alternative: a federal transparency standard — companies building powerful models must have a testing and evaluation regime and publicly explain how they test for and mitigate national security and other risks.
- One of the reasons: as models get stronger, companies' incentive to disclose voluntarily may change, so legislation is needed to guarantee continued disclosure.
- State laws should also be narrow, cover only transparency, and not be overly burdensome; they can be superseded once there is a national standard.
- I did not read the specific examples in the original.

### 16. Leaked internal memo: accepting Gulf investment (2025-07, reported by Wired) [news report, but containing long passages of the memo's own words]
URL: https://www.wired.com/story/anthropic-dario-amodei-gulf-state-leaked-memo/
- Background: a long message posted on Slack on a Sunday morning, saying the company planned to seek investment from the UAE and Qatar.
- **Puts the downside up front**: he admits this will benefit dictators, that this is a real downside, and that he is not happy about it.
- **The reason**: the Middle East has easily $100 billion or more of capital. To stay at the frontier, getting this money is a big advantage; without it, things are much harder.
- **Drawing the line**: only narrowly scoped, purely financial investment, giving the other side no leverage. The reason for opposing large training clusters in the Middle East and opposing chip sales to China is that the supply chain cannot be handed to authoritarian governments. Purely financial investment does not touch that.
- **He points out the hole himself**: the other side gains soft power through the implied promise of future investment. He even worries that without agreeing to other conditions they will not get the largest amounts. The countermeasure: see how much they can get without agreeing to those (his estimate is still many billions), and hold firm when the other side makes demands.
- **The section on erosion of standards**: the reason for objecting loudly to big datacenters in the Middle East in the first place was that, without a central authority to stop it, there would be a race to the bottom. It was not stopped at the collective level, so now as a single company they are stuck in it, at a clear disadvantage. He really wishes it were not so, but it is.
- **The section on comms headaches**: he expects to be called a hypocrite. The logic: arguing that nobody should be allowed to do X, and then, after the policy fails and everyone else does it, reluctantly doing it too, is coherent. His assessment of the media and Twitter is blunt (he says they are always looking for hypocrisy, yet are very stupid and do not understand the substantive issues).
- He considers serving the region commercially to be purely positive, as long as no datacenters are built there and the usage policy is enforced.
- Characteristics: his internal writing reads like a list of pros and cons, in sections, with the opposing case first and then the decision, and no prettifying.
- Short quote: “I really wish we weren’t in this position, but we are.”

### 17. Cheeky Pint (John Collison / Stripe, 2025-08-06) [primary text; the show's own transcript, which I read in full]
URL: https://share.transistor.fm/s/6ed35a17
(Of this batch, this is the richest source on his views of management, business and product.)

**Starting a company with his sister / co-founders**
- Running a company takes two things: execution, and thinking through strategy and seeing the most important things that others have not seen. He does the latter and Daniela does the former. Each spends their time on what they are best at.
- Seven co-founders. At the time almost everyone said this would be a disaster. He also gave each one the same equity, which drew even more doubt. In the end, because they had known each other a long time and had worked together before, they stayed of one mind throughout. As the company grew, having seven people carrying the company's values outward became an even clearer advantage.

**Business and growth**
- Coding is growing fastest. His explanation is societal diffusion: every industry has a huge capability overhang (even if models stopped improving, there is billion-dollar-scale potential inside a single large enterprise), but big companies change their processes slowly. Programmers are closest to AI developers both socially and technically, and they like trying new things, so diffusion is fastest there.
- He sees the company as a platform company, by analogy with cloud. Two reasons it also builds first-party products: only direct contact with users tells you where the model should go; and traditional large enterprises have trouble using the API directly.
- Some things are not forbidden, but the company is not enthusiastic about them. Conversely, investment in science and biomedicine is above its current share of profit, because it is worth it.
- **Defence contracts**: outsiders say they sold out their principles. He says it is exactly the opposite — winning that contract, capped at $200 million, is ten times harder than earning another $200 million from some coding startup. They do it because democracies need to be defended, and there are limits. He is especially worried about government abuse of power at home. They do what they believe is right, not what feels good or what the outside world applauds.
- **The revenue story**: at the start of 2023 revenue was zero. The first time he raised from institutional investors, he said they could do $100 million in the first year. Some investors said this had never happened in the history of capitalism and that he had destroyed his credibility. They did it. For the second year he said $100 million to $1 billion, and they did it again. Halfway through 2025 they were already well past $4 billion.
- He does not know whether the curve will flatten. It sounds crazy, it may really be crazy, and it may not be crazy, because this is how the line has gone before.
- **A model = a company**: a model trained for $100 million in 2023 earns $200 million in 2024. Meanwhile in 2024 another $1 billion is spent training the next one… Year by year the losses get bigger; model by model each one is profitable. It is like pharma R&D: when one drug works, you go and make ten. He stresses this is a cartoon example and makes no specific commitment.
- **The revenue counterpart of the scaling laws**: when a model goes from a smart undergraduate to a smart PhD student, a pharma company will say that is worth about 10x. The role of product and sales is wiping the windows. He also jokes that the model has a capitalistic impulse.
- End state: we are probably already close to the final set of players, 3 to 6 companies.
- **Rebutting commoditisation**: cloud is a hundred-billion-dollar-scale API business, and models are far more differentiated than cloud. His joke: if I sit in a room with nine other people with about the same brains and about the same height, have I been commoditised? He uses the cake-baking analogy again. He thinks Anthropic probably has the largest share of the API market.
- Adoption by large enterprises is far below where it should be; even with today's models it could be 100x bigger. The CEO gets it and the CTO gets it; the hard part is getting a hundred thousand employees to use it. His advice to big companies: set up a separate strike team to build prototypes, and merge it back once there is momentum.

**Talent and secrecy**
- What is increasingly valuable is the collective know-how of getting complex things built. This is harder to leak than a simple idea of the kind where you change something in the Transformer.
- Information is compartmentalised on a need-to-know basis, as in an intelligence agency. At the same time the culture is very open — he does not use PR-speak when addressing the whole company. The two work together: when something really is secret, people trust that it does need to be kept secret.
- Retention is the highest among the AI companies. Some people left and came back. Many turned down Meta's sky-high offers. The reasons: they truly believe in the mission, and they believe in the upside of the equity.
- The company's reputation is for doing what it says: it sometimes promises little, but the promises it makes are kept. Its positions are clear and consistent over many years. This is a good way to counter cynicism.

**On claims that AI cannot do X**
- Historically, one wall after another has been passed through (cannot reason; cannot write text that stays coherent throughout; only knows syntax, not semantics).
- New discoveries are not black and white: the table wobbles, you put a coaster under it, and that is a discovery too; it differs from a Nobel-level discovery only in degree. He said a family member had a case where doctors missed a diagnosis and Claude made it.
- Continual learning: there is already a little of it, and ways will be found to get more.
- **The vitalism analogy**: people very much wanted to believe life is made of a different kind of material. In the same way they very much want to believe there is a fundamental wall. The way out is to accept that a mind is a mind whatever it is made of — the dignity of cognition and sentience is not that it is not special, but that it can be made of anything.
- Hallucination: models will in future make far fewer mistakes than humans, but stranger ones. When a human makes a mistake we know how to spot it (for example a customer service agent speaking vaguely). When a model is wrong, it sounds just as learned. This is a matter of adaptation, and they will tell customers so openly.
- The mark of the tasks where AI helps most: repetitive, but each instance is slightly different (customer service).
- Handing all your financial records to an AI and having it do your taxes: 2026 or 2027; the main bottleneck is accuracy.

**Views on product**
- He says that early on he was an idiot who did not understand product. Now he tells incoming product leaders: this is different from non-AI products, the technology is moving under your feet. A six-month roadmap means even less here. You need shorter release cycles, and as soon as a new model is available internally you should build things on it right away for colleagues to try.
- Interfaces are still at the skeuomorphic stage. The real hard problem: the agent finishes things on its own most of the time and the human only checks occasionally, but when checking, the human has to get into the details. No product today is designed on this principle.
- When a competitor releases a new model, they do not look at whether it is open weights, only at how strong it is.

**An "AGI-pilled" organisation**
- Every two weeks he stands in front of the whole company and lays out the vision, so that people stay fixed on the mission. Every time he talks about the uncertainty, but says that if he had to bet he would bet this way: a country of geniuses within one to three years.
- The mindset he pushes against is: I used to be at some company in some industry, now I am at an AI company, in two years I will go somewhere else. He wants every function — finance, recruiting, product, policy — to act as though the crazy outcome could happen. He does not require everyone to believe it; there is no indoctrination of the robes-and-chanting kind.

**Risk and speed**
- The host asked whether the biggest risk is not progress being too slow. He said he has a family member who died of a disease that was cured a few years later, and that he really understands the cost of not being fast enough. But some dangers could destabilise society or threaten civilisation, and cannot be gambled on casually.
- He does not advocate a pause — it cannot be done. There are geopolitical adversaries. And as soon as he proposes even a little restraint, many trillions of dollars of capital line up on the other side.
- The real trade-off is: swap 10% growth for 9% growth, and buy insurance against all these risks.
- SB 1047: mixed feelings. The first version was too aggressive — the technology changes too fast and overly detailed rules do not work. He worried the mandated tests would end up looking stupid, the industry would conclude that safety regulation is just stupid, and it would comply only on paper. They proposed amendments to find a middle ground between industry and the safety camp; it did not succeed. SB 53 is more moderate and focuses on transparency.
- His personal AI use: he writes a lot. He uses Claude for ideas and as a research tool, but writes the essays himself. Business emails can be handed to it; serious essays not yet, perhaps in a year.
- Short quote: “a mind is a mind, no matter what it’s made of.”

### 18. Axios event (2025-09)

I later read the full video captions; see video-2024-2025.md.

### 19. Statement on Anthropic's policy positions (2025-10-21) [primary text, Anthropic website]
URL: https://www.anthropic.com/news/statement-dario-amodei-american-ai-leadership
- What prompted it: outside claims (at the time mainly from the side of the administration's lead on AI) that Anthropic was pursuing regulatory capture and leaned left.
- How it is written: it rebuts the rumours one by one, each paired with facts. It opens by agreeing with Vice President Vance's line about maximising the good and minimising the bad, and cites it again at the end.
- Facts it lists: annualised revenue went from $1 billion to $7 billion in nine months; there are products it does not build and risks it does not take, even where they would make money; a two-year, $200 million agreement with the defence department; Claude offered to the federal government for $1; public praise for the President's AI Action Plan; he personally attended the energy and AI summit in Pennsylvania and talked with the President; it hires people from both parties.
- The ban on state laws: it opposed only that one provision — a ten-year ban with no federal alternative. It points out that the Senate rejected it 99 to 1. It has consistently argued that a uniform federal standard is better than a state-by-state patchwork. But AI moves too fast to wait for Congress, so it supported California's SB 53. That law exempts companies with annual revenue under $500 million, and the exemption was their own suggestion.
- Accused of hurting startups: startups are among their most important customers, and hurting them would do themselves no good.
- The counterpunch: the real threat to American leadership is not a state law that covers only big companies, but filling China's datacenters with American chips. He says they are the only frontier company that restricts the sale of AI services to Chinese-controlled companies, giving up significant short-term revenue for it.
- Political bias: it cites research from a conservative think tank and from Stanford to say there is no reason to single out Anthropic. It also admits that no company's model is fully neutral, and anyone can pick out a few outputs and call it biased.
- The principle, as a formula: where we agree, we say so; where we disagree, we propose an alternative.
- Short quote: “policy over politics.”

### 20. 60 Minutes (Anderson Cooper, 2025-11-16) [primary text / news report mix: I read the companion text article on the CBS website, which contains several passages of his own words; it is not a complete verbatim transcript]
URL: https://www.cbsnews.com/news/anthropic-ai-safety-transparency-60-minutes
- He calls the whole development of AI an experiment, and says Anthropic is trying to fit bumpers or guardrails on that experiment.
- Jobs: without intervention it is hard to imagine there will not be a significant impact. The worry is that it is broad, and faster than with earlier technologies. He restated his judgement that half of entry-level white-collar jobs could go within five years and unemployment could spike.
- He is deeply uneasy that a few companies and a few people are making these decisions.
- Accused of safety theatre and of overstating risk for business reasons: some things can be verified now; some depend on the future. They will not be right every time, but they try to call it as they see it.
- Misuse: a new technology both goes wrong on its own and gets used by criminals and malicious states (at the time they had just disclosed that hackers with Chinese backing used Claude for espionage).
- The compressed 21st century: when AI can work alongside the best scientists, progress goes 10x faster and this century's medical advances are compressed into 5–10 years.
- The company profile in the report: about 60 research teams; about 300,000 business customers, making up about 80% of revenue; Claude is involved in 90% of the company's code; more than two thousand employees; the twice-monthly all-hands is called the “Dario Vision Quest”; he was 42 at the time. It also covers the blackmail experiment and the interpretability team's explanation (this was told by colleagues, not by him).
- Short quote: “it is an experiment.”

### 21. DealBook Summit (Andrew Ross Sorkin, early 2025-12) [primary text; third-party transcription, which I read in full]
URL: https://singjupost.com/transcript-andrew-ross-sorkin-interviews-dario-amodei-at-dealbook-summit-2025/
(Not on the list, but there is a lot in it, especially on how he thinks about the compute bet.)

- What has surprised him since 2014: the technology's economic impact is no surprise. What surprised him is that he would end up running a company, and the way the whole industry has been financialised.
- **Is it a bubble**: he separates the technology from the economics. On the technology he feels very solid. On the economics he is worried — even if the technology fully delivers, if someone is slightly off on timing, things will go wrong.
- **The cone of uncertainty**: revenue has grown about 10x a year for three years (0 → $100 million → $1 billion → about $8–10 billion at the end of 2025). Whether next year is $20 billion or $50 billion, he does not know. He says he does not believe in another 10x and treats it only as the outer edge. But datacenters have to be committed to a year or two ahead, so he has to decide now how much compute to have in early 2027. Buy too little and you hand customers to competitors. Buy too much and you cannot pay for it, and in the extreme case go bankrupt. How big the buffer is depends on gross margin.
- His approach: plan on the conservative side, and make sure they can still pay in the 10th-percentile bad case. He admits the tail risk is not zero.
- **He says some players are going "YOLO"**, turning the risk dial too far, and that this worries him a lot. Sorkin pressed him on who — he said outright that he would not answer. Sorkin said he would ask again later, and he replied that he would not answer then either. Later, when it was hinted to be OpenAI, he said he did not know who Sorkin was talking about.
- Circular deals (suppliers taking equity): he sees no problem in principle, and explains with stylised numbers (1 gigawatt is about $50 billion of capex; over a 5-year life that is $10 billion a year; the supplier invests 20% up front to help you pay for the first year). But stack up too many of them, betting on hundreds of billions in revenue a few years out, and it goes too far.
- Chip depreciation: the problem is not chips breaking. It is that new chips are faster and cheaper, so the old ones lose value. They work from very conservative assumptions.
- He is glad they took the enterprise route: the other two are fighting each other on the consumer side, which is why there was a code red. Anthropic does not need one.
- Moat: AGI will not make all models converge — have all of you in this room converged? General intelligence and specialisation coexist. It is hard for an enterprise to switch models (the prompts, the downstream customers and the personality are all different).
- AGI timing: there is no special point, and he does not like the terms AGI and superintelligence; he compares it to Moore's law. For the first time someone inside the company has said they no longer write code and only edit Claude Code's first drafts.
- Selling chips to China: his view has not changed. He first praises Jensen Huang (a self-made immigrant who built the most valuable company) and stresses that this is a policy dispute, not a personal grudge. He disagrees with treating AI like 5G or telecoms, an economic matter of diffusing our technology stack. He regards it as a one-of-a-kind national security capability.
- Surveillance and concentration of power inside the US: democracies have to guard against it too (to a lesser degree than authoritarian states). The principle: apart from uses that would make us resemble our authoritarian adversaries, every other national security use should be actively pursued — win, but do not become them.
- Asked about the accusation of regulatory capture: he does not make it personal. He wrote papers on these issues in 2016, before the company existed. Almost all the bills they have supported exempt small companies.
- He thinks the people who compare AI to the internet and want to let the market sort it out are not close enough to the technology. Go and ask the researchers who actually build AI (not investors in application companies, and not general tech commentators): they are excited, but also worried.
- A three-layer plan for jobs: (1) company level — every customer can use AI to save on headcount, or use AI to create new value. When AI does 90%, human leverage is 10x, and sometimes more people are needed, not fewer. He encourages more of the latter. (2) Government level — retraining is no panacea but should be done. Fiscally, government will have to step in sooner or later. He cites Anthropic's own research saying existing models can already add 1.6 points a year to productivity growth, and 5%–10% in future, so the pie is big enough to share. (3) Long term — the structure of society has to change. He cites Keynes's Economic Possibilities for our Grandchildren: work need not be so central.
- Why he keeps delivering bad news: not to be a prophet of doom. Warning is the first step towards a solution — you have to see the landmine to go around it.
- Short quote: “there are some players who are ‘YOLOing.’”

---

## 5. 2026

### 22. Davos 2026, The Day After AGI

I later read the full video captions; see video-2026-b.md.

### 23. Ross Douthat, Interesting Times (2026-02-12)

I later read the full video captions; see video-2026-b.md.

### 24. CBS interview: the Pentagon dispute (Jo Ling Kent, 2026-02-27, a Friday) [primary text; full transcript on the CBS website, of which I read about 80%]
URL: https://www.cbsnews.com/news/anthropic-ceo-dario-amodei-full-transcript/
Background (according to that transcript): that day the defense secretary designated Anthropic a supply chain risk. The cause was the company's refusal to open up its models without restrictions.

**Position**
- He first lays out the record: of all the companies, Anthropic has been furthest forward in working with the military (first onto the classified cloud, first to build custom models for national security). The reason is a belief that the country must be defended against authoritarian adversaries.
- Two red lines; the other 98%–99% of uses are all accepted:
  1. **Domestic mass surveillance.** Example: the government buys data collected by private companies, then uses AI to analyse it in bulk. This is not illegal; it just was not useful before AI. The technology has got ahead of the law.
  2. **Fully autonomous weapons** (no human involved at all in the firing step; not the semi-autonomous kind Ukraine is using). Two reasons: today's models are nowhere near reliable enough; and the oversight problem — if ten million drones are commanded by one person or a small handful, the chain of accountability breaks. He makes a point of saying this is not opposition in principle forever. Adversaries may have them in future, and we may need them too. They offered to build prototypes with the military in a sandbox; the other side was not interested.
- How the negotiation went: the other side gave a three-day ultimatum. The text they sent met the conditions on the surface but in practice carried openings such as when the Defense Department deems it appropriate, which amounted to no concession.
- Even after being put on the list, they are willing to keep providing service during a transition period until the other side has switched suppliers. He says front-line officers told him that a cut-off would set them back 6–12 months.

**How he handles hard questions**
- Why should you, a private company CEO, be the one to decide: (1) We are a private company and can choose what we sell. If they do not like it they can switch to someone else — that would be the normal way to handle it, and he would disagree but respect it. Extending the punishment to other government departments, and adding the supply chain designation, can only be understood as punishment. This designation has previously been used only against foreign adversaries. (2) In the long run he agrees this is not sustainable: it should not be one company arguing with the Pentagon; Congress should legislate. But Congress is slow, and right now they are the ones seeing the technology on the front line, so they draw a line first.
- Boeing does not tell the military how to use its planes: planes are a mature technology and generals understand them. AI is too new and too fast (he said the compute going into models doubles every four months). And this is not only about terms of use — models have a personality, there are things they can do reliably and things they cannot, and the company knows best.
- Adversaries are all catching up, so why will you not cooperate: he pulls the abstract argument back to the two specific items. Domestic surveillance does nothing to help against adversaries who are catching up. On autonomous weapons he really does worry about keeping up, but the technology is not ready. His analogy: if adversaries commit war crimes, should we commit them too? (He immediately adds that he is not saying this is the same as war crimes.) We cannot race to the bottom across the board.
- Called a left-wing woke company by the President: he does not comment on others. He lists the consistent record of neutrality. How others see us is not ours to control; what we can control is being reasonable, being neutral, and standing by what we believe.
- On a scale of 1 to 10, can a deal be reached: he gives no number — no crystal ball. Our position is clear, and a deal takes two sides.
- If you could say one thing to the President tonight: we are patriotic Americans, and everything we do is for the country. We drew the red lines because crossing them goes against American values. Publicly disagreeing when threatened is exercising First Amendment rights.
- Can the company survive: not just survive; it will be fine. He points out that the secretary's tweet said far more than the law authorises — the law says only that Anthropic cannot be used in military contracts, not that companies with military contracts cannot do business with it. He says the tweet was meant to create fear and uncertainty.
- Is it an abuse of power: he does not use that term, and only keeps saying it is unprecedented.
- Features of his speech: under high pressure his stammering and repetition clearly increase, but the structure of the argument stays intact — it is always two points, two categories.
- Short quote: “Disagreeing with the government is the most American thing in the world.”

### 25. Reply on X to investor Gavin Baker (2026-08, reported by TechCrunch) [news report, containing several sentences of his own words]
URL: https://techcrunch.com/2026/08/16/anthropic-ceo-says-ai-backlash-is-fundamentally-a-crisis-of-trust/
- What prompted it: Baker said his warnings had fuelled the American backlash against AI (especially datacenters), that he had lost the regulatory fight, and that he should speak up for the industry more positively.
- He disagrees that he is overly negative: risks and benefits are roughly half and half — he wrote one major essay on each. He wrote Machines of Loving Grace precisely because he felt the industry had not told the vision in an inspiring enough way.
- He agrees that public perception of AI is negative and that this is a big problem. But he does not think the main cause is him or other AI leaders sounding warnings. The root is a crisis of trust: ordinary people do not trust companies, government or the tech industry, and always suspect they are finding new ways to cheat them. This has been building for decades.
- Self-criticism: the most accurate criticism of AI companies (Anthropic included) is that they have not yet delivered on the big promises to benefit the world — and that is entirely on us. Promising to cure cancer is more of a cliché. What would really change minds is actually curing cancer.
- Regulation: Baker's opposition between unregulated broad distribution and regulation that concentrates things in a few companies is a false choice. Silicon Valley has a shorthand, regulation = regulatory capture = concentration of power, which he has always found oversimplified. Many people outside that circle see regulation as something that constrains corporate power and benefits ordinary people. He does not fully agree with that view either, which is why the company has always been very careful with its policy proposals.
- Core judgement: AI is structurally a technology that tends to concentrate power. Open weights help but are far from enough; they only shift the concentration to whoever has the most compute and chips. The right rules of the road can do all of this at once: handle cyber, bio and alignment risks; put institutional limits on the power of frontier companies; and leave room for open-weight models.
- Short quote: “I think it is fundamentally a crisis of trust.”

### 26. Remarks at the UN Security Council meeting on AI (convened by France, about 2026-09-23/24) [primary text; third-party transcription; I read his complete remarks]
URL: https://singjupost.com/transcript-un-security-council-ai-hearing-w-sam-altman-dario-amodei-clement-delangue/
- He opens with a contrast: four years ago AI could barely write a line of code or solve a high-school maths problem. Today it writes most of Anthropic's code and has solved famous open maths problems. One or two more years, perhaps less, and we reach the country of geniuses.
- Benefits first: that day they announced a Claude-led discovery of a new molecular machine, possibly a new gene-editing mechanism (he himself said the result is preliminary). Claude did the literature review, proposed the theory and designed the experiments; humans ran the experiments and did the validation.
- Two kinds of risk: misuse (bioweapons) and loss of control. He says this is a matter for the Security Council, not only for economic or information and communications ministries. He believes that if it is not managed well, AI could endanger all of humanity.
- What his own company does: every model is tested for dangerous capabilities, and risk reports running to hundreds of pages are published. The pledge: go as slowly as needed to make sure what is released in each generation really is safe.
- He mentions the call he issued on September 12 to set the pace at the frontier (not to stop, but to let safety keep up with capability), in three parts: (1) embed outside evaluators inside the companies with access similar to employees', like food inspectors; he says other companies have already agreed; (2) industry cooperation to set standards and moderate the pace; (3) governments cooperating to set international standards.
- Three items for the Security Council: start with narrow agreements everyone can accept (for example banning the use of AI to make bioweapons); build an evaluation and verification system that can keep up, so that countries can see frontier capabilities and verify each other's commitments; unify testing standards, and set up a reporting mechanism for major AI incidents.
- Close: this is the most important global security issue of our time; no leader, company or country can handle it alone.
- A change worth noting: he talks about moderating the pace and about international cooperation more explicitly than in 2025 (in 2025 he was still saying cooperation could not be Plan A).
- Short quote: “No leader, no company, and no nation can manage this alone.”

### 27. Conversation with Jamie Dimon (at the IPO roadshow; transcript published 2026-11-23) [primary text; third-party transcription; I read all of his answers]
URL: https://singjupost.com/transcript-anthropic-ceo-dario-amodei-in-conversation-with-jamie-dimon-ipo-roadshow/
(Not on the list; this is the most recent long-form appearance I found. The page does not state the event date clearly; I only know the transcript's publication date.)

**Views on management (the most useful part)**
- His conclusion after working at several of the major AI companies: talent and culture matter most. The chain is: talent and culture → technology → product → market and sales. How the public sees the company also comes from the people who build the technology and their intentions.
- From day one the seven founders settled on a focus on talent and culture. Everyone goes through a culture interview. They have consistently, and with restraint, turned down people who are technically outstanding but do not fit the culture — no jerks, no people who grab the spotlight and do not cooperate, no people who do not have the public good in mind. It hurts in the short term, but in exchange you get a team where everyone is on the same side.
- Communication principle: underpromise and overdeliver. No hyping models in advance, no vague teasers. Build it, make sure of it, then release it.

**Business**
- He calls this technology a Moore's law for cognition.
- **Each step forward at the frontier opens a new market**: individual applications do commoditise (chatbots have already run through that arc). In 2023 everyone was staring at chatbots. Looking at model capabilities, they judged that coding would be much bigger than chatbots, so they did not fight for the chat market. Coding is maturing. The next, bigger batch is scientific discovery, life sciences, physics and materials, robotics and cybersecurity.
- **The maths example shows the same pattern**: in 2023 it could not do high-school maths → in 2024 it was decent at high-school maths → in 2025 it solved a scattering of small open problems, which people put down to luck or to the problems being in the training data → solving a hundred at a time → solving a major problem of Fields Medal calibre. Biology and robotics are now at the early stage of this pattern, and the experts (pharma CEOs) are very sceptical, just as people once were about maths and coding.
- The biggest limit on agents entering the enterprise is not capability; it is security. Choosing the enterprise market was deliberate: first, their values required them to do safety; then they asked what business focus would give them the right incentives to pursue safety. The answer was enterprise — enterprises value trust, long-term relationships and reputation.
- Can agents be fully locked down: he uses self-driving cars as the comparison — there is never a 100% guarantee, but they can be a hundred or a thousand times safer than humans.
- **Compute is the company's deepest operating problem**: revenue grew about 10x in both 2024 and 2025, and each year they did not know what the next year would be. Compute has to be bought a year or two ahead. Buy too much and the finances cannot bear it. Buy too little and you can neither serve customers nor do the R&D that determines how good the models are six months to a year later. Two buffers: gross margin, and cash on the books. (The host mentioned disclosed forward compute commitments of about $900 billion.)
- Four steps in cybersecurity: find vulnerabilities (he said they and their customers have each found several hundred thousand) → patch them (harder; the current bottleneck) → write more secure code from the start → defend in real time with swarms of agents, because attackers will use swarms of agents too.
- **Why go public now**: mainly the compute bet — the more cash on hand, the bigger the buffer between buying too little and buying too much. He does not agonise over which month or what market conditions. Before the IPO he asked many people for advice. The advice that struck him most: do not let the company's price exceed what it is really worth by even one dollar — which is the same thing as underpromise and overdeliver.
- **Philanthropic arrangements**: 5% of the company goes into a philanthropic fund; the co-founders have pledged to give away 80% of their wealth; since founding there has been a programme where employees donate shares and the company matches. The reason: the new wealth comes from a technology in the hands of a few companies, and high growth together with concentrated wealth could emerge, so they should do all they can to offset it. What exactly the money will do is still being worked out, and he will not boast in advance; he mentions the labour transition and biosecurity.
- **Looking back 15 years from now**: first, that the technology was built the right way — the risks of misuse, economic disruption and loss of control over agents are not marketing. It is not enough for Anthropic alone to avoid accidents; it has to set an example for the whole industry and for its customers and suppliers. Second, that the benefits were delivered — he hopes heart disease, Alzheimer's and cancer become things of the past, like the plague and smallpox. He says this sounds naive and sounds crazy, but he truly believes it.
- Small detail: in his opening the host mentioned that his wife was also present.
- Short quote: “underpromise and overdeliver.”

---

## 6. What I did not read (listed honestly)

| Source | Status |
|---|---|
| The 2023 Hard Fork episode | Only confirmed it exists. |
| Econ 102 (2024-08) | Only confirmed the title and date. |
| Full text of the Wall Street Journal op-ed (2025-01) | Paywall/403; second-hand accounts only. |
| Full text of the New York Times op-ed (2025-06) | Only the Reuters account. |
| Axios 2025-05 original | 403; I read Fortune's account. |
| Full content of the Davos 2025 sessions | Only Ars Technica's account of the Wall Street Journal interview. |
| Code with Claude keynotes (2025, 2026) | I only read one report on the 2025 press briefing. |
| Senate written testimony PDF | Not read separately; I read the oral statement and Q&A in the official hearing record. |
| The last quarter of ChinaTalk, about the last 20% of the 2026 CBS interview, and a few places in CFR cut off by the transcription | Not read. |
| Seen in search but not read | 2026-06 Axios (the headline says he argues government should be able to block dangerous AI); a 2026-06 article titled Policy on the AI Exponential (according to the search snippet, he says in it that transparency alone is no longer enough; it is one of his personal essays and belongs elsewhere); 2026-01 Axios, Behind the Curtain; the extended CBS Sunday Morning interview; a WSJ Events interview; Emily Chang's The Circuit; Anthropic's official co-founders' conversation video. |
