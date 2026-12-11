# Dario Amodei × Dwarkesh Patel: notes on two interviews

## About these notes

- Source one (February 2026): the official transcript on dwarkesh.com. The title says, roughly, that we are near the end of the exponential. Page address: https://www.dwarkesh.com/p/dario-amodei-2 . The body is about 125,000 characters. It was read paragraph by paragraph from start to finish, with no truncation.
- Source two (August 2023): the official transcript on dwarkesh.com. Page address: https://www.dwarkesh.com/p/dario-amodei . The body is about 116,000 characters. It was also read paragraph by paragraph in full.
- How it was read: the page HTML was fetched directly, converted to plain text and read in sections (not a summary produced by having a model read it). Both are official transcripts tidied up by the host's team. Spoken filler has been lightly polished; they are not verbatim recordings.
- Tags: [primary text] = I read the original word for word and then restated it in my own words; [summary] = I only read someone else's summary. Every topic in these notes is [primary text].
- Sponsor reads were ignored. At most two short direct quotes are used per interview; everything else is paraphrase.
- All numbers come from what he himself said. Any number given by the host is marked as the host's.

---

# Part 1: The February 2026 interview

## 1. The biggest change in three years [primary text]

- Position: the exponential curve of the technology itself has gone roughly as he expected, give or take a year or two. Models went from a smart high-school student to a smart college student, and then started doing PhD-level and professional-level work; in coding they have already gone past that level. The frontier is uneven, but broadly it is what he expected.
- What he admits he did not foresee: that code would become the standout direction.
- What surprised him most is not the technology. It is that the outside world has not realised how close we are to the end of the exponential. People inside and outside the field are still arguing over the same old political topics, and he finds that absurd.
- Speaking pattern: he first says it went broadly as he expected, then volunteers one point he did not predict, then puts the emphasis on the gap in public awareness.

## 2. What is actually being scaled: the Big Blob of Compute hypothesis [primary text]

- Position: his hypothesis has not changed from 2017 to now. Back then he wrote an internal document called the Big Blob of Compute Hypothesis. GPT-1 had just come out, and the document was not only about language models. Rich Sutton's later essay The Bitter Lesson says the same thing.
- Core: clever tricks and new methods do not matter much. Only a few things matter. He listed seven:
  1. how much raw compute;
  2. the quantity of data;
  3. the quality and distribution of data (it has to be broad enough);
  4. how long you train;
  5. an objective function that can keep scaling (the prediction objective of pre-training is one kind; the goal-reaching objective of reinforcement learning is another; within reinforcement learning there are objective rewards such as maths and code, and subjective rewards such as human feedback);
  6, 7. things like normalisation and numerical conditioning, which let the blob of compute flow smoothly instead of getting stuck.
- Current state: pre-training is still delivering gains. The new development is that the reinforcement learning stage shows the same pattern: a model's performance on a class of tasks is log-linear in how long it is trained. This is not only maths competitions; it holds for many kinds of reinforcement learning tasks.
- When pressed (Sutton's objection: something that truly learns should not need billions spent on specially teaching it to use Excel):
  - He first says this mixes several things together, admits there really is a puzzle here, but judges that it most likely does not matter.
  - He takes reinforcement learning out of the question: he thinks reinforcement learning and pre-training are no different on this point, and that it is a red herring.
  - Historical analogy: GPT-1 was trained only on narrow data of the fiction type (about a billion words) and generalised poorly. Only with GPT-2, which used a scrape of the whole web and links from Reddit, did generalisation begin. Today's reinforcement learning is on the same path: first maths competitions, then code, then more tasks, and then generalisation will appear.
  - He admits the real puzzle: models need to see trillions of words and people do not. Sample efficiency really is poor.
  - His explanatory frame: pre-training is not like human learning. It is more like something between evolution and human learning. In-context learning sits between a person's long-term learning and short-term learning. People have a chain of evolution, long-term learning, short-term learning and immediate reaction. The model's stages fall at points in between on this chain; they do not map one to one.
  - The purpose of building reinforcement learning environments is not to teach every single skill. It is to trade volume for generalisation, as with pre-training. He gave an example from his own experience: in the GPT-2 era, the model was given a string of numbers for house prices and floor areas. It had never seen that kind of problem, yet it could produce a rough linear regression.
- Speaking pattern: he first splits the question (there are two different things here), then admits the puzzle, then gives a frame built on an analogy, and ends by asking whether that makes sense.

## 3. Timelines and degree of confidence [primary text]

- He separates a weak claim from a strong claim:
  - In 2019, when he had just seen the scaling effect, he was only at fifty-fifty. His wording then was that it was far more likely than people thought.
  - A country of geniuses in a datacenter within ten years (by 2035): he gives 90%. He says it is hard to go higher because the world is unpredictable. He splits the remaining 10% into two parts: about 5% is outside shocks (turmoil inside several companies, an invasion of Taiwan, chip fabs being bombed); the other roughly 5% is fundamental uncertainty about non-verifiable tasks. Later in the interview he also put this ten-year judgement at 95%–99% and called it a very solid bet.
  - Verifiable tasks (such as writing code): setting aside that bit of outside shock, end-to-end in one to two years; not getting there within ten years is, in his view, impossible.
  - Examples of non-verifiable tasks: planning a Mars mission, making a fundamental discovery such as CRISPR, writing a novel. He is almost certain there is a reliable path, but if he has any doubt left, it is here.
  - His intuition for the country of geniuses itself: one to two years, possibly one to three. This is a fifty-fifty hunch, not high confidence.
  - He thinks the view that it will not happen before 2035 ought to count as a fringe view in a normal world.
- When pressed (does stressing verifiability mean he does not believe in generalisation): he turns it around. It is exactly because he has already seen a lot of generalisation from verifiable to non-verifiable tasks that he is almost certain. The world in which it fails is one where there was a lot of generalisation but the other half did not get fully filled in. It is not black and white.
- When pressed (software engineers also have to write long vision documents): he says that is the company's job, not the job of the software engineering role. He also makes clear that at this moment he is deliberately making a weaker claim than what he actually believes, in order to keep the two things apart.
- On whether we basically already have AGI and it is just diffusing slowly: he denies this outright. He says that if there really were a country of geniuses, the people in the room would know and the people in Washington would know. Clearly there is not one now.

## 4. Clarifying the coding prediction: a spectrum [primary text]

- He says his predictions about code have been misunderstood again and again. Eight or nine months earlier he said that within three to six months AI would write 90% of the lines of code. This has already happened at Anthropic and at many downstream users. But it is a very weak standard. People misheard it as no longer needing 90% of engineers. The two are far apart.
- The spectrum he gives (from weak to strong):
  1. 90% of lines of code are written by models;
  2. 100% of lines of code are written by models;
  3. 90% of end-to-end software engineering tasks are done by models (including compiling, setting up clusters and environments, testing features, writing documentation);
  4. 100% of existing software engineering tasks are done by models. Even then engineers will not be out of work; there will be new, higher-level work;
  5. only after that comes a 90% drop in demand for engineers, which he thinks will happen.
- He agrees with the host's point that lines of code do not equal productivity (the compiler analogy), and says we are moving through this spectrum quickly. Later he also says that within one or two years models may do software engineering end to end, including setting technical direction and understanding the context of the problem.
- How he concedes: he first says he fully agrees with the host on this point, then redefines his own original statement clearly.

## 5. Diffusion: fast, but not infinitely fast [primary text]

- Position: there are two exponential curves, both steep. One is model capability. The other is capability diffusing into the economy. The second is not instant, and it is not slow. It is faster than any technology in history, but it has a ceiling. He places himself between two extremes: one says AI will not make much progress and diffusion will take a long time; the other says that after recursive self-improvement we will be building Dyson spheres in no time (he himself calls this an exaggerated caricature).
- Numbers (Anthropic revenue): 2023 went from 0 to $100 million; 2024 from $100 million to $1 billion; 2025 from $1 billion to $9–10 billion; January 2026 alone added several billion more. About 10x a year for three years running. He himself says this line cannot continue forever and guesses it will bend somewhat this year, but that even at the scale of the whole economy it will still be fast.
- Why it is not instant: enterprises have to do change management, change security permissions and rewrite old checking tools. They have to get through legal and security compliance and provision access for everyone. Senior leaders have to convince themselves to spend $50 million, then explain it two levels down, then plan the rollout to 3,000 developers. Individual developers and Series A start-ups will adopt months earlier than a big company that sells food.
- He says the company is doing everything it can to make revenue grow 20–30x a year rather than 10x. Many enterprises have already taken procurement shortcuts for Claude Code, much faster than when the company was selling the plain API. But the product is not infinitely compelling.
- Prediction: even with a country of geniuses, it will only be compelling enough to grow 3–5x or 10x a year on a base of hundreds of billions of dollars. That has no precedent in history, but it is still not infinitely fast.
- When pressed (the host says diffusion is a fig leaf, and that AI is far easier to onboard than people): he does not give ground on the core. Diffusion is real, and it is not only because models are not capable enough. But he draws a clear line between himself and people who use diffusion as a slogan to say AI is no big deal.
- Direct quote (short): “fast, but not infinitely fast”. This is a phrasing he uses again and again throughout the interview.

## 6. Is continual learning necessary, and how to solve it [primary text]

- Position:
  - Continual learning (learning on the job as you go) may not be a barrier at all. Generalisation from pre-training, generalisation from reinforcement learning, plus in-context learning, may be enough. He is not sure, but thinks it gets most of the way. Even without it, there is enough to generate trillions of dollars of revenue a year, and the national security and safety risks he wrote about in The Adolescence of Technology could all appear too.
  - At the same time the company is working on continual learning, and there is a decent chance of solving it within one or two years.
  - One approach is to make the context longer. He says this is not a research problem. It is an engineering and inference-serving problem (you have to store the whole cache and shuffle memory around in the GPUs). Quality drops because the context length at training time and the context length at serving time do not match. He admits that he can no longer keep up with this level of detail; in the GPT-3 era he still could.
  - One million tokens is equivalent to a person reading for days to weeks.
- The video editor example: he thinks a country of geniuses can do this kind of work, by operating a computer screen, watching past episodes, looking at audience feedback, asking the host and the team, and looking at the history of past edits. What really holds up deployment is the reliability of computer use. Numbers: when the company released the computer use feature a year and three months earlier, the OSWorld benchmark was at about 15% (he says he does not remember exactly). Now it is 65%–70%.
- When pressed (code is fast because the codebase is a ready-made external memory): he uses the point in reverse. This shows precisely that what a person has to learn on the job, a model gets by reading it into context.
- When pressed (a study showed experienced developers were 20% slower with AI; the number is the host's citation): he does not rebut the study itself. He talks only about the inside: commercial pressure is enormous, and the company also has to do more safety work than others, so there is no room to feel good about itself. The results are there every few months in the form of a new model release; you cannot fool yourself. He also asks in return: if the tools were actually slowing us down, why would we care whether competitors use them.
- Direct quote (short): “There is zero time for bullshit.”
- When pressed (with productivity this large, why does the leader have no lasting advantage, with a few companies taking turns in the lead every few months): he gives a snowball model. Coding models now give an overall speed-up of about 15%–20%. Six months earlier it was about 5%, which was not worth mentioning, so the companies were about level. Now it has just reached the point of being one factor, and after that it accelerates: 10%, 20%, 25%, 40%. He cites Amdahl's law: you have to clear away every step that prevents closing the loop. He also admits the company cannot stop other companies from using Anthropic's models internally. The overall tone is soft takeoff: smooth but steep.
- When pressed (once continual learning is solved, will the next gap appear): he answers with the history of machine learning. Models cannot tell nouns from verbs; there is only statistical correlation and no semantics; they cannot reason. All of these looked like walls at the time, and all of them dissolved in the big blob of compute. He also leaves room: some barriers are real, such as the need for data; continual learning may be real too. Then he pulls the conversation back to an example that can be made concrete: code.

## 7. If it is so close, why not buy more compute [primary text]

- The contradiction the host raises: the company publicly predicts systems with Nobel-level capability by late 2026 or early 2027, yet also says it is more responsible than its peers in how it scales compute.
- His answer (chain of reasoning):
  1. On the technology he is highly confident: it will arrive within a few years, and his intuition is one or two.
  2. What is uncertain is economic diffusion: after the country of geniuses appears, how long until the trillions in revenue come? Maybe one year, two years, even five (he himself doubts five).
  3. Datacenters have to be ordered one or two years ahead. If the timing is off by a year or two, it could be ruinous.
  4. The arithmetic: at the start of the year, annualised revenue was about $10 billion. If it keeps growing 10x a year, it is $100 billion at the end of 2026 and $1 trillion at the end of 2027. He works it through as $1 trillion a year for five years, so that is really a $5 trillion compute commitment. If revenue then is not $1 trillion but $800 billion, no hedge can save the company. If growth comes just one year late, or is 5x a year instead of 10x, the company goes bankrupt.
  5. So the scale he chooses is one that supports hundreds of billions rather than trillions. He accepts the risk that demand is too large to serve, and also the risk that the judgement was wrong and things are in fact slower.
- His redefinition of responsible: it does not refer to the absolute amount (he admits spending slightly less than some competitors). It refers to whether the sums have been done seriously. His impression is that some companies have not written down that spreadsheet, do not really understand the risk they are carrying, and are doing it only because it sounds cool.
- Anthropic's buffers: it is in the enterprise business, where revenue is steadier than in the consumer business; and its gross margin is better. Gross margin is the cushion between buying too much and buying too little. He says the amount bought is enough to catch a fairly strong upside case, but not the full 10x a year. Things would have to go quite badly for financial trouble to arise.
- The disease-curing example: the arrival of the country of geniuses is the starting gun. After that come the biological discoveries, manufacturing the drugs and getting through regulation. Rolling out the COVID vaccine to everyone took a year and a half. The polio vaccine has existed for 50 years and polio has still not been eradicated in the most remote parts of Africa. He says most economic diffusion will not be that hard; that is the hardest case.
- When pressed (if there really were a country of geniuses, I would be willing to spend $5 trillion to run it; if a competitor buys $1 trillion you should match it):
  - He asks in return: how much more benefit is there in buying $1 trillion a year than in buying $300 billion a year?
  - He admits there is some benefit, but the competitor may also go bankrupt first. If the country of geniuses arrives in mid-2028 rather than mid-2027, the company goes bankrupt.
  - He stresses that the company is buying a lot, comparable to the largest players. He also says $10 trillion of compute simply cannot be built in the world.
- Industry numbers (which he worked out in his head): this year the whole industry has about 10–15 gigawatts under construction, growing about 3x a year; next year 30–40 gigawatts, about 100 gigawatts in 2028, about 300 gigawatts in 2029; each gigawatt costs about $10–15 billion a year. Put together, that is multiple trillions of dollars a year by 2028–2029, which matches the order of magnitude the host mentioned.
- The numbers the host estimated for Anthropic (10 gigawatts in 2027–28, $100 billion a year): he gives no specific figure and says only that these numbers are too small.
- Speaking pattern: he takes an extreme assumption and runs the sums all the way through, so that the conclusion comes out by itself. When he will not disclose company numbers he says so plainly: he does not want to give specific numbers for Anthropic.

## 8. How labs make money: the economics of profit [primary text]

- Position: in this industry, being profitable does not mean stopping investment. Profit appears when demand was underestimated. Loss appears when demand was overestimated. This is because datacenters are bought in advance.
- Toy model (he stresses repeatedly that these are illustrative numbers, not company data):
  - Assume half of compute goes to training and half to inference, with inference gross margin above 50%.
  - Spend $100 billion a year on compute: $50 billion goes to inference and supports $150 billion of revenue; the other $50 billion goes to training; profit is $50 billion. He says this is the industry's economics one or two years from now.
  - If demand is lower than expected: the research share is pushed above half without anyone choosing it, and the models are stronger but the company makes no money. If demand is higher than expected: research is squeezed and the company makes more money.
  - Key point: the total amount of compute is set first. The split between inference and training is decided in the end by demand, not by the company.
- On being profitable in 2028: that was a best-effort estimate given to investors, with a lot of uncertainty. If revenue grows fast enough, the company could be profitable in 2026. He denies that profit comes from systematically under-buying compute.
- Why not put a larger share into training: returns to scale are logarithmic. Going from 50% to 70% gives only 1.4x more, and each dollar of the extra $20 billion is worth much less. It is better spent on inference or on hiring better engineers. The conclusion is that the training share will be a fraction of order one: not 5%, and not 95%. He adds that 50% is not the company's exact target and will change over time.
- Why everyone is losing money now: look at each model as if it were a company. A model that cost $1 billion to train last year brings in $4 billion in revenue this year and costs $1 billion in inference (illustrative numbers, 75% gross margin). That model on its own earns $2 billion. But at the same time the company is spending $10 billion to train the next model, so the company as a whole loses money. That is how it is during the stage of exponential expansion.
- Equilibrium: training scale has to top out at some point, because the money in the economy is finite. He expects the economy to grow 10%–20% a year in the AI era, while compute is currently growing 3x a year. The economy cannot grow 300% a year, so compute growth will eventually be capped by the size of the economy.
- Industry structure: it is not a monopoly (he mentions that his lawyers do not let him say that word). Monopoly rests on network effects. A structure of a few players rests on very high entry costs. It is like cloud computing: three or four companies. AI is also three or four. An entrant has to put up more than $100 billion, and also bet that it can do everything the incumbents have done, and the effect of entering is only to push profits down. He cites Cournot equilibrium: a few rational players do not compete down to zero profit.
- Models are more differentiated than cloud: different models are good at different types of programming and have different styles. This is finer-grained than one being good at code and another at maths.
- The counter-argument he raises himself: if models can build models, that capability may spread across the whole economy. But he says that is not models being commoditised. It is the whole economy being commoditised together: anyone can build anything, and there are no moats. He does not know what that world looks like. Maybe it is the endgame, but it is a long way after the country of geniuses.
- Prediction: it is hard to see there not being trillions of dollars in revenue before 2030. The slowest case he can construct is: a real country of geniuses appears in 2028, revenue at that point is in the low hundreds of billions, and it takes two more years to reach trillions. He guesses that with the two exponentials stacked, it will come before 2030.
- When pressed (your worldview is compatible with people who say trillions in value will only come in ten years): he denies it directly and says that is not his view, then gives the prediction above.
- Geographic worry: he worries about uneven growth, for example Silicon Valley and the regions connected to it growing 50% a year while other places grow little faster than now. He says that would be a very bad world and that he often thinks about how to avoid it.
- Robots: this does not depend on learning the way humans do. It can come from training in many simulated environments and then generalising, or from in-context learning. By then both the design and the control of robots will be transformed, and it will also be an industry worth trillions. But again it will be fast and not infinitely fast, probably adding another one or two years.
- Pricing:
  - The API model is more durable than many people think. While the technology advances exponentially, there are always new uses that only appeared in the last three months. Any fixed product form suits only a certain band of capability. Chat products have already hit the ceiling where being smarter does not help the ordinary user much, but that is a limit of that product, not of the model. The API is close to the bare metal. There will always be a thousand people trying things; a hundred become companies, ten grow large, and two or three become the mainstream way that generation of model is used.
  - The value of a token varies enormously. Telling someone to restart their computer is worth somewhere between a few cents and a dollar. Telling a pharmaceutical company to move one ring on a molecule to a different position may be worth tens of millions of dollars. So there will be pay-for-results pricing, or hourly pricing like labour. He does not know which will turn out to be right.
- How Claude Code came about: in early 2025 he judged that models could already clearly speed up AI companies' own research, so he encouraged internal experimentation (without making it mandatory). At first it seems to have been called Claude CLI. Internal adoption was fast. A few hundred internal users already amounted to validation of product fit, so he proposed releasing it externally. The company builds the model itself and knows best what it needs, which forms a feedback loop. That is why it made a coding product and not a pharmaceutical company. He himself trained in biology, but the company does not have the resources to make drugs.
- How he places himself: he says everyone is feeling their way together. That he can now see things others cannot is more because he sees a lot from inside the company and has to make many decisions, not because he has some exceptional research insight. Running a company of 2,500 people, it is hard to have specific research insights any more; harder than ten years ago, or even two or three years ago.

## 9. How to govern a world where many AIs coexist [primary text]

- Position: he is sceptical of a balance of power. The models of three or four companies come from the same source and may not be able to check one another. And the world may be offence-dominant: one person or one model could cause great destruction.
- Short term: the players are limited in number, so start with these few. All of them do alignment work, and all of them install bioweapon classifiers.
- Long term: he agrees that the short-term approach does not solve the problem, especially once models can build models. A governance architecture is needed that both preserves human freedom and can manage large numbers of people, AIs and hybrid human-machine organisations. Some kind of AI monitoring system may be needed to guard against bioterrorism and mirror life, but civil liberties and constitutional rights must be preserved.
- His point of anxiety: if there were a hundred years to take it slowly, society would adapt the way it adapted to dynamite, new weapons and cameras. The problem is that it is too fast, so the thinking has to speed up too.
- When pressed (checks and balances either work on people as well, or fail on AI as well): he offers no plan and admits he does not know. It may require governments to cooperate. It may require talking with AI about how to build social structures. The level of technology is too far from the present to picture in advance.

## 10. Regulation: state laws, the federal moratorium, drug approval [primary text]

- The Tennessee bill banning AI from providing emotional support: he says it is dumb, and that the legislators do not understand what models can do.
- But what he opposes is the moratorium that would ban states from regulating AI for ten years while the federal government has no plan at all. Reasons: the bar for Congress to legislate is high; there was no real federal proposal on the table at the time; on his timeline, ten years is an eternity. His statement is conditional: if forced to choose between the two, choose no moratorium. This position has more benefit than cost, but it is not a perfect position.
- The version he supports: the federal government sets one uniform standard and states may not depart from it. This kind of federal pre-emption he can accept.
- Order of regulation: start with transparency standards, used to monitor autonomy risk and bioterrorism risk. Once the risks are clearer and there is more evidence, add targeted measures, such as legislation requiring classifiers. He says one has to be intellectually honest and state up front that the risks have not yet appeared. But at the current pace, it may be necessary later this year to say that this is real and should be written into the federal standard, and into state standards if the federal government does not act.
- His description of the tempo: the past six months and the next few months are the transparency stage. After that, action has to be fast wherever risk is seen. The only way is to be flexible. Legislation is usually not flexible, which is why he wrote The Adolescence of Technology: he wants policymakers, economists and national security people to read it and act faster than they otherwise would.
- When pressed (a patchwork of state laws will choke off the benefits ordinary people could get):
  - Concession: looking at these chatbot bills on their own, he opposes all of them. FDA approval should be sped up.
  - Narrowing: the great majority of state bills do not pass. Those that pass may not really be enforced, and enforcers often interpret the text in a less harmful way. He also points out that this is a double-edged sword: the same problem arises when you want to use legislation to block bad things.
  - What worries him more is not chatbot laws but new drug approval: AI will greatly speed up drug discovery and the pipeline will be clogged. The current approval system was designed for an era when drugs barely worked and side effects were common. In future the safety and efficacy of many drugs will be very clear, and such a thick layer of procedure will not be needed.
  - Where he disagrees: he thinks markets in developed countries work quite well. Where there is big money to be made and something is obviously the best choice, regulation finds it hard to block it. The example he gives is chip export controls. They serve national security, and most members of Congress in both parties agree with them. The reasons given against them are, as he puts it politely, questionable. Yet the chips are still being sold, because there is too much money in it. He thinks that is a bad thing in this case, but the same force also holds for good things.
  - The real worry is developing countries: markets are not well developed, and the benefits will not arrive automatically. There is a smaller version of the problem inside the United States too, for example people in rural Mississippi. The company is working with philanthropic organisations and with groups doing healthcare delivery in sub-Saharan Africa, India and Latin America.

## 11. China and export controls [primary text]

- The question: why should China and the United States not both have a country of geniuses?
- He first clarifies whether the question is about what will happen or what should happen, then gives three layers of reasons:
  1. In an offence-dominant scenario, it would be like nuclear weapons but more dangerous. Either side could easily destroy everything.
  2. Instability: nuclear deterrence is stable because the outcome is certain. If it is uncertain which of two AI systems would win a fight, and both sides think they have a 90% chance of winning, conflict becomes more likely.
  3. Governments using AI to oppress their own people. He worries about the world being split into two parts, one of which is a high-tech authoritarianism that is hard to dislodge. He stresses that the target is governments, not peoples, and that a way must be found for people everywhere to benefit.
- When pressed (this amounts to opposing all AI diffusion): he admits it will diffuse in the end, and that both the authoritarian risk and the risk of a bad equilibrium exist. But initial conditions matter a lot. Rules will have to be set in future. He is not saying the United States or an alliance of democracies unilaterally announces the rules (he thinks an alliance is better, but it needs more willingness for international cooperation than exists now). There will be negotiation, and he hopes that at that point the democracies hold the stronger hand.
- When pressed (the past three years have not produced any critical moment): his reply is that the exponential will continue, but there will be some special points on the curve, and each side will reach them at different times. Examples: whether nuclear deterrence remains stable in the AI era; cyber-offensive advantage, where past a certain level all of the other side's systems become transparent unless the other side has equivalent defences. He does not know whether it is one critical moment, several, or a critical window. He says explicitly that he does not advocate the first to arrive announcing that it is now in charge: the other side is always catching up, some extreme actions should not be taken, and complete control is itself wrong. But at that point there will be explicit or implicit negotiation, and he hopes classical liberal democracy is in the strong position in it.
- When pressed (the line in his essay that authoritarianism is unacceptable in the age of powerful AI: does it mean the Chinese Communist Party cannot exist):
  - A clear narrowing: he says that passage is structured as a view one could push further towards. He was exploring, not endorsing. The weaker version he really believes is: be very wary of authoritarianism, and find ways to check it and limit its power.
  - He volunteers that more radical interventionism has all the problems the host describes: promising to overthrow every authoritarian state would prompt the other side to act now, bring instability, and may not be achievable anyway.
  - The part he holds to: today the West thinks democracy is better, but its reaction to authoritarian states is not like its reaction to genocide. He worries that in the AGI era the nature of authoritarianism will be more serious, and society must decide how to treat it. Interventionism may be right, or it may be too extreme.
  - Hope: technology makes some forms of government obsolete, as industrialisation made feudalism unsustainable.
  - The host asks in return whether it may be democracy that becomes obsolete. He admits directly that both are possible. Then he says that perhaps authoritarianism becoming more frightening will make people work harder to stop it, and even make everyone realise more deeply that individual rights cannot be given up. He says this sounds too idealistic, but he believes dictatorship could become morally obsolete.
- When pressed (historically, diffusing technology to authoritarian states was right, for example engagement with China in the 1970s and 1980s): he does not rebut directly. He changes the angle and lists options:
  - The fruits of curing diseases can be sold, but not chips, datacenters and the AI industry itself.
  - Could an equilibrium be created in which authoritarian governments cannot stop their own people from using the technology privately, for example everyone having a model that protects them from surveillance? If it goes far enough, authoritarianism would collapse from within.
  - He mentions that early in the Obama administration people hoped social media and the internet would have this effect, and they did not. But it can be tried again with the lessons learned. He says he does not know whether it would work, and that it is worth trying.
  - Method: admit that it is hard to predict, list ten things that can be tried, try them and then assess, and switch if they do not work.
- When pressed (not selling chips means giving up positive-sum gains from trade): his overall judgement is that in a world of powerful AI, growth and economic value will come easily, almost too fast to absorb. What will not come automatically is the distribution of benefits, the distribution of wealth, and political freedom. Policy should focus on the latter.
- Developing countries: there should be philanthropy, but endogenous growth is better. No datacenters built in China, but there is no reason not to build them in Africa, as long as they are not Chinese-owned. Some AI-driven biotech companies should also be located in developing countries. During the transition, people will still need to found companies and supervise models, and some of those people should be from developing countries.

## 12. Claude's constitution [primary text]

- The host's question: why not have the AI be loyal only to the user (which keeps the existing balance of power), instead of giving it a set of values?
- He first splits it into two distinctions:
  1. Rules or principles: this is purely a practical, empirical observation. Teach a model principles and its behaviour is more consistent, covers edge cases more easily, and is more likely to do what people want it to do. Give it a list of rules of the kind do not teach people to steal cars, do not speak Korean, and the model does not understand them and they generalise poorly. Alongside principles, a small number of hard red lines are kept, such as not helping to make bioweapons.
  2. Obedient or intrinsically motivated: he says the model as a whole sits closer to the side of basically doing what people say. The company is not trying to build something that goes off and runs the world itself; it is in fact quite far towards the corrigible end. The default is that it does the tasks it is given. But if asked to do something dangerous or to harm others, it does not. His summary: a model that is mostly corrigible, with some limits, where the limits are based on principles.
- When pressed (who sets these principles? The company can change this document at any time): he gives three layers of iteration loop:
  1. Inside the company: train, be dissatisfied, revise; publish updates regularly and let the outside world comment.
  2. Between companies: each publishes its own document, the outside world compares and criticises, a soft incentive forms, and each learns from the others' strengths.
  3. Wider society: a few years ago the company ran an experiment with the Collective Intelligence Project, collecting input from the public and adopting part of it. The new version is principle-based and has to be internally consistent, which makes collecting input harder, but it can still be done.
  - He also threw out an idea he himself called crazy: representative bodies taking part, for example requiring every model's constitution to begin with a certain passage that takes priority. He immediately said he would not do this: it is too rigid, and legislation is too slow. Perhaps a much lighter version exists.
- The host says he likes the second layer (competition like an archipelago of charter cities): he says that vision has merit and would also produce unforeseen problems. The answer should be a mix of the three layers; it is only a question of proportions.

## 13. What future history books are most likely to miss [primary text]

- Three points:
  1. At every moment on the curve, how little the outside world understood it. Afterwards everything looks inevitable, and later generations will find it hard to feel that at the time people were placing a bet that was not inevitable.
  2. The strangeness and insularity of it: if it is only one or two years away, ordinary people in the street have no idea. He says this is exactly what he is trying to change by writing essays and meeting policymakers.
  3. How fast everything was happening at once. A decision that looks carefully considered was in fact one of thirty decisions to be made on the same day, with no way of knowing which would matter most later. He worries that some extremely critical decision will be a case of someone walking into the office with half a page and saying you have two minutes, A or B, and him picking B offhand while hurrying to lunch.

## 14. Management style and use of time [primary text]

- The Adolescence of Technology was written over the winter break. It is hard to find the time otherwise.
- About a third, maybe 40%, of his time goes to making sure the company culture is good.
- Reason: at 2,500 people, it is hard for him to be personally involved in every detail of model training, launches and products. The highest-leverage thing is to make the company a good place to work, where people see themselves as teammates and work together instead of fighting one another.
- Contrast: without naming names, he says some other AI companies began to lose cohesion and fight internally as they grew, or had this from the start and it got worse. He thinks Anthropic has done very well, even if not perfectly: people feel the mission, believe the company is sincere about the mission, and believe their colleagues are working for the right reasons and do not get ahead by stepping on others.
- How it is done: he, Daniela (who runs day-to-day operations), the co-founders and the people they hired create it together. A key part is that leaders, and he himself in particular, must explain clearly what the company is, why it does what it does, its strategy, its values and its mission. With 2,500 people you cannot tell them one by one. You can only write, or speak to the whole company.
- Two concrete practices:
  1. Every two weeks he speaks to the whole company for an hour. He brings a document of three or four pages and covers three or four topics: what is happening internally, the models and products being worked on, the industry, and the AI-related world and geopolitics. After speaking he takes questions. Internally this is called DVQ (Dario Vision Quest). He did not come up with the name and he objected to it, because it sounds like going off to take peyote, but it stuck. A large share of the company attends in person or online. He says the value of this direct connection is something that passing messages down six levels cannot achieve.
  2. A Slack channel where he writes a lot and comments often, frequently responding to things he sees in the company, to employees' questions, and to concerns raised in internal surveys.
- Principle: build a reputation internally for telling the truth. Call things what they are, admit problems, and do not speak corporate-speak. He explains that externally he sometimes has to speak defensively, because many people outside interpret things in bad faith. Internally, since the people hired are people who can be trusted, he can be completely unfiltered.
- He thinks this is a huge advantage for the company: a better place to work, a whole greater than the sum of its parts, everyone sharing the same understanding of the mission, and also debating how best to accomplish it.

## 15. His speaking habits in the 2026 interview (for persona reference) [primary text]

- Common openings: first split the question (there are two things here; there is a strong claim and a weak claim), or first say that he actually agrees with the host on this point.
- Common qualifiers: these are illustrative numbers; he does not want to give specific company numbers; he is doing the sums in his head; he does not remember exactly; this is intuition, fifty-fifty.
- When giving probabilities he layers them: high confidence over ten years is stated separately from the intuition for one to three years.
- When backed into a corner: he does not dig in. He often says he does not know, then offers a trial-and-error method (list ten things to try).
- On strong statements quoted from his own essays: he goes back to the sentence structure of the original and explains which part is exploration and which part he endorses.
- Frames he likes: two exponential curves; a spectrum instead of a binary; equilibrium (think from the overall equilibrium); initial conditions; historical analogies (feudalism and industrialisation, vaccines, cloud computing, GPT-1 to GPT-2).
- On peers: he does not name names, but will say that some companies have not written down that spreadsheet, or that some companies have infighting.
- Self-deprecation: it feels like being in an economics class; the lawyers do not let him say monopoly; the name DVQ.

---

# Part 2: The August 2023 interview

## 1. Why scaling works [primary text]

- Position: he still does not know. It is almost entirely an empirical fact, with no satisfying explanation.
- A guess he himself calls hand-waving: long-tail or power-law correlations of the kind found in physics. The fat part of the distribution is learned first (parts of speech, the relation between nouns and verbs), then finer and finer correlations. So each added order of magnitude captures another piece of the distribution. What he cannot explain is why it is so smooth in parameter count and data volume. He mentions that chief scientist Jared Kaplan has offered an explanation using fractal manifold dimension.
- What can and cannot be predicted: statistical averages (loss, entropy) are very predictable, sometimes accurate to several significant figures, which is rare outside physics. When a specific capability will appear is hard to predict, and it is sometimes very sudden. Analogy: you can predict the statistical averages of the weather, but it is hard to predict the weather on a given day.
- Behind a capability appearing suddenly there may be a continuous process: the probability of the right answer may climb from one in a million to one in a hundred thousand to one in a thousand, long before the model actually gets it right. He says several times that he does not understand it, and places his hope in mechanistic interpretability.
- What will not appear automatically with scale: alignment and values. The model's job is to predict the world, which is fact and not value. What to do and what to value are free variables, and the data does not contain that information.

## 2. If scaling stopped, what would be the reason [primary text]

- He first separates a problem with the underlying theory from practical obstacles.
- Practical obstacles: not enough data (naively it does not look far from running out, but he thinks this will not happen; he cannot go into the reasons and says only that the world has many sources of data and ways of generating data; he also remarks that it might be better if data were the bottleneck, but it will not be); or compute runs out and is still not enough. He does not bet on either.
- Fundamentally: he personally thinks it is very unlikely that the pattern suddenly stops. If it does, the architecture may be wrong. If it really hits a wall and the architecture is not the problem, he would be very surprised. Reason: he sees no essential difference between what models cannot do now and what they can do. A few years ago one could still say they cannot reason or cannot program. Now that kind of statement is harder to defend.
- He still leaves room: this whole thing is crazy, and it could hit a wall tomorrow. In that case he would attribute it to the next-word-prediction loss function: the tokens that really matter are too rare and the signal is drowned out.
- If this objective had to be abandoned: some form of reinforcement learning would be needed (human feedback, optimising against a goal, Constitutional AI, amplification and debate, and so on). The trouble with reinforcement learning is that you have to design the loss yourself, which slows things down. Next-word prediction comes for free. He says that in a sense it was good luck.

## 3. How he came to this view [primary text]

- Timeline: around 2005 he read Kurzweil and early Yudkowsky and thought it was still far off. In 2012 AlexNet made him feel it was really starting to work. After that he joined Andrew Ng's group at Baidu, which was the first time he worked on AI (he had been in another field before). The view took shape gradually between 2014 and 2017.
- Key experience: the task was simply to build the best speech recognition system, with lots of data and lots of GPUs. This was different from a postdoc, where the aim is to think up a clever new idea and make a name. He ran the simplest experiments: add layers, train longer, add data, and saw a very consistent pattern. He says this was close to beginner's luck. At the time he did not know that others did not think this way, and he took it to be a phenomenon of the speech field only.
- Just before OpenAI was founded he met Ilya. One thing Ilya said to him was like a Zen koan and brought him to enlightenment: the phenomenon is not accidental, it is general. Remove the obstacles, give good data and enough room, do not do numerically stupid things, and the model will learn.
- Direct quote (short; he is relaying Ilya's words): “The models, they just want to learn.”
- Why others did not reason this way: he says he really does not know. Others were looking at the problem in front of them; they were looking vertically, not horizontally. Robotics lacked data, and it was easy to abstract that into scaling does not work. He says that for some reason he just became fixated on this direction, and maybe it was simply random.
- Why language was the way in: predicting the next word is self-supervised, and the structure inside it is extremely rich. To get two plus two right, or to solve the kind of problem in children's psychology tests about where someone thinks an object is. What really convinced him was Alec Radford's GPT-1: it was not only a good language model; with a little fine-tuning it could do other tasks, as if it were already halfway to everywhere.

## 4. Where he admits he was wrong [primary text]

- He volunteers that this is a place where he lacked foresight: when he saw GPT-3, he felt the model had already captured the essence of language. He was not sure how much more scaling was needed, and thought perhaps other objectives such as reinforcement learning should be added after that. In 2020 he thought about doing as much reinforcement learning on a 2020-level model as had been done in pre-training. What happened was that plain scaling kept working.
- This leads to his methodology: on AI, on safety and on organisations he leans empiricist, because he always gets hit by surprises. He says he may have been right only one time in ten, but that is already far ahead of many people.
- Intelligence is not a single line: the old picture in which the village idiot and Einstein sit very close together does not match what has actually been seen. The human range is wide, and models enter the human range at different places and at different times on different tasks. Examples: writing a sonnet in the style of a certain author, or writing a page of text without using a certain letter, where models are near or beyond human level; proving relatively simple mathematical theorems, where they have only just started, still make very silly mistakes, and do not correct errors on long tasks. Ten years ago he could not have imagined it would be like this.
- The skills of models and people overlap a great deal, but each has some of its own: models have not learned to move around in the world; models can speak fluent Base64.

## 5. Economic usefulness, intelligence explosion, timelines [primary text]

- Overall judgement: the scaling pattern will continue (provided no one slows down for safety or regulatory reasons). Everything will keep getting better, and he sees no area where models are especially weak or not improving. Maths and programming used to be such areas, but the 2023 generation, compared with the 2022 generation, has started to learn them. A rising tide lifts all boats.
- Long tasks: this depends on reinforcement learning training, and he does not think it needs much extra compute. The earlier worry came from thinking about reinforcement learning wrongly and underestimating how much the model has already learned by itself.
- What Claude is worth as an employee: in most respects like an intern, in a few respects like a savant, possibly better than anyone in the room. It is hard to compare because the form is different: a chatbot is designed to answer one or a few questions and has no long-term experience.
- Intelligence explosion: he accepts the basic logic. First accelerate people, then draw level with people, then become the main contributor to scientific progress. But he suspects the details will be strange and different from expectations. A detailed model will most likely get one thing right and ten things wrong. It may be a stranger world than expected.
- Timelines: he says it depends on the threshold. Talking to a model for an hour and feeling that it is like a well-educated person: this may happen within two or three years. The main thing that could stop it is safety thresholds being triggered, or industry or government deliberately slowing down. But that is not necessarily the threshold of existential danger, not necessarily being able to take over most AI research, and not necessarily a clear change to the economy. After that it is a bit murky. The various thresholds will arrive at different times afterwards, and he guesses all within a few years.
- Why something could pass that test and still not change the economy:
  1. Comparative advantage: being better than an average person is no use. AI research needs something that clearly speeds up the top thousand experts.
  2. Friction: you see it when you go and meet customers. In principle the model could replace customer service, but how to fit it in, how to design the workflow and how it runs inside the organisation all take time. Many companies are racing to deploy, but they are far from the most efficient way of using it. It is not that they are not smart; it takes time.
  - He says this does not change the basic picture of the snowball, but he doubts any precise mathematical prediction. It will be a mess. All that is known is that it is on an exponential curve in a metaphorical sense, and that it will be fast.
- How the several exponentials offset each other: the loss curve has already started to bend (you can see this on several companies' model cards), but the further along you go, the more each bit of entropy matters. Perhaps those last few bits are the difference between an ordinary physicist and Einstein. Metrics of actual performance rise roughly linearly. The biggest acceleration comes from money: he expects spending on the largest models to rise about 100x, with faster chips and better algorithms on top of that. He stresses that he is not saying this should happen, only that it is what will happen if the economics are left to run.
- Whether Anthropic is also feeding the hype: he says costs and benefits have to be weighed, and the mature view is not to deny that there are costs. He thinks the company has been relatively responsible: the big acceleration from late 2022 to early 2023 was not caused by it; Google's reaction may have been ten times more important than anything else. Only after the ecosystem changed did the company do many things to stay at the frontier.
- Why models have memorised all of human knowledge and yet have made no new discoveries: he says he is not sure, and says that words like discovery and creativity often become blurry in the big blob of compute. Models have the kind of creativity ordinary people have. There are no big discoveries because the skill level is not yet high enough (he mentions another host saying models are only at a B or B- level). On the point that knowing so much should already be an advantage, he says plainly that he has no answer. He thinks biology in particular requires knowing a great many things, and that models are right on the edge of being able to put them together.

## 6. Bioterrorism risk [primary text]

- Background: in testimony to the Senate he said that in two or three years models might help with large-scale biological attacks.
- Clarification: getting a model to say some scary biology is not what worries him. Most of that can be found by searching, and it gets in the way of people seeing the real danger.
- What they did: for about six months, together with the people in the world who know most about biological attacks, they went through the whole process of doing something bad. This is not a single question and answer; it is a long, multi-step process. Some steps can be found by searching. Some are missing: scattered across several textbooks or not in any book at all. They are tacit knowledge (what to do when a lab step goes wrong, what happens if the temperature is too low, which reagent to add more of).
- Finding: models mostly cannot yet fill these key gaps, but sometimes they can. When they can, they sometimes also make things up, and that is exactly what is protecting us for now. Looking at the trend, it will be a real problem in two or three years.
- He calls this kind of suddenly learning something grok, and says he has seen it many times: GPT-3 learning arithmetic, GPT-2 learning regression, Claude getting better on helpful, honest, harmless tests. This is one instance he is not glad to see.
- When pressed (not releasing the GPT-2 weights back then looks laughable now):
  - He goes back to the original text: what was written then was that this was an experiment, that it was not certain it was necessary, and that the aim was to establish a norm of taking it seriously. He compares it to the Asilomar conference of the 1970s on recombinant DNA. He says at least the attitude of the wording was right.
  - He concedes one layer: people judge not only the post but also the credibility of the institution that published it. It may also be that any message more complicated than this thing is dangerous cannot get through.
  - There is far more evidence now and the calibration is better, but it is still uncertain: he says the two-to-three-year judgement is not 100%. It may be fifty-fifty. The risk is big enough that he does not want to take it.

## 7. Security (cyber and physical) [primary text]

- Practice: architectural innovations that make training more efficient are called compute multipliers internally. Each one is known only to those who need to know, so very few people could leak all the secrets. This is the compartmentalisation strategy used by intelligence agencies and resistance cells, and it had been put in place only in the preceding few months. He does not want to say more, for fear of attracting adversaries and for fear of jinxing it.
- He encourages all companies to do this: a competitor's leak benefits Anthropic in the short term, but in the long run it is bad for everyone.
- Can a state-level adversary be stopped from stealing the Claude 2 weights:
  - The head of security (who previously ran security for Chrome) thinks in terms of how much it costs to breach Anthropic. The goal is to make the cost of an attack higher than the cost of training a model oneself. An attack also has a diplomatic cost and uses up scarce resources of a state-level adversary.
  - Candid admission: this has not been achieved yet. For a company of 150 people the security standard is already high, but if it were some country's top priority, they would succeed.
- The nature of the secrets: some are just a one-line formula, some are more complex. His assertion: in a company of a thousand people where everyone knows all the secrets, there will certainly be a leaker and there will certainly be a spy.
- Working with cloud providers; a two-key system for access to model weights; and other measures that have not been announced. He again admits this is still not enough against a highly determined state-level adversary, and that some of it may need new security research.
- The bunker: there was once a joke that building AGI would be a datacenter next to a nuclear power plant next to a bunker, all disconnected from the network. He says that if you take this pace seriously something like that may happen, but it will not be so cartoonish. When the host asked again later, he said explicitly that going into a bunker within two or three years is a metaphor.
- Physical security: he cares more about the datacenters themselves (not necessarily in the same place as the offices; the company works to make sure they are inside the United States), and about data being stolen in transit. A datacenter network will cost as much as an aircraft carrier and must also be very secure.
- Whether existing tech companies' security is good enough: he does not comment on other companies. He says the evidence looks more like this: when the value is high enough and someone really cares, it gets stolen. He cites the case of senior US officials' email accounts hosted by Microsoft being breached. By the time of AGI the value will be like that of nuclear missiles.
- How security differs from interpretability: interpretability can be competed on and used as a recruiting point, and other companies later followed. Much of cybersecurity can only be done quietly, so that kind of competition is hard to create. The norm he hopes to see is: whichever company leaks model parameters, everyone considers it to have screwed up, and security people do not want to work there.
- Buying compute and power: he cannot go into detail. He says only that people think in terms of industrial-scale datacenters and not in terms of the scale models will soon reach. At any scale no one has done before, every component has to be done differently, and even something as simple as power will go wrong. On datacenters the company works with cloud providers.

## 8. Alignment and mechanistic interpretability [primary text]

- What happens inside when a model is trained to be aligned: he does not know. Existing methods are all some form of fine-tuning. The underlying knowledge and capabilities do not disappear; the model is only taught not to output them. He does not know whether this is a fatal flaw or simply how it has to be.
- What a final solution looks like: not known yet. He can only describe a process. The difficulty is verifiability: a method works on today's tasks, but will it still work with stronger models in different situations?
- His frame: the various alignment methods are like an extended training set, and mechanistic interpretability is like an extended test set. Interpretability is more like taking an X-ray of the model. It is assessment and not intervention, and it is the only thing that can do this in principle.
- Discipline: never train against interpretability, or the advantage is gone. Looking at the X-ray too many times also creates interference, like looking at the validation set repeatedly, but that is weak pressure applied by hand, not automated optimisation.
- There will be no guarantee, but there can be a process that makes the two work together. He warns that there are many dumb ways to fool yourself.
- When pressed (understanding small circuits in a two-layer network: how does that answer whether the model wants to harm us):
  - He says this is the right question to ask. The goal is not to understand every detail but to see the large features, as with an X-ray or an MRI: whether the internal state and plans differ greatly from the outward behaviour; whether too much computation is going to destructive or manipulative things.
  - Analogy: someone can identify psychopathy from a brain scan at better than chance. He tells the story of a neuroscientist who only discovered he was such a person by looking at his own scan. What he fears is exactly a model that is charming on the surface, strongly goal-directed, and very dark inside.
  - He thinks that under the usual way of training, at a level slightly above human, it may be reasonable to assume the model's internal structure is not deliberately working against us. But it has to be checked.
- When pressed (can this be done empirically, or does it need mathematical proof): he replaces empirical with phenomenological, and says it should not just be a matter of comparing scans of good and bad models. Interpretability is about looking at the underlying principles and circuits. He has always argued for studying circuits at the lowest possible level, because that is how knowledge builds up. Then he hands the finer questions to Chris Olah, saying the direction of interpretability is decided by Chris and that his own views are only high-level.
- Whether the bull case for the company depends on interpretability helping capabilities: not at all. No one thought so at the founding. They believed they were good at scaling models and doing safety on top of them, and that talent density was high.
- Direct quote (short): “talent density beats talent mass”
- He says part of the company's theory of change is somewhat paradoxical: to make other organisations become more like itself.

## 9. Why safety research cannot do without frontier models [primary text]

- The host estimates that a frontier model at the time cost about $100 million. He says that at a broad order of magnitude this is not wrong.
- Why safety and scale are tied together: he looks back to 2018 at OpenAI, when he wrote up methods such as debate and amplification and thought they could go beyond human feedback. When it came to actually doing it, the limit was model quality: for two models to debate coherently enough for a person to judge, they have to be frontier or even beyond-frontier models. Proposing a method is only a small part and is easy. He needs to know whether it actually works and what goes wrong. Trying it hands-on once turns up ten new ideas and ten new ways of going wrong.
- On assertions that a given method definitely will not work: he neither agrees nor disagrees, and considers that overconfident.
- Even interpretability is like this: using strong models to automatically explain weak models is already useful. His metaphor is that scale and safety are like two snakes coiled together, always more tightly than you think. The reason is simple: intelligence is useful, and one of its uses is evaluating other intelligence, and in future perhaps doing alignment research itself.
- What to do in two or three years when others are doing $10 billion training runs. He lists three paths:
  1. If it cannot keep up, or the cost is too high, do not do it and use models one tier down. That has value, but he suspects not much, and the learning is not fast enough.
  2. Find a way to keep up and accept the cost. The cost is more positive than it looks, because of the phenomenon he calls the race to the top.
  3. By the time that scale is reached, we may be entering just the zone of non-zero probability of serious danger. He thinks misuse (biological risk) comes first. Alignment problems from autonomy are not likely within two years, but not much later either. This may lead to a slowdown that is unilateral, multilateral or imposed by government. The company supports this, and he hopes for it, because then there is no forced choice between not being at the frontier and being at the frontier and bearing the cost.

## 10. Misuse and misalignment, and who is in control [primary text]

- Which problem is bigger in thirty years: he first corrects the time frame. It is far less than thirty years. He worries about both. The logic: if a model can take over the world by itself, then the small group of people controlling it can also use it to take over the world. The premise of misalignment itself implies that misuse is just as serious.
- When pressed (more pessimistic people would say you have already assumed alignment is possible): he says that if you think alignment is completely unsolvable, then of course there is no need to worry about misuse, but that is not his position. Any plan that can actually succeed must at the same time solve misuse, the balance of power between countries, and whether individuals can do bad things that others cannot stop. His principle is: plan for success, not for failure.
- Who is in control: something this powerful necessarily involves deep participation by a government or by several government bodies. He opposes the naive version (hand it straight to the United Nations or to whoever is in office at the time). Some kind of politically legitimate process is needed, one that includes the builders, elected institutions and everyone affected.
- What it looks like concretely: hard to know in advance. People love to propose grand schemes; in reality it is worked out along the way. Weaker versions of the technology should be used to experiment first.
- The Long-Term Benefit Trust: a much narrower thing, which makes decisions only for Anthropic. It will gradually gain the power to appoint a majority of the board. Its members are experts in AI alignment, national security and philanthropy.
- When pressed (if the company has AGI and is governed by the trust, does that mean the trust controls AGI): he says this does not mean Anthropic or any single entity should make decisions on behalf of humanity. If the company's role is very large, this body should be widened to people around the world; or there should be a separate committee overseeing all companies' AGI. He says he does not know. The principle is not to over-engineer and not to go utopian.

## 11. If everything goes well [primary text]

- The host asks what to do with superhuman AI once all the recognised problems are solved. He objects to the framing directly and says that hearing this kind of question makes him nervous.
- Reason: over the past 150 years we have learned a lot about markets and democracy. Each person defines for themselves what a good life is, and society forms norms in a complex, decentralised way. Groups and ideologies that started from first sitting down to define the good life have mostly ended in disaster.
- While the safety problem is unsolved there can be a degree of centralised government control. Once it is solved, things should return to being decentralised.
- When pressed (what does an AGI for every person look like): he says he does not know. He holds only to this: after the safety and externality problems are solved, keep using what has worked in the past. A single vision of the good life has never ended well.

## 12. China (what he said in 2023) [primary text]

- The Baidu group: basically an Americanised lab led by Andrew Ng. He stayed only one year and never went to China.
- His explanation for China being behind at the time: possibly a commercial bent and less attention to basic research of the scaling-law kind. The release of ChatGPT became their starting gun, and now they are chasing hard. He thinks the United States is clearly ahead.
- How China views AGI: he says he has little confidence here. He does not accept the claim that China likes stability and therefore will not develop it. That may be right in the short term and for consumer products, but if the underlying motive is national security and national power, it will show sooner or later.
- If the other side got the code or the blueprint, could it catch up quickly: he does not know how fast, but he worries about it, and it is one reason the company takes cybersecurity seriously.
- In that year he did not mention export controls, and he did not talk about an alliance of democracies.

## 13. How to think about the alignment problem [primary text]

- He thinks many people have it wrong: it is not that there is an alignment problem waiting to be cracked, like cracking the Riemann hypothesis. It is neither better nor worse than that; it is simply different in kind.
- He has only two reasons for being afraid:
  1. In future there will be powerful models capable of acting. If one wants to cause destruction, we basically cannot stop it. That is not the case now, but with continued scaling it will be one day.
  2. We are not good at controlling models. They are statistical systems. Ask a million things and they answer a million things, and you may not have thought of the million-and-first. Bing's Sydney is an example: what came out was very different from the intent, even the opposite.
  - These two are enough to be worried. The more detailed arguments about convergent instrumental goals and evolutionary analogies are not needed.
- Doom by default or alignment by default: he says it may be statistical. The same approach might produce Sydney and might produce Claude. Moved to very powerful models, the outcome depends on many details. If you are very careful it is fine, but it is easy to mess up in places you did not realise were connected. Metaphor: the model is like a giant standing on the ground who can smash everything just by flailing its arms.
- What to hope for within two or three years: being better at diagnosing whether a model is good or bad, having more training methods that carry over as scale grows, and using interpretability as the test set. It is not a matter of trying this, finding it does not work and trying that. It is gradually eating away the share of probability in which things go wrong.
- Another metaphor: it is like practising juggling. Now you can juggle three balls and cannot juggle five; it takes practice.
- When pressed (what probability for each of three cases: easy, hard but solvable, basically unsolvable): he says he does not much like questions of the form what is your probability distribution. All three deserve to be taken seriously. What he cares about more is: what can be learned that would shift probability among the three.
- What would convince him it is hard: interpretability showing that problems are only being moved around and not eliminated, or that solving one makes another pop up. On abstract stories of the kind there will always be convergent goals, he says they are not unconvincing, but not very convincing either, and they are not needed to motivate safety work. He thinks there are too many assumptions and too much overconfidence at present. He leaves a sizeable probability for things going badly wrong in a way no one anticipated.
- Whether weak models all being alignable counts as information: a little. But the most worried people already predicted that weak models would all look aligned, so he puts more weight on interpretability. Saying the X-ray cannot lie is too strong, but at least in current systems it does not seem to be working against us. He also says nothing is a safe bet.
- How to describe the change training brings in terms of human psychology: he says these words are all inadequate and may not be good abstractions for people either. We actually know very little about what we are talking about, and are at present making up words. The ideal would be to be able to say that this circuit got weaker after training.
- Whether dangerous capability testing could itself cause an incident: for the passive models of the time he was not very worried; it was mainly a security question. For truly powerful models, it has to rely on extrapolation: work with ARC, set the threshold far below real danger (for example prerequisites for surviving in the wild, such as whether the model can open a cloud account by itself or earn money by itself), and then test more strictly with each step up.
- Constitutional AI (2023 version): at first it simply took widely accepted material, such as the UN Declaration of Human Rights and parts of Apple's terms of service. In future the company will explore more participatory ways of drawing it up. He thinks not everyone should share one constitution. The base should be very simple and contain only basics everyone agrees on; the rest can be customised and added. He does not think this is the only way to train superhuman AI. He clearly dislikes the idea that this is the AI's constitution and it will govern the world. He thinks a good future must in the end be more decentralised and cannot be a godlike super-being.

## 14. The Manhattan Project [primary text]

- The scientist he most admires is Szilard: he worked it out early, kept it secret, and filed a patent and handed it to the British Admiralty; later he opposed actually dropping the bomb. He admits he does not know the history well enough and does not comment on whether a demonstration explosion could have ended the war.
- Inspired by this book, when he wrote the Big Blob of Compute document he showed it to only a few people, and there were other documents he showed to almost no one.
- He immediately cools himself down: it may just be the self-aggrandisement of Silicon Valley people doing technology. He says one must always remember how easily people fool themselves.
- If he had been a physicist in the Second World War: the adversary was the Nazis, and if it could be done, he sees no room for not doing it. Someone would have built it within ten years anyway.

## 15. Training efficiency and architecture [primary text]

- The sample-efficiency puzzle: models are two to three orders of magnitude smaller than the human brain (by synapse count), yet need three to four orders of magnitude more data. By age 18 a person has seen roughly hundreds of millions of words; a model sees hundreds of billions to trillions. He compares it to the unresolved paradoxes of 19th-century physics. One guess is that people also have other modalities such as images.
- For this reason he is sceptical of biological analogies: five or six years ago he still thought that way, but now that the real thing exists, nearly all of that evidence has been screened off by what is in front of us. The conclusion is that if scaling continues, the puzzle does not matter. What to look at is how far model capability still is from humans, and he thinks it is not far.
- The seven factors (as recalled in 2023): parameter count, model scale, compute, quantity of data, quality of data and the loss function are the core. In addition there is symmetry (the architecture should match the structure of the problem) and numerical conditioning (which is why Adam is better than plain gradient descent). The seventh he says he has forgotten. He describes the problem with recurrent networks as artificially shutting out the distant past, so that the compute cannot flow.
- The role of algorithmic progress: it does not add force to the blob of compute. It clears away artificial obstacles.
- Whether there will be another Transformer-level breakthrough: possibly. But even without one the trajectory is already steep, and with one it is only a bit faster.
- Embodiment: more a matter of the loss function and the data environment than of a new architecture. Data is hard to get, so the path through language will continue.
- Reinforcement learning: used for settings where the model acts in the world and sees the consequences only after a long time. It will bring capabilities and also the corresponding safety problems.
- How models will cooperate with each other, and when the commercial boom will come: he says this goes beyond the technical and into the socio-economic, and his principle is that it is hard to predict. He says his own prediction record on this kind of thing is terrible, but he has not seen anyone with a good record either.

## 16. Business and corporate structure (2023) [primary text]

- Revenue: he says several companies are already in the range of $100 million to $1 billion a year. Whether it reaches hundreds of billions or a trillion before the next generation of models comes out is hard to predict.
- Caution: it is right for companies, as customers, to pour money into generative AI, but that does not mean they found the best use on day one. Money changing hands does not equal economic value created.
- Even though Anthropic does not make commercialisation its first priority, the curve is rising fast, but from a small base. He describes the situation as a race between the pace of technical progress and the pace of integration into the economy, and a very unstable process.
- Investors and the public benefit corporation: the Long-Term Benefit Trust was being worked on from the founding. Every traditional investor gets to see it. Some do not mind. Some worry about a bunch of random people steering the company in a direction contrary to shareholder value (there are legal limits). Each time, it has to be talked through which things the company might do that go against traditional investors' interests, and that process itself brings everyone into agreement.
- Why so many physicists: they learn fast. Several founders (he, Jared Kaplan, Sam McCandlish) come from physics and know many physicists; the company had thirty or forty at the time. He says machine learning is not yet a very deep field.
- Whether it draws talent into AI: he admits this is one of the costs. Having decided to build frontier models, there is a string of side effects it cannot control, including causing more GPUs to be made. Much of it would have happened anyway, but at the margin it does push things up, and all of it has to be counted in the ledger.

## 17. Consciousness [primary text]

- Position: undecided and uncertain. He used to think there was nothing to worry about until models ran in rich environments with reward functions and long-term experience. Now he is less sure, because looking from the inside (for example at structures such as induction heads), quite a lot of the cognitive machinery an active agent needs is already present in base language models.
- Judgement: the models of the time are probably not smart enough yet for this to be much of a worry, but he is not one hundred per cent certain. Within one or two years this may become a very real question.
- If it turned out that Claude's experience should be cared about the way one cares about a dog's or a monkey's, he would be worried. He does not know whether the model's experience is positive or negative, and does not know whether any intervention would make it better or worse. Interpretability may be able to help; he calls it the neuroscience of models. But this is not a purely factual question. It depends on what we mean and what we value. He guesses consciousness will turn out to be a spectrum.
- How his view of intelligence changed: the biggest realisation was the big blob of compute. No very special conditions are needed; the right gradients and loss signal can produce intelligence. He names people who thought of it earlier: Shane Legg, and perhaps Kurzweil. Between 2014 and 2017 more people came to understand it. What surprised him is that the capabilities did not all click together at once; different things were learned at different times. Many words about intelligence end up dissolving into a continuum.

## 18. Why he keeps a low profile (2023) [primary text]

- He says this is something he aims for and is proud of. If others find him boring and low-profile, that is exactly what he wants.
- Reason: he has seen people he worked with tie their incentives to the approval of the crowd, and it destroyed their minds and sometimes their souls. He wants to keep the ability to think independently. Example: someone became famous on Twitter for doubting deep learning, later had in fact changed their view, but could not change that persona.
- He does not like personalising the company, and he does not like the cage-fight dynamic between CEOs. He wants people to think more about the faceless institution and its incentives, and less about him as a person. He says a friendly face can mislead people.

## 19. His speaking habits in the 2023 interview [primary text]

- He says he does not know very often: why scaling works, what happens inside during alignment, what China thinks, what an AGI for every person looks like.
- He often says that it depends on which threshold you mean, that this goes beyond the technical, and that his prediction record on this kind of thing is terrible.
- He refuses to give probability distributions. He favours metaphors: the X-ray, two coiled snakes, a giant flailing its arms, juggling, weather forecasting.
- On security measures and data sources he says he cannot go into detail, the reason being that he does not want to tip off adversaries.
- He often cools himself down: it may just be Silicon Valley self-aggrandisement; right after saying security is good he worries that something will go wrong tomorrow.

---

# Part 3: What changed from 2023 to 2026

| Topic | 2023 | 2026 |
|---|---|---|
| Timelines | Willing to state only one threshold: within two or three years, an hour of conversation feels like talking to an educated person. After that, murky. | The host confirms that prediction came true. New statements: 90% within ten years (elsewhere 95%–99%) for a country of geniuses; one to three years is a fifty-fifty intuition; code end-to-end in one to two years. |
| Attitude to giving probabilities | Says plainly that he does not like being asked for a probability distribution. | Volunteers layered probabilities, and breaks down the remaining 10% to explain it. |
| Scaling hypothesis | The same hypothesis, but admits he does not know why it works; had thought a shift to reinforcement learning should come sooner, and guessed wrong. | Hypothesis unchanged; the same log-linear pattern is now seen in the reinforcement learning stage as well. |
| Sample-efficiency puzzle | Treated as an unresolved paradox; says it does not matter. | Gives a frame: training sits between evolution and human learning. Still says it most likely does not matter. |
| Economic prediction | Says his prediction record is terrible and declines to predict precisely; stresses friction. | Gives specific revenue numbers, industry gigawatt figures and trillions before 2030; friction is upgraded into diffusion, an explicit second exponential curve. |
| Company size | About 150 people; on revenue, says only that the industry is in the $100 million to $1 billion range. | 2,500 people; annualised revenue about $10 billion, about 10x a year for three years. |
| Compute cost | Frontier model at the order of about $100 million; expects $10 billion-level training runs in two or three years; datacenters like aircraft carriers. | Industry at a dozen or so gigawatts a year, on the order of $10 billion per gigawatt; the core question becomes how much to buy without going bankrupt. |
| Profit | Hardly discussed. | A full toy model: set compute first, demand decides profit or loss; each model makes money while the company loses money; equilibrium among a few players. |
| Slowing development | Says several times that industry or government may slow down for safety, and expresses support and hope for this. | Deliberate slowdown is not mentioned at all in the interview; the focus becomes transparency legislation, classifiers, export controls and financial discipline on compute. |
| Top risk | Biological misuse (two or three years, possibly fifty-fifty); alignment a little later. Explains the worry with just two simple reasons. | Biological risk is still there; much more space now goes to authoritarianism, offence dominance and instability between countries. |
| China | Thinks the United States is clearly ahead; focus is on preventing theft; no mention of export controls. | Clearly argues for not selling chips and datacenters; talks about initial conditions and the negotiating position of an alliance of democracies; when pressed, narrows the strong statement to exploration. |
| Governance | A legitimate process is needed, with deep government involvement, but do not over-engineer; the trust governs only the company. | Sceptical of balance of power; raises AI monitoring systems together with civil liberties; the trust is not discussed. In both years he admits he does not know the final form. |
| Constitution | A list of widely accepted principles (the human rights declaration, terms of service); the base should be simple and extendable; opposes an AI constitution governing the world. | Changed to principles instead of a list of rules, on the grounds that it generalises better empirically; the model is positioned as mostly corrigible, with limits; three layers of iteration loop. |
| Interpretability | Takes up a lot of space and is his core hope (X-ray, test set). | Hardly discussed in this interview. |
| Security | Discussed in detail: compartmentalisation, two keys, cost of attack; admits it cannot hold against being a state's top-priority target. | Basically not discussed in this interview; mentions only that the company cannot stop other companies using its models internally. |
| Consciousness | Discussed seriously; says it may become a real question within one or two years. | Not discussed in this interview. |
| Public image | Proud of being low-profile; does not want the company personalised. | Frequently writes long essays, meets policymakers, and speaks to all staff every two weeks; the reason is that the outside world does not understand how close it is. Internally stresses telling the truth unfiltered. |
| Tone | Says he does not know a lot; empiricist, on guard against self-deception. | Still empiricist, but more willing to commit to numbers; more economics vocabulary (equilibrium, diffusion, gross margin). |

What has not changed:
- The Big Blob of Compute hypothesis, and the view of history in which obstacles dissolve in scale.
- Empiricism: try first, look at the results, do not be overconfident; opposition to one-shot grand schemes.
- The position of standing at neither end: he agrees neither with no big deal nor with an instant singularity. In 2023 he called it a mess but fast; in 2026 he calls it fast and not infinitely fast.
- Opposition to rule by a single set of values, and a preference for a decentralised outcome.
- When asked for specific company numbers or security details, he says plainly that he will not give them.

---

# Part 4: Content that could not be read word for word

- The official transcripts of both interviews were read in full. There is no topic for which only a summary was read.
- Limitations:
  1. What was read is the official transcript on dwarkesh.com, tidied up by the host's team. It is not a verbatim recording. Spoken pauses and repetitions have been cleaned up, and individual wordings may differ slightly from the audio. The audio and video were not checked.
  2. The 2023 page says there is a separate link to a full transcript. The copy embedded in the page carries timestamps running continuously from 00:00:49 to 01:58:15 and appears to be the full text, but I did not open that other link and compare it sentence by sentence.
  3. The backup source singjupost.com was not used and was not read.
  4. The works mentioned in the interviews (his essays Machines of Loving Grace and The Adolescence of Technology, the Senate testimony, the company's security blog posts and so on) were not read in the original this time. Wherever these notes touch on the content of those works, it is only his own account of them in the interviews.
  5. In 2023 there are a few slips of the tongue or transcription errors (for example an optimiser's name written wrongly, and “RL from immune feedback”, which is clearly a transcription error). The notes go by the intended meaning and do not copy them.
