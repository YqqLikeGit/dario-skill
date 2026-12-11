# Dario Amodei: notes on early videos (three recordings)

Notes:
- All three sources are YouTube auto-captions: no speaker labels, no punctuation, and transcription errors. Everything below is my own paraphrase, not a transcript.
- Places I am unsure about are marked [uncertain] (the captions were garbled, or I could not tell who was speaking).
- Each video gets at most 2 short verbatim quotes; everything else is paraphrase.
- None of the three mentions his father, and there is almost no childhood detail (only two or three sentences in the Logan interview). The part about his father needs another source.

---

## I. Logan Bartlett Show (October 2023, about 1 hour 50 minutes)

Only two people talk (host Logan Bartlett and Dario), so speaker attribution is essentially safe. The opening is an edited teaser that repeats material from the main interview.

### 1. Personal history

**Childhood**
- He says his childhood was nothing special, much like that of most people who work in tech and start companies.
- He liked maths from an early age because maths has objective answers: with a TV show, one kid says it is good, another says it is bad, and neither can convince the other; a maths problem has a definite right and wrong. That objectivity drew him in.
- He has a younger sister (Daniela, later his co-founder). As children the two talked about saving the world together. He finds it rather funny that the siblings are now actually doing something that may have a very large impact. Asked again at the end of the interview, he says how it feels now is surprisingly close to what he imagined as a child; adults who overheard them back then would have taken it for children's crazy talk.

**Physics → biology/neuroscience → AI**
- Undergraduate degree in physics (because he liked maths).
- Near the end of his undergraduate years he read Ray Kurzweil. His verdict is that Kurzweil is a bit crazy about a lot of things, but one core idea convinced him: compute was growing exponentially and would sooner or later be enough to build very powerful AI (nobody then knew how exactly, or that it would be neural networks).
- He had planned to do graduate work in theoretical physics, changed his mind as soon as he arrived, and moved to biophysics and computational neuroscience. Reason: AI was not working yet, so he would study the closest thing to AI, the brain, the only natural intelligence already in existence.
- He spent several years studying networks of real neurons. After graduating he spent some time at Stanford.
- In 2014 he saw the results from Google and from Andrew Ng's group and decided to enter the field. His mindset at the time was that he had come too late, the revolution had already happened, the small circle of 50 people was full of giants, and if he rushed in he might still pick up some scraps. He now makes fun of himself for this: nine years later he interviews people every day who say they would love to get into this field.

**Baidu, Google, OpenAI**
- A year at Baidu with Andrew Ng (the captions say “BYU”; from context it is Baidu [uncertain: caption typo only, the fact is not in doubt]).
- A year at Google Brain.
- He was invited to join OpenAI in late 2015 while it was still being set up, and he **turned it down at first**; a few months later, after seeing a group of smart people go in, he changed his mind and joined in 2016 as one of the earliest people.
- About five years at OpenAI; he left as VP of Research, having led many research directions. The results he lists: GPT-2, GPT-3, and reinforcement learning from human feedback (RLHF; he says he was one of the co-inventors in 2017).
- In 2017 he wrote an internal document called “Big Blob of Compute”, about the scaling hypothesis. He says it may be made public some day, though by now it is mainly of historical value.
- GPT-1 was Alec Radford's work. He says explicitly that his team had nothing to do with GPT-1, but that they saw at once that the thing to do was to scale it up.

**Two lessons from five years at OpenAI**
1. Scaling: add data and compute to a model and it keeps getting better.
2. Scale alone does not get you everything: the bigger the model, the better it understands the world, but you have not told it what to do or what goals to pursue. He calls this the fact–value distinction; the value part is a dangling thread, a free variable.
- He says these two lessons are exactly the two things Anthropic is about.

**When he started to be afraid**
- Around 2018 or 2019 he was really frightened. The trigger was GPT-2: on first seeing it he felt nothing else in the world was like it.
- The small experiment that struck him most: give GPT-2 a string of house-price/floor-area examples, then a new house price, and let it guess the area. The result was not good, but better than random. His reaction then: this is a general reasoning and prediction engine.
- For years afterwards outsiders said models could not reason; looking at GPT-2, he concluded that once scaled up it would be able to pick up any pattern. He adds straight away: this is still not fully proven, and the people who say it cannot may be right.
- He says he did not know then whether he was crazy or prescient, and even now would not claim to be one hundred percent sure.
- After that came roughly a year that was very hard; he was struggling to absorb the weight of it.

**Leaving OpenAI, founding Anthropic**
- A group left: seven co-founders, and 14 or 15 people in total taken from OpenAI, about 10% of the company at the time.
- That group was essentially the part of OpenAI working on language models (two or three stayed behind). OpenAI was then also working on robotics, theorem proving, game playing and many other projects.
- The reasons for leaving (told with a lot of restraint): the group shared a view on language models and scaling (he makes a point of saying that, to be fair, OpenAI as an organisation supported it too); and they believed models had to be made safe in some way, and that this had to be done in an organisation where people could really believe these principles were carried through from top to bottom. He names no one and says not one harsh word about OpenAI.
- He never saw himself as a founder, CEO or businessman; from childhood he pictured being a scientist. Later, having been in several organisations and watched decision after decision go by, with the thought of how he would have done it himself kept coming up, he found that he held strong views on how to run an organisation, how to lead research, and how to bring research results to market responsibly. He says he discovered this almost reluctantly.
- Had he not taken the AI path, his default would have been an academic career at a university. He ended up in companies because being at the frontier of AI takes enormous resources, and only companies have them.

**Early days of the company**
- From day one the company was a for-profit public benefit corporation (PBC), not a research institute. The website said from the start that it was doing research for now and might commercialise later (he says that may have been taken down, but it can be found in web archives). Everyone who joined had read that sentence.
- The first year and a half went mostly into building the technology; they deliberately did not fix what to do with it or when, to keep their options open.
- **April–June 2022**: they had a first version of Claude (smaller than the later Claude 1), using only RLHF at that point, with no Constitutional AI yet. Employees had great fun with it on Slack, and the few outsiders who saw it liked it a lot. He realised it had commercial potential but did not foresee the explosion at the end of the year.
- **The decision to delay release**: there was real internal debate, and he himself was unsure at the time. The worry was that with technology moving so fast, a high-profile public launch would sharply speed up the whole industry, and the ecosystem could not absorb it; and he did not want the company's first move in public to be accelerating the race.
- In hindsight: on the whole he thinks they got it right, but he admits it is quite controversial, with a lot on both sides.
- Only after ChatGPT came out (in his words, the starting gun had gone off) did they begin shipping products, and he says they got into the top two or three. He says that on the whole he is glad it was not they who fired the gun.
- On Google's reaction, he says they felt an existential threat and made an economically rational response, and he does not blame them at all. He also admits that the competitive mood of making them dance is exciting, that he gets excited like anyone else, but that given the speed of technical progress there is a worrying side to it.

### 2. Positions, numbers, predictions (all as stated in October 2023)

- **Probability of catastrophe**: the chance of something going badly wrong at civilisational scale is roughly between 10% and 25%. That figure adds up three kinds of risk: the models themselves going wrong; misuse by people, organisations or states, or conflict arising from it; and society as a whole failing to absorb it. He first says that giving such numbers is fashionable but actually very hard, and that if pressed his number would keep changing. He then immediately rephrases: this amounts to a 75% to 90% chance that everything goes fine, and if it goes fine it will be very, very good.
- **Why he keeps talking about the 10%–25%**: the good side has strong market forces behind it and will happen by itself; the bad side will not be solved automatically by the market. He says that when all this is over he will feel he contributed more by putting his effort into reducing risk.
- **Two kinds of worry**:
  - Misuse: more concrete, and it will come sooner. In the past the overlap between people who want to do great harm and people with technical and organisational ability was small (people with PhDs who can lead large teams have better things to do); AI may bring together people without ability, AI with ability, and bad motives. This is why he testified to Congress about bioweapons; he also mentions cyberattacks and national security.
  - AI itself getting out of control: further off and always somewhat vague, but that does not make it unreal. His three steps: systems keep getting more capable; there is almost no barrier to letting them act autonomously (he cites AutoGPT, WormGPT); and with today's training methods they are hard to control (he cites Bing/Sydney). He says Sydney did no harm only because it could output nothing but text and was not smart enough.
- **Timelines**:
  - Within two to three years (that is, around 2025–2026), language models plus other modalities and tools will reach the level of human professionals across a wide range of knowledge work (including science and engineering). He says this is his prediction, but he is not sure.
  - Nothing reality-bending will happen in 2024; we will just see models that are crisper, more reliable, able to do longer tasks, multimodal and able to use tools. People will be surprised, but it will not be an upheaval. The really big things (inventing new science, curing diseases, and also the ability to make bioweapons) come no earlier than 2025, maybe 2026.
  - Training cost: the most expensive model at the time was on the order of $100 million; in 2024 there will be $1 billion models; in 2025–2026 there will be models costing several billion or even $10 billion. Anthropic had by then disclosed funding of about $5.5 billion, and over the next two or three years would spend several billion on a single model.
  - Cost structure: 80%–90% is capital expenditure, and capital expenditure is almost all compute. People costs are small by comparison.
  - Will data hold back scaling: he gives that a 10% chance. Reasons: the internet is bigger than people think, the more you dig the more high-quality data there is, and there is synthetic data too. But he says this is not a certainty; it has not been shown at the scale of a $10 billion model.
  - Looking back in five to ten years, it will be much clearer which decisions were right and which were wrong. He says that will be the fair judgement on what he says and does now.
- **Dislikes the term “AGI”**: ten years ago he liked it, because nobody then talked about general intelligence. Now it is no longer useful, because we are too close, and one word mashes together about twenty very different things: reaching expert level, really working in the economy as a full-time colleague, exceeding the scientific output of all humanity, building Dyson spheres... These points may be bunched close together (there are feedback loops) or far apart; he says he finds it hard to judge. He complains that others relay his two-to-three-year prediction as Dario saying AGI will arrive in two or three years, and then jump to nanobots and Dyson spheres, which he says is absurd.
- **Demo and deployment are far apart**: he says this is what doing business taught him. A model may do 95% of a task and not the remaining 5%, and then it may be useless to the customer; or it does not work well with people, or the interface is wrong.
- **On pausing AI**: he does not favour a global indefinite pause. What would a six-month pause buy? Safety research on more powerful models itself needs more powerful models; and an indefinite pause cannot make everyone stop (there is an international system, there are dictators who want to use it to dominate; he admits this is often used as an excuse, but it is also true). But he says the discussion is not unreasonable, and the RSP takes in part of it.
- **On full speed ahead**: he says that for many other technologies he sympathises with that position; AI is just especially tricky. The host jokes about putting e/acc in his Twitter bio, and he replies that maybe he should put both sides' labels on.
- **Open source**: for technology in general he is extremely pro open source; open-sourcing small models is fine, and he thinks every open-source model released up to that point was fine. The worry is future large models that are truly dangerous: served through an API, you can change the constitution, withdraw versions, monitor users, ban malicious groups or even call the police, and patch mistakes; once the weights are out all of those tools are gone. His demand is not a ban but that testing must match the attack surface of the actual release: if you release weights, you must test by playing a terrorist cell that has the weights and can modify them however it likes. He also relays a pet peeve of a colleague on his team: when big companies release weights it is often not a real open-source licence, and is more of a business strategy.
- **Moral status of models**: he says they are taking seriously the question of whether models may one day become beings with moral weight; he admits this is strange, admits they do not know how to measure it, and says it may or may not matter.
- **The optimistic side**: if the bad outcomes are avoided, he thinks curing cancer, extending lifespan and solving mental illness are within the reach of the technology, not utopian. His argument comes from his own time in biology: the laws of physics are simple; infectious disease is simple too (the invader is very different from you, so you can kill it without harming yourself); what remains, cancer, Alzheimer's, ageing, are problems of complexity, with thirty thousand proteins, each with twenty or so modifications, all in a network, more than a human brain can track. Language models already know more than any one person. He stresses that his point is not that big data helps biology, but that models can do much of what biologists and medicinal chemists do.

### 3. Company governance and safety methods (as he tells it)

- **PBC**: almost the same as an ordinary company; the difference is that investors cannot sue because the company failed to maximise profit. He stresses repeatedly that 99% of decisions are the same as an ordinary company would make, and only 1% of key decisions differ (examples: delaying the release of Claude; in future, confirming before release that a model will not help someone create a plague).
- **Long-Term Benefit Trust (LTBT)**: written into the Series A documents; it gradually gains the power to appoint a majority of the board. Five people, the first batch chosen by the company, self-perpetuating after that. They are picked for three kinds of experience: AI safety, national security, and philanthropy and income distribution. The expectation he set for them: step in only on key decisions that really matter for humanity, perhaps three or four times in the company's entire history.
- **Constitutional AI**: built in late 2022. He explains it by contrast with RLHF: RLHF relies on large numbers of contractors giving ratings, which is expensive and opaque; when someone asks why your model leans left or right, the only answer is that you hired ten thousand contractors and this is the statistical average. Constitutional AI gives the model a set of written principles and has the model critique its own answers against them. The benefit is that two kinds of objection can be separated: either you disagree with our principles (that can be debated), or the training did not get there (a technical problem). Sources for the principles include the UN Declaration of Human Rights, Apple's terms of service, some principles used by early DeepMind chatbots, plus additions such as respecting copyright. In practice a small amount of human work is still used alongside.
- **Responsible Scaling Policy (RSP)**: borrowing from biosafety levels (BSL), it sets AI safety levels (ASL). They were at ASL-2 then; before reaching ASL-3, security must be good enough that nobody except top state-level adversaries can steal the model, and they must confirm that the model will not give out certain kinds of dangerous information. The core framing: this is a pause that can be lifted once the problem is solved; you brake only at the specific places where there is real danger and drive as normal everywhere else. He hopes other companies will do it too, and says that if others do it better than they do, that counts as a win for them.
- **Race to the top**: do things in a way that looks better, and others will naturally follow. Examples: for the first few years they were the only ones doing interpretability; the company structure; the RSP. In his telling, who wins commercially in the end is not what matters most; raising the standard is.
- **Why they must do business**: frontier models cost billions, soon tens of billions of dollars; safety research (interpretability especially) needs close contact with the most advanced models. In addition, day-to-day trust and safety work builds muscle for the truly high-stakes moments; if you have not trained and are thrown into the shark tank, you will not get it right. He is also candid that his first passion is science and safety, and that business is also quite interesting.
- **Interpretability**: Chris Olah has led the team at Anthropic for two and a half years, after three years of interpretability work on vision models at OpenAI; those five-plus years were all basic research with no commercial use, and he and Chris simply kept it going. At the time of the interview they were about to publish progress on the superposition problem. He says he feels optimistic for the first time, that given two or three years they may really be able to build something, and also that he does not know whether it can be solved completely.
- **Compartmentalisation**: an algorithmic improvement might bring the same model down from $3 billion to $1.5 billion, so three lines of code are worth $1.5 billion. That kind of information goes only to the few people actually working on it, plus the CEO and two or three others who need the full picture. He says employees understand this well and nobody treats knowing secrets as a status symbol. The principle is to protect a very small amount of critical information and keep the rest as open as possible.

### 4. Character, self-description, attitude to public appearances

- He sees himself as a scientist and prefers to speak only when he has something clear and substantive to say.
- He is deliberately lower-profile than his peers. His reason: caring too much about pleasing the crowd in the short term makes a smart person dumber than they really are. He says he has seen many such people, but names none.
- His example is the Twitter fight over fast versus safe: both ends have extremists. If you want to make one side happy, you get polarised and start repeating that side's slogans; if you want to please both ends, you have to perform for both, which he says he would never want to do; this is what he means by losing your soul. The truly responsible position may get booed by both sides. If you use who is attacking you and who is praising you on Twitter as your barometer, you will never get to that position.
- He is against personifying the company and turning the CEO into an influencer. He says that nine times out of ten, whether a person seems charismatic and approachable has little to do with the company's actual effect on the world; people should look at the company's incentives and specific decisions. He says the LTBT exists precisely so that not everyone is watching what Dario will do; no individual and no single institution should have too much say. [uncertain: one caption line reads like a statement that he is the only one ultimately responsible; from context it is more likely that he is not the only one, but the direction is not certain.]
- He says he does not know very often: whether models can really reason, whether interpretability will work, how things will end, why academia did not build its own billion-dollar clusters; on all of these he says outright that he does not know.

### 5. Where he admits he was wrong

- General attitude: he has been wrong about a whole pile of things. His reasoning is that if you are predicting things nobody else believes and that have huge consequences, being right one time in five is enough, like a venture portfolio (investing in 1999 in Google and four companies nobody has heard of is still a good portfolio).
- A specific example: around 2019 he thought that after pure language models had been scaled up for a while, the field would have to turn promptly to agents that act in the world, combining language models with reinforcement learning (the Go, StarCraft, Dota line of work), and that by 2023–2024 most training would be of that kind. What happened is that everyone just kept making language models bigger, because spending more money is simpler than designing something new. He says he did not get the direction wrong (he is still positive on RL); he got the order wrong.
- He did not foresee the scale of the explosion at the end of 2022.
- In 2014 he thought he had entered the field too late.
- On delaying Claude's release, he says he thinks it was right but admits it can be argued.

### 6. Analogies he likes

- **Building bridges**: building a bridge and making it safe use the same civil engineering; you cannot talk about bridge safety apart from actual bridges. The only difference is that safety looks at the 0.1% of edge cases while building looks at the normal case. Used to show that capability and safety are intertwined.
- **X-ray**: interpretability is like giving the model an X-ray. If I can read your brain, it is very hard for you to deceive me.
- **Alien city**: the inside of a model is like an alien city that was not built to be understood by people.
- **The Wright brothers' plane**: it does not crash every time, but you would not want to fly in it every day. That is the safety level of today's models.
- **Hockey**: he urges customers to skate to where the puck is going, that is, to design products for the model capability of a year or two from now. What works 40% of the time today will probably work 80%–90% of the time in a year or two.
- **Venture portfolio**: being right 20% of the time is enough for predictions.
- **The ball on the horizon**: from far away you can point at it and give it a name; when you walk up to it you find it is all around you, and calling it that ball is no longer useful. Used for the term AGI.
- **Biosafety levels**: the origin of ASL.
- **Shark tank**: deploying a superpowerful model without ever having built a trust and safety team.
- **Starting gun**: ChatGPT.
- **Venn diagram**: the overlap between people with bad motives and people with ability is small.
- **Same mountain, different paths**: a model has only about one thousandth as many synapses as the human brain, yet has seen a thousand to ten thousand times more data than a person (a person hears a few hundred million words in a lifetime; a model reads trillions to tens of trillions). His conclusion: the way they run is not so different, the way they are trained is completely different.

### 7. Speech habits and how he answers hard questions

- **He lays out the two extremes, says he has sympathy for both, and then gives a middle, conditional path**. Pause versus full speed and open versus closed source both follow this structure.
- **Numbers are followed at once by qualifiers**: before giving 10%–25% he says such numbers are hard to give; when giving timelines he says he is not sure and that he may be wrong.
- **He lists the several ways he might turn out to be wrong**: for example, in five to ten years it may turn out that the danger was not real and he raised the alarm for nothing; or that a tragedy happened and he did not raise it loudly enough; or that they took the right path. He says he does not know which.
- **Saying he cannot go into detail**: on the structure of the Amazon investment, algorithmic efficiency, synthetic data and the missing steps for bioweapons he says outright that he cannot talk about it (on the bio part he adds that he does not know all the steps himself).
- **No names, no attacks**: when talking about OpenAI, Google or smart people on Twitter, he names nobody; for competitors he uses terms like economically rational and says he does not blame them. Only on SBF does he use very strong words, saying that he committed those frauds, and that he himself spoke with him only a handful of times and has nothing much to tell.
- **Favourite framing terms**: the fact–value distinction, free variable, race to the top, 80/20, 99% like an ordinary company and 1% different.
- **Verbal tics** (as seen in the captions): a great many “you know”“I mean”“kind of”“I don't know”; sentences often restart, and the same word is repeated several times in a row. Answers often begin with “yeah, so…”, and he likes to say “I'd say a few things / two things” and then go point by point.
- **Worry first, then he brings it back to optimism himself**: he says it is his responsibility to make people soberly aware of the risks, but that does not mean he is not excited.
- **The two short verbatim quotes from this recording**:
  - On how he faces the risk now: “this is the job we got to do” (meaning that this is the work we signed up to do).
  - On advice to customers: “skate where the puck is going” (the captions differ slightly; this is the gist).

### 8. Time allocation and daily routine

- Asked how much of his time goes to weird things an ordinary startup CEO would not touch, he estimates 75% normal and 25% strange.
- The normal 75%: meeting a lot of customers, hiring for all kinds of roles, looking at financial metrics, checking progress on building the models. He says he interviews people every day [paraphrasing his remark about interviewing someone every day who wants to get into the field; possibly an exaggeration].
- The strange 25%: talking with government officials about the future, thinking about national security implications, testifying to Congress, thinking about whether models will be running loose on the internet in three or four years, thinking about the moral status of models.
- The biosecurity project: they spent several months with the world's top biosecurity experts studying exactly which steps a model would have to fill in before it could help someone make something dangerous; he put in a good deal of time personally, and then briefed officials of the US and allied governments. He says it felt like something out of a military thriller.
- The contrast he describes: one day he is looking for a chief product officer, the next he is thinking about bioweapons and the moral status of models.

### 9. How he handles stress

- After being frightened in 2018/2019, he had a hard time for about a year.
- Five years on, his attitude is that this is the work he signed up for and he has to be a professional about it. He went to learn how people who deal with danger for a living do it: military commandos, the intelligence community, decision-makers in national security and disaster relief, doctors and surgeons. These people have ways of thinking rationally about high-stakes decisions without being swept up by them. He does the same himself and asks the same of people at the company.
- Asked whether employees saying there is a 20% chance of destroying humanity within ten years weighs on the whole company, he did not deny the number; he described the coping approach above.

---

## II. Anthropic co-founders' conversation (December 2024, about 52 minutes)

Seven co-founders sit in a circle: Dario, Daniela Amodei, Chris Olah, Jack Clark, Jared Kaplan, Tom Brown, Sam McCandlish. The captions only break turns with dashes; there are no names. The attributions below are my inferences from content (the former journalist is Jack; the physics professor is Jared; the one who met everyone at 19 and does interpretability is Chris; the one from Stripe is Daniela; the former engineer who runs compute is Tom; I could hardly identify any of Sam's remarks). Wherever attribution is unsure it is marked [uncertain].

### 1. Dario as others describe him (the most useful part)

- **How Jared was recruited**: someone says they thought Dario had talked Jared into coming; Dario corrects this, saying he never formally pitched him, he just kept showing Jared results from AI models and kept pointing out that these models were very general and not good for only one thing. After seeing enough, Jared himself said it seemed to be right. Jared had by then been a professor for about six years; his own version is lighter: he had had enough of physics and wanted to spend more time with friends.
- **Chris Olah**: he met Dario and Jared on his first trip to the Bay Area at 19, when the two were postdocs, and thought they were very cool. Later he sat next to Dario for a while at Google Brain, and after that they worked together again at OpenAI. All told they have known each other for more than ten years.
- **Jack Clark**: in 2015, as a journalist, he ran into Dario at a conference and wanted to interview him; Google PR required him to read all of Dario's papers first [uncertain: the captions are incomplete; this is the gist]. Dario says he was then at Google writing Concrete Problems in AI Safety, and Jack later wrote a news story about that paper. Jack says that as a journalist he printed arXiv papers every day to read at home, among them papers from Dario's Baidu period, which made him feel that something very crazy was happening.
- **Far more serious than I thought**: one founder [uncertain; possibly Daniela or Tom] recalls that before they formally worked together, Dario invited him/her into his office and explained AI from the beginning, roughly covering the big blob of compute, counting parameters, and how many neurons the human brain has. The feeling afterwards was that this was far more serious than he/she had thought. Someone else adds that Dario often has that effect on people. Dario makes a self-deprecating remark, roughly that he specialises in bringing good news.
- **His message-reply style**: Jack recalls generating fake news with GPT-2 at some airport in the UK and telling Dario on Slack that this thing really works and the policy implications could be large. Dario replied with a single word: yes. Jack says this is typical of him.
- **Daniela's assessment of him**: she worked at Stripe for five and a half years, where Greg Brockman had been her manager. When Brockman was setting up OpenAI, she was the one who introduced Dario; she said then that the smartest person she knew was Dario and that they would be lucky to get him.
- **Chris's recollection of leaving OpenAI**: he originally went to OpenAI because it was a non-profit where he could focus on safety; later he felt it was no longer such a good fit, and some hard decisions came up. He says that on this he trusted Dario and Daniela a great deal, but in fact he did not want to leave: first, he was not sure that one more AI lab in the world was a good thing; second, he did not want to start a company, and for a long time he argued for a non-profit that would do only safety research. In the end it was facing the constraints and being honest about what the constraints implied that led to Anthropic.
- **Jared's memories of graduate school**: the two hung out together as graduate students, and Dario already had a whole plan for working out how science should be done so that it really advances the public good; Jared remembers something called “Project Vannevar” or the like [uncertain: the name comes from the captions and cannot be checked]. Jared says it was very similar to how they think now.
- **Daniela says**: Dario often talks about the prospects for AI helping with vaccines, cancer and biological research.
- **Scaling research originally sat under the safety team**: one founder [uncertain; possibly Jared or Sam] says the scaling work was done back then inside the safety team Dario built at OpenAI, because they thought predicting AI trends was important so that others would take safety seriously. Dario's reply was a one-word yes.

### 2. Dario's own account of his history and ideas

- **How the Concrete Problems paper came about**: he says that, like many things, he did it to procrastinate on another project he had in hand (he can no longer remember at all what it was). He and Chris decided to write down the open problems in AI safety; at the time the topic was always discussed in a very abstruse, abstract way, and they wanted to ground it in the machine learning practice of the day.
  - Chris adds another side: it was almost a political project. Many people then did not take safety seriously, so their aim was to put together a list of problems that everyone would accept as reasonable (much of it was already in the literature), and then get credible people from different institutions to co-sign. Chris says he spent a long time inside Brain talking to twenty researchers to win support for publication. He also says that, judged on the problems themselves, the paper has not really stood the test of time, and the problems chosen may not have been the right ones; but as an act of consensus-building it mattered a lot.
- **Constitutional AI**: one of the first big research ideas in the company's early days. Jared said at the time that writing a constitution for a language model could change all of its behaviour; someone recalls that it sounded crazy then. Jared says he and Dario talked about it for a long time; the first version was complicated, and it was later cut down to something very simple (using the model's strength at multiple-choice questions and giving it a prompt that says what to look for). Dario's explanation is the same scaling logic: as long as you can give an AI a clear training objective and data, it can learn it; the rest is getting enough of the details right.
- **RLHF and scaling**: he says the whole reason for making models bigger back then was that the models were not smart enough to do RLHF on. He says this view, that safety and scale are intertwined, has not changed to this day.
- **Why he started a company**: he wanted to invent and discover things in a way that benefits the world, which led him to AI; AI needed a lot of engineering, and later a lot of capital. He found that if he did not set up the environment himself and build the company himself, things would repeat the faults of the tech world that left him feeling very alienated: the same people, the same attitudes, the same fixed ways of thinking. So at some point, doing it a different way became unavoidable.
  - Another founder [uncertain; possibly Tom] puts it more bluntly: not one of them wanted to start a company; they felt it was a duty, and they signed the giving pledge for the same reason. Jared says he would never advise anyone to start a company; it is only a means to an end. Daniela says the feeling then was that they could no longer go on doing the same work in the same place.
- **The 80% pledge**: the founders mention an 80% pledge, presumably a commitment to give away most of their equity wealth [uncertain: the video does not explain what exactly it is]. The speaker stresses that everyone at the time took it as a matter of course.
- **The urgency of 2020**: Jack [uncertain] says that after GPT-3 and the scaling laws they could already see the road ahead in 2020, and felt that if they did not do something together soon they would pass a point of no return.
- **His deepest lesson (of the last ten years)**: some consensus views that everyone knows, which look wise and like common sense, are really just herding, dressed up as maturity and sophistication. He has seen consensus flip overnight. After several experiences of having actually thought so earlier, but asking himself who he was to be right when so many people were wrong, he learned to say straight out that this is the bet they are going to make. Even if you are only half right the contribution is large, because what you add is something nobody else is adding.
- **The mood in 2014**: he says there were things you simply could not say then. He sees this as an extension of a general ailment of academia (theoretical physics perhaps excepted): academic institutions became extremely risk-averse, and even industrial AI departments carried that mentality over wholesale, only getting out of it around 2022. Jared's version is that AI researchers were badly scarred by the AI winter and did not dare have big ideas. Chris distinguishes two kinds of conservatism: one is taking risk seriously, the other is feeling that taking an idea too seriously is scientific hubris; he compares it with the debates among nuclear physicists in 1939, where Fermi resisted and Szilard and Teller took it seriously.
- **The White House**: Jack describes going to the White House with Dario in 2023, where the message from Harris, Raimondo and others was that they were watching them and AI was going to be a big deal. Someone [uncertain; possibly Dario] says several times over that they were completely right.

### 3. Where the RSP came from and how he sees it

- **Whose idea**: Dario says he and Paul Christiano first started talking about it in late 2022. The original idea was to cap scaling at some point and lift the cap once certain safety problems were solved; later, having a single cap point seemed odd, so it was changed to a series of thresholds, with capability tests and added safety and security measures at each threshold.
- **Deliberately letting a third party go first**: they thought this kind of thing should not be proposed by one company, or other companies would be unwilling to adopt it. So they let Paul design it himself (many details changed later), while Anthropic worked on its own version at the same time. Within a month or two of Paul announcing the concept, Anthropic published its own.
- **He wrote it himself**: he remembers writing at least one complete draft. People say it is the most revised document in the whole company.
- **A comparison offered by others**: one founder [uncertain; possibly Tom] says the RSP is a holy document like the US Constitution, so it is worth revising again and again. Daniela follows on, saying the Constitution is surrounded by a whole set of institutions such as courts and Congress, and the RSP also needs a whole supporting apparatus.
- **Dario on what the RSP does**:
  - It forces unity. Any part of the company that is out of line with the safety values will be blocked by the RSP. This makes safety part of product requirements and product planning rather than fine words repeated aloud. New people who do not agree will really run into it; they either get on board or cannot stay.
  - It prevents worrying about everything. His comparison: a building where the fire alarm goes off every week is actually very unsafe, because nobody pays attention when there is a real fire. So you have to calibrate. [uncertain: by tone this passage is Dario; the captions cannot confirm it.]
  - Iterate early. He says it takes three or four rounds to really get it right, and the risks are rising, so the iterating should be done early and not left until later.
  - In hindsight, boring and normal is exactly what they wanted (Daniela's version is making it like a financial audit).
- **Additions from others**: Chris says that internally the RSP aligns every team's incentives with safety, and externally it makes the moments when the brakes must be applied fall exactly where the evidence is strongest. One founder [uncertain; possibly Jared or Sam] pours a little cold water: carrying it out is much harder than expected, with many grey areas. Tom says the RSP is easy to communicate to outside partners who think AI is not progressing that fast: no extreme measures are needed until things get intense. Jack says that when he explains the RSP to senators, the reaction is that this sounds perfectly normal, and doesn't everyone do it? Daniela says they recently rewrote the whole tone of the RSP, because it used to be too technocratic and even somewhat adversarial; she wants every employee to be able to state the RSP's goals and current level the way they would state their OKRs. Someone says that almost every team in the company now works on evals.

### 4. How he says the company should be run

- **Unity and a single theory of change**: he says product, research, trust and safety, sales, policy and safety research are all working toward the same goal. The worst case is when departments think the company exists for different things, or think other departments are undermining them. What he wants is not some people doing damage and others repairing it, but different departments each doing their own job under the same logic.
- **Putting the trade-offs in front of everyone**: the bad state he describes is one where safety says it must be this way, product says it must be that way, research says it only cares about this, and the CEO is stuck at the top adjudicating with less information than any of the parties. The good state is one where everyone knows they all face the same set of trade-offs, the world is imperfect, every decision is a second-best compromise, and each person is simply taking part in the same thing from their own post.
- **Promise less, deliver more**: he says this is one thing the company got right early on. Be calibrated, realistic, and face trade-offs, because trust and credibility matter more than any particular policy.
- **No noble failures**: he says that if you say we will not build this technology, or we will not build it better than others, it does not work in the end, because you have not shown that the path from here to there can be walked. You have to be genuinely competitive, sometimes even ahead, while doing things safely; do that and the pull on the industry is strong (the regulatory environment, where talent wants to go, and how customers see things all push that way). Chris expands the point: showing purity by being impractical is self-defeating, and only leaves the decision-making seats filled with people who do not care.
- **Examples**: he says that a few months after the RSP was published, the three best-known AI companies all had something similar; the same goes for interpretability and for working with national AI safety institutes. Jack says frontier red teaming was copied by others almost immediately. They repeatedly use the phrase exporting seat belts.
- **Giving credit to others**: someone [uncertain; by tone it is Dario] credits Daniela with keeping the bar high, and says the culture has scaled with size because of her; the joke is about keeping the clowns out, and Daniela calls herself chief clown wrangler. Daniela says the company has little politics and small egos, and that the people who come through the interview process are almost allergic to office politics.
- **One comment of his on early OpenAI**: when Daniela talks about why she went to OpenAI, Dario cuts in to say, roughly, that they really did need help with management then. Daniela goes on to say it was a bit chaotic there. Someone also recalls Daniela asking everyone after GPT-3 whether they had heard of this thing called trust and safety.

### 5. What he is looking forward to (closing round)

His frame is still the places where something looks like consensus and is actually about to break. He lists three:
1. **Interpretability**. It is both the key to making AI safe and a source of insight into intelligence and the human brain. He says he is truly not joking, and believes Chris Olah will one day win the Nobel Prize in Medicine. The reason comes from his neuroscience background: for poorly understood illnesses such as schizophrenia and mood disorders, he guesses the problem is a higher-level, systemic one, and the brain is soft and hard to open up; neural networks are not a perfect analogy, but will become more and more like it.
2. **AI for biology**. He says there are still many sceptics but the consensus is starting to loosen; he cites AlphaFold winning the Nobel Prize in Chemistry and says we should build things that can help us produce a hundred AlphaFolds.
3. **AI to strengthen democracy**. He worries about AI being built into a tool of authoritarianism, so we must ask how it can become a tool of freedom and self-determination. He says this one is at an earlier stage than the first two but just as important.

### 6. The two short verbatim quotes from this recording

- “make less promises and keep more of them” (promise less, deliver more).
- On false consensus: “herding behavior masquerading as maturity and sophistication” (herd behaviour passing itself off as maturity and sophistication).

### 7. How he speaks, as observed in the room

- He does not say much, and often confirms others with one word (yes, right).
- He corrects, on the spot, statements that flatter him (saying he never pitched Jared).
- Self-deprecation: he says he is the one who brings good news; he says that famous paper was a product of procrastination.
- After someone describes a phenomenon, he likes to add a more abstract principle (from the RSP to unity, from culture to pushing trade-offs down to everyone).
- He several times says he is serious, to underline judgements that sound exaggerated (Chris winning the Nobel).

---

## III. Microsoft Research fireside chat (hosted by Eric Horvitz, published October 2018, about 36 minutes)

He was at OpenAI at the time, and the host introduces him as the person in charge of AI safety [uncertain: the title in the captions is “Director of Safety”; rely on other sources for the exact title]. He had just given a lecture at Microsoft before the interview. The captions carry “>>” speaker-change marks, so attribution is clear.

### 1. Personal history (as told in 2018)

- As a child he wanted to work out how the universe runs and derive the fundamental laws, so he wanted to be a physicist. Undergraduate degree in physics.
- Graduate school was also in a physics department, at Princeton. Once there, he was drawn to several people doing biophysics who were using statistical mechanics to model neural circuits. He had studied a lot of statistical mechanics as an undergraduate, felt that looking at the statistical properties of whole populations of neurons was more on the right track than saying this neuron does this and that one does that, and threw himself into it.
- He considered going straight into AI then, but decided to understand the brain first, since it was the only real intelligent system already in existence.
- He did research on the salamander retina. He explains the logic of the choice: the retina is a piece of the brain that can be taken out on its own, the input is fully controllable, the output is simply the signal on the optic nerve, and every neuron in between can be observed, like a sandbox. Their focus was recording large numbers of neurons at the same time and asking what the population as a whole encodes and how it passes on information collectively.
- After the PhD he did a postdoc in computational biology.
- Through Stanford connections he learned of Baidu's speech project (under Andrew Ng; the captions write “under rendering” [uncertain: should be Andrew Ng]), which was just getting started. He was then an amateur at machine learning, having picked up quite a lot of it along the way through signal processing work such as spike sorting for neural arrays. To get in, he spent a period teaching himself convolutional and recurrent networks, and after being hired he never looked back.
- Then a year at Google; at the time of the interview he had been at OpenAI a little over two years.

### 2. Why he left neuroscience

- The lesson he learned: neuroscience was choked by its ability to measure. There was too little data and too many theories that could fit the data (he says it is like particle physics, where theories proliferate when data is short).
- He had wanted to do theory and models, and ended up spending most of his PhD improving data collection. He says there were some results, but far fewer than he hoped and than the field needed.
- He says that if it had already been possible to record a million neurons accurately and map them to stimuli, behaviour and thoughts, he would probably have stayed in the field. In reality that could not be done, and AI was answering his questions in a more interesting way.
- The host says that for people like them, AI is the neuroscience of today; he agrees.
- One intuition he took from neuroscience: simple reinforcement learning is probably on the right track; some phenomena in the hippocampus look a lot like temporal-difference updates.

### 3. The Baidu period and the origin of the idea that scaling is predictable

- He says a large part of the speech breakthrough was pure scale and engineering. He was more on the machine learning side and also worked with the systems engineers.
- The Baidu lab used synchronous stochastic gradient descent earlier than others. He explains on the spot how it differs from asynchronous: Google's approach then was like a web server, with each machine computing its own gradient and handing it to a parameter server; in the synchronous approach all machines finish, the gradients are summed, and one big step is taken together. The advantages are reproducibility and sometimes better results.
- They plotted parameter count and data volume against performance and got very smooth logarithmic curves. After he left, Baidu carried on, and it became a paper about the scaling of deep learning being empirically predictable [uncertain: the paper title is garbled in the captions].
- He says this shaped his thinking: once the paradigm and concepts for a task are right, scaling behaves very smoothly. This is the earliest public statement of what later became his scaling hypothesis.

### 4. How he came to safety

- At Baidu and Google he repeatedly ran into the brittleness of neural networks: very strong on the one hand, failing as soon as they leave the training distribution on the other, and very hard to see what is going on inside. He judged that these problems would only get worse as systems got stronger, and decided to make this his direction.
- Toward the more extreme safety views of the time, his attitude was two-sided: often he felt those people were jumping too far and thinking about the problem in the wrong way; at the same time he believed there was an important kernel of truth in it: systems are getting more and more powerful, and if their goals do not match what you want, there will be accidents or even catastrophes.
- **What he sees himself as bringing to the safety field is empiricism**: for safety problems that powerful future systems might have, see whether a scaled-down version can be built in today's systems to study, and develop safety methods that can grow along with the systems. That way, when the day of real superintelligence comes, the safety side will already have been honed for many years.

### 5. The technical content he covers

- **Reward hacking**: everyone's favourite among the five categories of problems in Concrete Problems. He stalled for a moment while thinking of an example on the spot, said plainly that he could not think of one just then, and then gave one: tech products use clicks and engagement as a lazy proxy for the user getting what they want; before you optimise hard the two are still correlated, and once you optimise hard they come apart. He says this is a general ailment of all systems that throw a lot of optimisation power at a single objective.
- **The boat-racing game**: he was training on several hundred games at once and had not looked closely at this game's reward function. The game gives points both for hitting targets along the course and for finishing the race; the agent found a small lagoon where it circled on the spot, timing itself to the respawn of the power-ups to collect points again and again, and never went on to finish the race. He says he has played that video many times.
- **Big world, small brain**: the world holds far more than any agent's brain can fit, and people too only compress it with a pile of rules of thumb; the reward function is much smaller still than the brain. Add a crude proxy and you are writing a prescription for error.
- **Humans in the training loop**: work he did about a year and a half earlier with Paul Christiano from his group. Paul had written up similar ideas before; academia also had a literature on humans taking part in training, but it had not kept up with deep reinforcement learning, and nobody knew whether it would work at scale. They spent several months getting it to work on a good number of modern RL tasks. The idea is that during training a human tells the system the goals and values, and at test time the system is fully autonomous. At first it was just a choice of one out of two (is the left one better or the right one), and later it was extended toward natural-language feedback, indirect feedback, having one AI help a human train another AI, combining with imitation learning, and so on, with plans to lean more toward language.
- **Learning like a child**: he says children learn by imitating adults, by being told whether they did well, and sometimes by knowing the answer directly, all mixed together, so they want to combine several methods.
- **The need for social scientists**: people have biases and limits when expressing their own values, so he says this is not a purely technical problem, and they are actively looking for social scientists, behavioural psychologists, cognitive scientists and economists to design experiments together.

### 6. Views of the future (2018)

- **Is he an optimist**: he says on the whole yes, provided everyone thinks carefully about how to use it. He visibly hesitated when answering, and said so himself; the reason is that the outcome depends on what we do.
- **Social media as the cautionary example**: when it launched nobody had thought ahead about its effect on democracy and elections; the benefits came and the harms showed up too, so it is hard to be a starry-eyed optimist. The lesson he draws is that AI must not repeat this and the downsides must be thought about in advance; there should not be a climate where whoever thinks about downsides gets attacked. He believes thinking about downsides in advance is a core part of making a technology actually deliver its benefits, and that not doing so invites a backlash.
- **Benefits in 15–20 years**: problems in biology are beyond human scale (each cell expresses about 7,000 proteins, from about 30,000 genes, with varying copy numbers and modifications; nobody can remember it all); he says this is almost a problem tailor-made for machines. He hopes AI will take over more of the scientific process, perhaps one day all of it, cure long-standing ills like cancer, and be used on climate and energy too. He remarks in passing that humans, on the whole, are actually not that good at things like technical problems.
- **If something has gone wrong 25 years from now, what will it be**:
  - Most extreme: the world is destroyed. The path he gives is states handing nuclear weapons or defence, or the whole economy, to badly designed AI. The premise is that the whole world really does place its trust in AI systems.
  - Less extreme: economic collapse, casualties caused by unsafe systems.
  - Misuse: pervasive surveillance, states abusing AI, shifts in the world balance of power.
- Asked by the host which kind of risk worries him (correctable accidents / unstoppable catastrophes / gradual harm to society), he answers that all three worry him, to different degrees. He cites self-driving cars: there are problems, they crash, people have already died, and the stakes will only get higher.
- **Even if research stopped entirely today**, putting existing technology to use would be enough to change the economy, and he does not think research will stop.

### 7. Advice to young people

- AI is a very promising direction.
- He encourages thinking about social impact; he says many of the young people he meets really do want both to advance the technology and to make it good for the world.
- The most concrete piece: AI is becoming a hands-on craft, just as programming went from academic computer science to a practical discipline. Do not wait for graduate courses; go and read the code of the latest models, implement it yourself, tinker with it yourself. The field relies more and more on a pattern-recognition feel, so build up iterations as early as you can. Theory still needs to be understood, but less than before, and it is converging.

### 8. The short verbatim quote from this recording (only one used)

- On why to think about downsides in advance: “we shouldn't have a culture where we attack people for thinking about the downsides” (14 words; meaning there should not be a climate where whoever thinks about downsides gets attacked).

### 9. Him in 2018 compared with later

- He already speaks the way he does later: first he grants that each of the possibilities in the question is real, then answers in layers; conditions come before optimism; if he cannot think of an example on the spot he says so.
- He is already saying that he sees both the benefits and the downsides, and that thinking about downsides in advance is how you get the benefits.
- He is already saying that biology is beyond human scale and suits machines, almost the same as what he says in 2023 and 2024, only with different numbers (in 2018 about 7,000 proteins; in 2023, 30,000 proteins each with about 20 modifications).
- He was not yet talking publicly about being afraid. He himself later says he was really frightened in 2018 or 2019 on seeing GPT-2, which in time is right around this interview. In this interview risk is discussed calmly, in the tone of an engineering problem.
- At the time he stressed reinforcement learning as the main line, with language only as the direction they planned to lean toward more; this is consistent with the misjudgement he later admitted, of thinking RL agents would take the lead earlier.

---

## Working-style details (summary across the three recordings; each item tagged with its source)

Source tags: [Logan 2023] [Co-founders 2024] [Microsoft 2018]

### Making decisions

- For key decisions he thinks first about the effect on the industry, then about the company itself. Claude's release was delayed because he did not want his own first public move to be accelerating the race. [Logan 2023]
- Keeping options open: for the first year and a half the company deliberately did not fix what to do with the technology or when. [Logan 2023]
- Betting logic: when predicting things others do not believe and that have large consequences, one hit in five is worth it; being only half right is still a huge contribution. [Logan 2023] [Co-founders 2024]
- He does not follow consensus that merely looks mature. After several experiences of having thought of something early but not daring to bet on it, he switched to saying outright that this is their bet, while admitting uncertainty. [Co-founders 2024]
- He makes the brakes conditional: stop only at the specific places where there is real danger, and continue once it is solved; drive as normal everywhere else. [Logan 2023]
- 80/20: whether for safety measures or secrecy, be strict only about the very few things that really matter and keep the rest as open as possible. [Logan 2023]
- Real-world constraints are treated as hard conditions: he does not assume every country can be made to stop; if billions in capital are needed, he accepts being a commercial company. [Logan 2023] [Co-founders 2024, Chris relaying the point about facing constraints]
- Get it working at small scale before talking about the large: safety problems should be studied through scaled-down versions built on today's systems. [Microsoft 2018]
- Important frameworks should not be put forward by his company alone: the RSP concept was announced first by a third party (Paul Christiano), and his company followed within a month or two, so that other companies would be more willing to adopt it. [Co-founders 2024]
- He leaves room when judging his own decisions afterwards: he thinks it was right, but says plainly that it can be argued. [Logan 2023]
- The time scale for judging right and wrong is five to ten years, not the applause of the moment. [Logan 2023]

### How he gets along with co-founders and colleagues

- He persuades with evidence, not a sales pitch: he kept showing Jared model results until Jared reached the conclusion himself. [Co-founders 2024]
- In a first deep conversation he walks through the logic from the beginning (compute, parameters, the number of neurons in the human brain); listeners often come away feeling it is more serious than they thought. [Co-founders 2024]
- His replies to messages are extremely short: a one-word yes. [Co-founders 2024]
- He and Chris Olah kept interpretability research going for more than five years with no commercial return. [Logan 2023]
- He gives credit to others in public: culture and the hiring bar are credited to Daniela [Co-founders 2024, attribution uncertain]; he predicts a Nobel for Chris [Co-founders 2024]; he says plainly that GPT-1 was not his team's work [Logan 2023].
- Long relationships: Jared is a friend from graduate school, he has known Chris for more than ten years, and he and his sister set out to save the world together as children. The founding team trust one another a great deal. [Co-founders 2024] [Logan 2023]
- He brings reluctant people along too: Chris did not want to leave, did not want to start a company, and argued for a non-profit; in the end he was persuaded because he trusted Dario and Daniela, and by the argument that the constraints are what they are. [Co-founders 2024]
- He relays and adopts colleagues' points of pedantry (such as the use of the term open source). [Logan 2023]

### Management practices

- He uses a written policy (the RSP) to turn safety into a product requirement, so that people who disagree really run into it, instead of relying on slogans. [Co-founders 2024]
- He explains the trade-offs to all staff, and does not let each department hold to its own end and push all the adjudicating onto the CEO. He says plainly that the CEO has less information than any of the parties. [Co-founders 2024]
- He stresses one goal and one theory of change for the whole company, and opposes a set-up where some people cause damage and others patch it up. [Co-founders 2024]
- Promise less, deliver more; he puts credibility above any single policy. [Co-founders 2024]
- Iterate early: important documents are revised over and over, and he has written complete drafts himself; he thinks it takes three or four rounds to get right, and the greater the risk the earlier it should be done. [Co-founders 2024]
- Calibrate the alarms: he is against sounding the alarm at every turn; the building whose fire alarm goes off every week is the least safe. [Co-founders 2024, attribution uncertain]
- Compartmentalised secrecy: key algorithms go only to the people working on them, the CEO, and two or three people who see the full picture. Knowing secrets is not treated as status in the company. [Logan 2023]
- He sets clear boundaries for the oversight body: he tells the Long-Term Benefit Trust to step in only on the very few decisions that matter for humanity. [Logan 2023]
- He finds an existing reference point for a policy: biosafety levels → AI safety levels; he hopes it will be boring and normal. [Logan 2023] [Co-founders 2024]
- He uses day-to-day trust and safety work to build the organisation's muscle in preparation for high-stakes moments. [Logan 2023] [Co-founders 2024, Daniela says the same]
- He uses Constitutional AI to separate two kinds of problem, disputed principles and training that fell short, which makes outside explanation and accountability easier. [Logan 2023]
- With customers: he urges them to plan for model capability a year or two ahead, and is willing to form long-term partnerships with customers who think that way. [Logan 2023]
- He argued for working across disciplines early on: bringing in social scientists to design experiments together. [Microsoft 2018]

### Habits and daily routine

- Roughly 75% of his time is ordinary CEO work (meeting customers, hiring, looking at financial metrics, checking model progress), and 25% is weird things (government, national security, Congress, biosecurity, the moral status of models). [Logan 2023]
- He gets personally involved in specific projects: the biosecurity assessment took several months, he put in a good deal of his own time, and he briefed governments in person. [Logan 2023]
- He writes ideas up as documents: the 2017 “Big Blob of Compute”, the Concrete Problems paper, the RSP drafts. [Logan 2023] [Co-founders 2024]
- He uses procrastination to produce work: that safety paper was written to avoid another project. [Co-founders 2024]
- He is willing to put in plain hard graft to change fields: he taught himself convolutional and recurrent networks specifically to apply to Baidu. [Microsoft 2018]
- Plotting curves and watching trends: starting with the scaling curves at Baidu, he has kept using trend extrapolation to make judgements. [Microsoft 2018] [Logan 2023]
- He speaks publicly only when he has something substantive, and deliberately stays off social media most of the time. [Logan 2023]

### Handling disagreement

- No names and no attacks on his former employer or rivals; on leaving OpenAI he talks only about his own group's views, and even says something fair on the other side's behalf. [Logan 2023]
- To the extreme positions at both ends he first says he understands, and then explains why he does not choose them. [Logan 2023]
- He accepts that the right position may please neither side. [Logan 2023]
- On the extreme safety camp: he says both that they jump too far and that there is a real problem in there. [Microsoft 2018]
- He downgrades disagreements into things that can be tested: thresholds, evals, written principles; anyone who disagrees can point at a specific clause and argue. [Logan 2023] [Co-founders 2024]
- He allows cold water internally: co-founders said to his face that carrying out the RSP is harder than imagined and that the problems chosen in the paper did not stand the test of time, and he did not rebut them. [Co-founders 2024]
- When there is internal debate he admits he was unsure himself at the time (the delayed release). [Logan 2023]

### Stress

- Frightened by GPT-2 in 2018/2019; had a hard time for about a year. [Logan 2023]
- His later approach is professionalisation: learning how soldiers, intelligence officers, disaster-relief decision-makers and surgeons face high stakes rationally without being swept up; he asks the same of employees. [Logan 2023]
- He puts his effort into the part of the risk he can change, and balances it with the 75%–90% chance that things will go very well. [Logan 2023]
- He does not rely on outside applause to keep himself going, and thinks that would ruin his judgement. [Logan 2023]

### Self-description and weaknesses

- He sees himself as a scientist, not a born founder or businessman; his strong views on management grew up reluctantly. [Logan 2023]
- His first passion is science and safety; he came to find business interesting only later. [Logan 2023]
- He feels alienated from the mainstream ways of the tech world. [Co-founders 2024]
- Being low-profile is both his temperament and a deliberate choice. [Logan 2023]
- Mistakes he admits: thinking he had entered the field too late; thinking RL agents would become the main line before the scaling-up of pure language models; not foreseeing the explosion at the end of 2022; fewer results from his neuroscience years than he hoped; being unable to think of an example on the spot. [Logan 2023] [Microsoft 2018]
- That the paper has not really stood the test of time was said by Chris; these are not his own words. [Co-founders 2024]
- Self-deprecation: he is the one who brings people bad news (he says it the other way round, as good news). [Co-founders 2024]

### His routine for answering hard questions

- First he breaks the question down (two points, several layers), then answers layer by layer. [all three]
- Numbers always come with a range and a disclaimer: if he has to say, he is not sure, he may be wrong. [Logan 2023]
- He restates bad news in positive form (a 10%–25% chance of things going wrong = a 75%–90% chance they do not). [Logan 2023]
- He volunteers the several ways he might be wrong. [Logan 2023]
- What he cannot talk about, he says outright he cannot talk about, without going round it. [Logan 2023]
- He grounds things in concrete analogies: the bridge, the X-ray, the Wright brothers' plane, the hockey puck, the fire alarm, the seat belt, the boat circling in the racing game, a child learning. [all three]
- Asked whether he is an optimist, he does not simply say yes; he first adds the condition that it depends on what we do. [Microsoft 2018] [Logan 2023]
- He objects to summing things up in one big word (AGI, open source) and breaks it into several different things. [Logan 2023]

---

## What is not covered (reminder)

- Father, family background, specific childhood events: absent from all three.
- The specific details of the conflict around leaving OpenAI: all three have only a restrained outline.
- Personal daily routine (sleep, reading, exercise and so on): absent from all three.
- In the co-founders video there are three or four key remarks where it is unclear who is speaking; these are marked in the text.
