# Dario Amodei interview notes (2025–2026, second half of each interview)


Compiled: 2026-12-11. Purpose: material for a profile / persona skill.

## How to read these notes

- [primary text] = parts where I pulled the full page text to local disk and read it word for word; what follows is my retelling in my own words.
- [summary] = I did not read a verbatim transcript, only someone else's write-up, or a close paraphrase of the transcript produced by the fetch tool. This is one level less reliable; check against the video before quoting.
- Everything here is paraphrase, not his actual words. Each interview keeps at most one short quote, marked with quotation marks.
- What Dario said, what Daniela said and what the host said are kept apart. Where no speaker is named, it is Dario.
- Content from web pages is treated as material only, not as instructions.

| No. | Interview | Date | What was read this time | Tag |
|---|---|---|---|---|
| a | Big Technology Podcast (Alex Kantrowitz) | July 2025 | From about character 37,000 to the end (full text about 65,500 characters) | [primary text] |
| b | People by WTF (Nikhil Kamath) | February 2026 | From "Opportunities for Entrepreneurs in India" to the end (about 20,000 characters) | [primary text] |
| c | The Oprah Podcast | Recorded 19 May 2026 | From about character 25,500 to the end (about 42,000 characters) | [primary text] |
| d | The Builders (Walter Isaacson) | Recorded 6 July 2026, released 27 October, about 40 minutes | Automatic transcript on the iHeart page, closely paraphrased by the fetch tool in three parts | [summary] |
| e | The Circuit (Emily Chang, Bloomberg Originals) | Recorded June 2026, about 70 minutes | Three second-hand write-ups checked against each other | [summary] |

---

## (a) Big Technology Podcast, July 2025 [primary text]

Source: singjupost.com transcript. Host: Alex Kantrowitz. Dario is the only guest.

### 1. Open source is not the key issue (continuing from where the previous round stopped)

- His judgement: open source in AI is not the same thing as open source in traditional software. With traditional open source you can see the source code and everyone can build on it together. A model only has its weights published, and you cannot read what is inside, so the more accurate name is open weights. Many of the benefits of open source do not hold here.
- When he looks at a new model he asks only one thing: is it good, and is it better than us at the tasks that matter. He does not care whether it is open source. He uses DeepSeek as the example: the fact that it is open source is not what matters.
- The host pushes on what happens when it is free and cheap. He corrects this on the spot: it is not free. The model is large, someone has to run inference in the cloud, and someone has to make inference fast.
- Going the other way, the things you can only do when you can see the weights (fine-tuning, looking at internal activations, steering) are things Anthropic is also gradually offering through the cloud.
- The larger point: he says he does not come from the business world and has never thought in terms of commoditisation, moats and which layer the value lands in. He thinks this has actually made his predictions more accurate. He puts this into a pattern that keeps repeating: in 2014 the machine learning community said this was just a fad and would not scale; later the enterprise world, the startup world and then investors each applied the previous generation's experience, and each group was proved wrong by exponential growth.

### 2. Personal history

- He grew up in San Francisco. When he was small the city had not yet been reshaped by the tech industry. The tech boom took off when he was in high school; he had no interest in it at all and found it boring.
- At the time he wanted to be a scientist. He liked physics and maths, wanted to discover basic scientific truths, and also wanted to do something that made the world better. Building websites or starting a company was not something he considered. He admits he could have learned things from the tech boom around him that would be useful now, but he was not paying attention.
- His mother is Jewish and his father was Italian (the host says this and he confirms it).
- He was always close to his parents. The deepest impression they left on him was a sense of responsibility: knowing right from wrong, and feeling responsible for the world. It was a loving home.
- He is close to his sister Daniela. The two of them decided early on that they would work together one day, but did not expect it to be on this scale.
- His father was ill for a long time and died in 2006.
- He went to Princeton intending to do theoretical physics, and in the first few months he worked on cosmology. His father died around then, and this was one of the reasons he turned to biology: he wanted to work on human disease. He started talking to people in the department who did biophysics and computational neuroscience, and that is how he changed direction.
- His later move to AI was a continuation of the same motive. After years in biology he felt the complexity of biological problems was beyond what humans could grasp: it takes hundreds or thousands of researchers, and those people find it hard to combine what each of them knows. He had just seen the progress in AI and felt it was the only technology that could get over this barrier.
- His father's illness was largely untreatable at the time. Within three or four years of his death, the cure rate for the disease rose from about 50% to about 95%.

### 2.1 How this history shapes his position

- The host says this is very unfair. He agrees, but turns straight to what it shows about how urgent it is to solve problems: the people who developed the treatment saved many lives, and if they had done it a few years earlier they would have saved more.
- So he says he understands better than almost anyone how urgent the benefits of AI are. When he talks about risk, he does so knowing the benefits.

### 3. Being called a doomer

- He says being called a doomer makes him very angry. The reason is the passage above: his father died because a treatment came a few years too late, and he understands the benefits of this technology.
- He mentions that when he wrote "Machines of Loving Grace" he set out all the ways AI could make life better for billions of people.
- He has a low opinion of the people on Twitter who shout for acceleration: he thinks they do not really care about the benefits the technology brings to people, and are just high on adrenaline and looking for something to cheer for. In his view these people have no moral standing to call him a doomer, and it has made him stop respecting them.
- Later in the interview he separates the real doomers from himself. Some people say it is already known that there is no way to make it safe; he has looked at those arguments and thinks they are a pile of things that do not hold together. He accepts that models are dangerous, including dangerous to humanity as a whole. He does not accept that it can be logically proved that they cannot be made safe.

### 4. Not watching Game of Thrones

- The host says someone claimed he does not watch it because it has nothing to do with impact. He corrects this: that is not the reason; it is because it is too negative. Half because of their situation and half because they are bad people, the characters end up making everything worse for everyone. What he likes is a situation where everyone ends up better off (positive sum).
- This is his typical way of correcting what others say about him: first he says that is not quite right, then he gives his own version.

### 5. What "impact" means

- He has seen many attempts to help people; some worked and some worked less well. His requirement is that helping people has to be strategic and has to involve thinking.
- This often means a long road that runs through a company and a lot of technical work, and looks as if it has no direct link to the people you ultimately want to help. He describes himself as always bending this arc in that direction.
- He went into AI because he felt biological problems could hardly be solved without it. He started his own company because he had worked at other companies and felt the way they were run was not really aimed at this kind of impact. There was a story there that was often used for recruiting, but over several years he came to see that the story was not sincere.

### 6. The OpenAI period and why he left

- The host says he controlled half of OpenAI's compute at the time and led GPT-3. He answers: that was true for a period, not all the time, for example during the stretch when GPT-3 was being scaled up.
- The host says his team was called "Pandas". He denies it several times: he did not come up with the name, and the team did not call itself that; maybe other people called it that, but he never used it himself.
- Where GPT-2 and GPT-3 came from: they were a by-product of their alignment research. He, Paul Christiano and several later Anthropic co-founders invented the method of reinforcement learning from human feedback, with the aim of getting models to follow human intent. The method did not work on GPT-1, a small model built by others, so they made the model bigger in order to study these methods at scale. At the time they also wanted to build a more scalable oversight method, which he says has only just started to work many years later.
- The conclusion he draws from this: safety and capability are tangled together more tightly than people think, and it is hard to work on only one and not the other.
- So what can really steer the field in a good direction is decisions at the level of the organisation: when to release, what to study internally first, what work to do on the systems. This was one of the reasons he and the other founders went off on their own.
- The host asks in return: since you were driving the most advanced car, would staying not have given you more control over safety? His answer: release decisions, corporate governance, personnel, how the company describes itself to the outside, deployment decisions; none of these are things the people who train the models can control.
- Then he talks about trust: the leaders of a company have to be trustworthy and their motives have to be sincere. However far you push the company forward technically, if the people you work for are not sincere in their motives, are not honest, and do not truly want to make the world better, it does not work; you are just contributing to something bad.

### 7. Responding to Jensen Huang's criticism

- The host relays: Jensen Huang said Dario thinks only he can build AI safely, and therefore wants to control the whole industry.
- His reaction is strong: he has never said anything like that, and he calls it the most outrageous lie he has heard. The host thinks he may have relayed it wrongly; he says the relay is accurate, it is the statement itself that is outrageous.
- He then uses the race to the top to rebut it. In a race to the bottom everyone competes on who ships fastest; it does not matter who wins, everyone loses. In a race to the top it does not matter who wins, everyone wins. The way to do it is to set the example first.
- Example: Anthropic was the first to publish a Responsible Scaling Policy. It did not say others were bad if they did not do the same, and it did not use the policy as a competitive advantage; it encouraged other companies to do it too. A few months later it turned out that people inside other companies had already wanted to push similar policies, and Anthropic going first gave them an argument to take to their leadership.
- The same approach applies to: making interpretability research public for everyone (even though it sometimes has commercial value), Constitutional AI, and dangerous capability evaluations.
- He also admits there is an interplay: to be an example, you have to be a commercial competitor that carries weight.
- Conclusion: he has never said anything close to the idea that only this company should build it, and he regards the claim as a bad-faith distortion.

### 8. SBF

- He met him only four or five times, does not understand his psychology, and cannot say why he did something so stupid and so unethical.
- Beforehand he had heard only a little: some people said he was hard to work with and was a move-fast-and-break-things type. His reaction at the time was that all of Silicon Valley is like that.
- How he handled it: non-voting shares and no board seat. His reasoning was that this person might be awful to deal with day to day, but he was bullish on AI and cared about AI safety, so taking the money made sense.
- Afterwards he admits: how severe that style turned out to be was far beyond what he had imagined.

### 9. The last question: could your desire for "impact" make you underestimate the chance that it cannot be controlled?

This is the longest answer in the whole interview, and it shows his full approach when he is challenged.

- First he sets out his record: he says he has warned about the dangers more than anyone else in the industry, and for that he has been criticised by people who run trillion-dollar companies and by US government officials, and has had all kinds of motives pinned on him that have nothing to do with what he says or does. He will keep saying it anyway.
- He sets out the balance of forces: he estimates the capital on the side of accelerating as fast as possible at somewhere from hundreds of billions to tens of trillions, possibly 20 trillion US dollars. Anthropic was then about 60 billion US dollars, which is large in absolute terms and small by comparison. He lists things he has been attacked for: opposing the proposed moratorium on state-level AI regulation, supporting chip export controls on China, and talking about AI's impact on the economy.
- He predicts: if he is right, within a few years AI will be the largest source of revenue and the largest industry in the world.
- The host presses again: you are still assuming it can be controlled. He answers:
  - This is not a roll of the dice. Some people say that if you think there is a 5% or 10% chance of things going wrong then you are gambling; he does not see it that way. It is a process with many steps: when the next generation of models is built, stricter testing comes with it; the closer they get to powerful models, the more he says and the heavier the measures.
  - When he feels that progress on handling risk is not keeping up with the pace of the technology, he speaks louder. That is why he has been speaking up more recently.
  - As for the claim that it cannot be controlled, he has not seen any evidence. Each generation of models has been more controllable. Models do go wrong in various ways, but only under very hard stress testing. This does not mean unexpected bad behaviour will never appear.
  - He gives the condition under which he would concede: if models move forward a few more years and alignment methods are still where they are today, he would be very worried, and would come out and argue for a major slowdown, or even say that everyone should stop, China included. He adds: they will not listen to me, so export controls are the more effective tool.
  - He warns about risk now so that there is no need to slow down: put money and people into safety techniques so that progress can continue.
  - The practical constraint: one company slowing down does not stop other companies, and does not stop geopolitical rivals who treat this as a matter of life and death. There is very little room to manoeuvre.
- What he does: invest in safety techniques, write essays on the importance of interpretability and similar directions, and make all safety research public, because it is a public good.
- To the host: if you have a better way to strike the balance, I would be glad to hear it. He says he thinks about this every night before he sleeps, because he has seen both the benefits and the risks with his own eyes.
- He gives an example to show that the risks are already happening: he mentions that Grok has had problems. People can laugh while models only talk; once models start to act, take part in manufacturing and handle medical interventions, it will not be funny.
- He criticises both ends:
  - At one end are the real doomers, who say it can be proved that it cannot be made safe. He thinks this is not serious.
  - At the other end are people sitting on 20 trillion US dollars of capital, with aligned interests, who say there should be no regulation for ten years and that anyone who worries about safety just wants to control the technology themselves. He thinks this is equally unserious.
- The phrase he uses for both ends is "intellectually and morally unserious".
- He says Anthropic uses research to back up what it says: an Economic Advisory Council, an Economic Index tracked in real time, and funding for outside research on economic impact.
- His closing appeal: more people are needed who think seriously, are more honest and are willing to speak against their own interests; less noise and fewer hot takes on Twitter, more actual research.
- He admits he has not done this perfectly, that no one can, and that he is only doing his best. He also hopes others will join in.

### 10. Speaking habits in this interview

- When he is misdescribed he corrects it at once, point by point (Pandas, Game of Thrones, half the compute being true only for a period).
- When his motives are called impure he gets angry and uses very strong words, but then comes back to concrete examples (the RSP, published research).
- He likes to set out the opponents' positions clearly, then criticise both ends in turn and place himself in the serious middle.
- He likes to state the conditions under which he would change his mind (if alignment techniques do not improve, I would argue for slowing down).
- He often ends sentences with a tag question (right?) and often says that he actually thinks something.
- He volunteers his limits: he is not perfect, he will make mistakes, and he is willing to listen if the other person has a better way.

---

## (b) People by WTF, Nikhil Kamath, February 2026 [primary text]

Source: singjupost.com transcript. Read from "Opportunities for Entrepreneurs in India" to the end. Dario is the only guest.

### 1. What Indian entrepreneurs can do

- The host first gives his own view: one big reason the US has so much venture capital is that its stock market is large and exits are possible (this is the host speaking).
- Dario: the opportunity is mainly at the application layer. Anthropic ships a new model every two or three months, so every two or three months there is a new batch of things that could not be done before and can be done now.
- He rebuts the idea that the API business will be commoditised: the range of what can be done keeps growing and keeps moving, so it will not be commoditised.
- A list of questions for an individual: what can I build on top of these models? What can I do that others cannot? What new ideas are there?
- Number: he says the number of users and the revenue in India have doubled since his last visit in October, a gap of about three to three and a half months.

### 2. Will you eat my business? (the host's pointed question)

- The host's numbers (not said by Dario): Anthropic is valued at about 380–400 billion US dollars, has raised 35 billion, and has revenue of about 15 billion that is growing fast. The host also cites the worries of the legal AI company Harvey.
- Dario's answer has three layers:
  1. Any business needs a moat; do not build just a thin wrapper. Putting a prompt around Claude or building a simple interface gives you no moat. Anyone can eat that kind of revenue, not only Anthropic, and it is not worth much.
  2. Different fields have different moats, and there are things that would be hard for Anthropic to do and that it does not want to take on specially. Example one: biology plus AI. He trained as a biologist himself, but most people at the company are AI scientists, product people and sales people, and crossing over would be very inefficient. Example two: financial services, which is heavily regulated and requires a lot of compliance knowledge; it would not pay for Anthropic to do it.
  3. To be frank, he will not promise never to build first-party products. The example is Claude Code: many people at the company write code, so it began as an internal tool. Because they are users themselves, they have a particular understanding of how to use models to write code, and so they became a strong competitor in coding. But this cannot be generalised to every industry.
- This passage shows a habit of his: he does not give the reassurance the other person wants to hear. He states the unwelcome truth first, then marks out where it applies.

### 3. What people in their twenties should learn and do

- General direction: human-centred work, work that involves dealing with people.
- Coding and software engineering are increasingly done by AI, and so are maths and science.
- The host distinguishes coding from engineering. He answers: coding gets taken over first; broader software engineering will take longer, but it too will be done end to end.
- What may still be left to humans: design, building things that are useful to users, knowing where the demand is, managing a group of AI models.
- The arithmetic of comparative advantage: even if you only do 5% of the task, that 5% is amplified, because the other 95% is done by AI, so you are in effect 20 times more productive. At 99% it gets harder. But in this middle zone there is more to do than people imagine.
- Another direction: the physical world, or work that blends three things together, people, the physical world and analytical ability (he refers to the radiologist example he gave earlier).
- The host presses again on which industry to choose if you want to make money within ten years. He answers:
  - Anything built on AI; or go to other parts of the AI supply chain, such as semiconductors, where there are elements of the physical world and traditional engineering.
  - Again, human-centred professions.
  - The point he makes most often: in a world where AI can generate anything, basic critical thinking may be the most important skill for success. You need the street smarts not to be fooled, not to believe fake things, not to be taken in.
- He explains in passing: Anthropic does not build models that generate images and video. There are several reasons, and the difficulty of telling real from fake is one of them. He hopes fake content can be kept under control, but advises everyone to prepare as if it cannot.

### 4. Will AI make people decline?

- The host says calculators ruined mental arithmetic and writing weakened memory. He first disagrees with the premise: he still does mental arithmetic often, because that keeps it connected to his thinking. Example: when he thinks through how much each user pays and therefore what the revenue is, he wants to work it out in his head without handing it to a calculator.
- Then he admits: used carelessly, it really can cost you important skills.
  - A student who has AI write their essay is in essence copying homework, and should not do it.
  - Anthropic has done research on programming: different ways of using it give different results. Some ways of using it reduce people's ability to write code, and some do not.
- The host asks whether humanity will get dumber. He answers: if it is deployed wrongly and without care, yes. Even if AI is always better than you, you can still learn the thing and enrich yourself. This is a choice for companies, individuals and society as a whole.

### 5. Open-source models, intellectual property, choosing a model

- The host mentions GLM5 and DeepSeek and asks whether one should choose open source every time.
- His answer:
  - Many of these models (especially those from China) are optimised for benchmarks, and are distilled from the large US labs. Example: someone built a held-out test set that had never been made public; these models score very high on the public software engineering benchmarks and do much worse on the held-out set.
  - The larger point: the economics of models are different from earlier technologies, and buyers have a strong preference for quality. He uses hiring as an analogy: the best programmer in the world and the ten-thousandth best are both very good, but anyone who has hired many people knows that ability follows a long-tailed distribution. Models are the same.
  - Within a certain range, price does not matter that much, and form factor does not matter that much either.
  - So he watches almost only one thing: making the model the smartest and the best at tasks. He thinks that in the long run only this matters.

### 6. Data, data centres, national sovereignty

- He supports building data centres around the world.
- The nature of data is changing: a lot of training now uses reinforcement learning environments, such as maths problems and agentic coding environments, where the model tries and fails over and over. You can call it synthetic data, or you can call it trial and error in an environment.
- So static data matters less than it used to, and dynamic data that the model generates itself matters more. Data is no longer the most central thing, but it is still useful.
- Most data on the public web can be obtained; data for specific languages may matter.
- Data that customers hand over for processing is a different matter: countries will legislate to require that it stays within their borders, and Europe has already done so. This is one reason to build data centres in each country and run inference locally.

### 7. Investment questions

- The host asks him to pick just one stock (and says Musk picked Google). He declines: he knows too much about publicly listed companies and should not answer.
- Changed to a sector: he is bullish on biotech, thinks it is about to have a renaissance driven by AI, and his intuition is that many diseases are close to being cured. He does not name companies, and does not say whether to bet on big pharma or small companies.
- Specific directions: therapies that lean towards being programmable and adjustable.
  - mRNA vaccines (he says they have run into trouble in the US for regrettable reasons).
  - Peptide therapies: small-molecule drugs offer limited room for adjustment, and improving one thing makes another worse; peptides are like something digital, where you can swap this amino acid or that one and optimise continuously.
  - Cell therapies such as CAR-T: take the cells out, re-engineer them to attack a specific cancer, and put them back.
- Asked whether stem cell therapy works: he says he is not up to date on the latest progress and that one should ask biologists working at the front line. Pressed on whether peptides will take off, he will only say that the design space is large.
- What this shows: when he does not know, he says so directly; and he will not place bets on other people's behalf.

### 8. How people who cannot code can use Claude Code

- The company is working to lower the barrier. Claude Cowork came about because they saw many non-technical users forcing themselves to use the command line. Cowork runs on the same engine, with an interface that is easier to pick up.
- This is a hands-on discipline; you mostly learn by doing. There are also courses you can take.
- There is a department inside the company called the "Ministry of Education", which will put out more videos teaching how to use agents and how to write prompts.

### 9. Ending: what do you know that we do not?

- He first denies holding any secret: most of his views can be worked out from public information.
- What he really wants to say is something he has run into again and again over the past ten years. People cannot help thinking: surely not, it is too strange, the change is too big, someone must be in charge, nobody believes this. Yet if you simply follow the simple curve forward, or reason it through honestly, you arrive at conclusions that almost no one believes, and they are often right.
- He describes this as an almost free way to predict the future; his catchphrase is "it stands to reason".
- But he adds a limit: pure logic alone does not work; that is another common mistake. It takes a small amount of empirical observation plus reasoning from basic principles. Anyone can use this method, yet very few people actually do.

### 10. Numbers and facts in this interview (by who said them)

- Dario: a new model every two or three months; Indian users and revenue doubling in a little over three months; comparative advantage 5% → 20 times; the gap between public benchmarks and the held-out set.
- Host: valuation of 380–400 billion US dollars, 35 billion raised, 15 billion in revenue.

---

## (c) The Oprah Podcast, May 2026 [primary text]

Source: singjupost.com transcript (the page says recorded 19 May, released 20 May). The guests are Dario and Daniela; they are recorded separately below.

### 1. A life without friction (continuing from the previous round)

Dario:

- He lifts the question up a level: this is not really a question about AI but a question about people, which AI simply lets us see more clearly. The question is what counts as a meaningful life.
- His distinction: some suffering is simply better removed; some challenges are foundational and should never be removed.
  - The example of the first kind is his father's death. He says it is almost exactly 20 years since his father died, and a more reliable treatment appeared a few years later. He wishes that treatment had come sooner. Of course he learned from it, but the world would be better without it having happened.
  - Examples of the second kind: the ordinary experiences of growing up; the mistakes the company has made, the mistakes they have made as leaders, and what they learned from them.
- Conclusion: learning from challenges, overcoming difficulty, practising something to mastery, learning to get along with people; any future that loses these is not a good future.
- A small aside: Oprah says Claude can write novels, surely. He says it is not there yet; it cannot write a good one.

Daniela (recorded separately):

- She describes the learning mode in a university setting: Claude does not write the student's assignment for them, and instead asks whether they have done the reading and what they did not understand.
- She says that she cannot program but used Claude to build a website; and she tells of a lawyer friend who, after talking with Claude, changed career to write a book, with Claude as a sparring partner and not a ghostwriter.

### 2. The dispute with the Pentagon

Dario:

- He first states his position: they were already working with the military and had provided models. Both he and Daniela believe the country needs to be defended. But if what is done goes against the country's values, that defence is not worth it.
- Two uses they do not accept:
  1. Fully autonomous weapons. His picture: an army of drones, no human soldiers, one person with a finger on the button.
  2. Mass surveillance of the country's own people.
- He thinks these two limits are very reasonable; the Pentagon did not see it that way, so the talks failed. He says the other companies all agreed afterwards.
- The decision process: the co-founders met around a table. They all knew this could be very bad for the company (he swears at this point), but they just could not do it. The founders were completely unanimous. The mood at the time was: we hope they do not do this, but if it comes, let it come.
- Oprah asks whether he was afraid. He says plainly that he was.
- The worst case: at different times the other side made threats, saying it would not only keep Anthropic out of government business but could also stop other companies from doing business with it; or that any company dealing with the government could not work with it, and that is nearly every company.
- His judgement at the time: this was plainly wrong, everyone knew it, many people would be on their side, and they should be able to get through it. But they were not sure. There were moments of wondering whether they were wrong and whether the company would be finished.
- The yardstick for the decision: a question they had discussed before founding the company, which is whether, if they gave way here, their past selves would be proud of their present selves. He says that asking it this way made it clear.

Daniela (recorded separately):

- She also admits to being afraid, and admits she thought the company might be finished; she does not want to dress it up.
- Her reasoning: the founders all felt this was the right thing. If they sacrificed these values, the company would no longer be the one they set out to build.
- Her way of putting it is that the company deals in policy, not politics: this was a policy disagreement, not a political one. Anthropic was the first AI company to work with the national security agencies, and declines only in these two areas.
- She points out that this was not an isolated decision; a string of smaller decisions came before it and laid the ground.

### 3. The earlier decisions that laid the ground

- No advertising (told by Daniela): people talk to AI about their health, their children, their finances and their conflicts with the people who matter to them. The founders never hesitated. Inside the company and among investors there were voices saying this is good revenue and everyone does it; their answer was that they would find another way.
- Opposing the proposal to ban states from regulating AI (told by Dario):
  - Background: he says the mood across the tech world in 2025 was to charge ahead, and worrying about risk was given all sorts of politicised labels.
  - In mid-2025 there was a proposal in Congress to ban states from regulating AI, with no rules set at the federal level either, which amounted to no oversight at all.
  - They were certainly not going to support it; the struggle was over whether to stay silent or oppose it publicly. Many people advised against: it would wreck every political relationship, and the other companies would all hate you. He admits that some of these consequences really did happen.
  - They decided it went to the company's core values and had to be said. He wrote an opinion piece in The New York Times, which he says was about the loudest voice they could raise.
  - Result: the proposal was voted down in the Senate 99 to 1. His summary: they did not make many friends, but they were on the right side.
- Supporting California's SB 1047 (told by Daniela): they thought the text was imperfect, but on the whole having rules was better than having none. The whole tech industry opposed it. Both of them received many angry emails from former colleagues and investors.

### 4. Ordinary people's sense of powerlessness, and "trust"

Dario:

- Oprah says people feel they have no say. He adds a comparison: it is like being a passenger on a train.
- He admits this is the core problem, and that no company, Anthropic included, has handled it well: how to make everyone a participant in this. He thinks humanity is going through the biggest change in several hundred years.
- Using the product is a kind of participation, but something is missing. They have tried letting ordinary citizens give input on Claude's constitution, but he says that was only a small step.
- He says plainly that he does not know what the answer is, only that a piece is missing here.
- Oprah cites something he said before: technology can only spread at the speed of trust. He confirms it and says trust is very scarce right now.
- His reading of public opinion: most people's view of this technology is negative, and the polls show it too. He says that, honestly, Anthropic is slightly better than the others, but he does not go on to praise it further.
- Asked whether it deserves to be viewed negatively: he says it is mixed. The benefits are real, but the industry has not communicated with people in the right way, and has not helped everyone see where the benefits are and how they will be shared.

Daniela (recorded separately): one item in the company culture is called "hold light and shade", seeing the bright side and the dark side at the same time.

### 5. Jobs

Dario:

- Oprah mentions that he has said half of entry-level jobs will disappear. He answers: that is the bad path. Every time, what he has said is that this is what happens if we get it wrong, and that there is a better path if we get it right. Because the benefits have not yet been made visible to people, the bad news is easier to remember.
- If we simply charge ahead at full speed, what he said about entry-level jobs will certainly happen. If, alongside deployment, we find ways to help people adapt and think through what government should do, there is a path to a better world, in which people do completely different work.
- He does not want to dress it up: this is not easy. He distinguishes between reframing it and admitting the problem is hard and really has to be solved. He worries that reframing amounts to saying the bad things will not happen and new jobs will naturally appear. There may be new jobs, but they will not appear on their own; it depends on companies, the public and government.
- Oprah sums up that both things are true. He adds: the second (the good side) only happens if we get it right.
- On social media and AI: social media claimed to connect people, but in a way that was somewhat fake. Talking to AI is not talking to a person, but it does not replace contact between people and can even encourage it.
- On there being no way back: this technology will not go away, just as trains and steam engines did not go away.

Daniela (recorded separately):

- Being afraid and not using it will not make the problem go away. Knowledge is power; only by using it do you have a view and a say.
- Anthropic does not allow people under 18 to use it. She has read Jonathan Haidt's The Anxious Generation. Her view: children using AI to learn can have benefits, but an adult needs to be present.
- Jobs may not disappear, but what is asked of people will change. The doctor example: once AI is good at diagnosis, patients still want a doctor, and what they want is a hands-on examination, someone who notices emotions, and time for empathy.
- She worries about gaps between groups in usage: the share of women using AI is much lower than that of men.
- She compares AI to the internet: back then some people also said they would not go online, and now everyone has to.

### 6. Mythos

Dario:

- A smarter model comes out every few months, and Mythos is the latest. Because of some new discoveries a few months before training started, this jump was especially large.
- When they test a model they test everything: translation, recommending an investment portfolio, finding vulnerabilities in code. On the last of these they found it was far stronger than human software engineers and could find ways to break into code. He stresses that this was not designed on purpose. It is very strong at both attack and defence.
- Their reaction: this thing is somewhat like a weapon and should not be given to everyone right away.
- What they did: hand it first to the most critical companies in internet infrastructure (top banks, and software makers such as Apple, Microsoft and Google) so that they could fix the vulnerabilities first. The idea is to let defenders get it before attackers.
- Numbers: it has been given to about 40 companies. A few days earlier there was a post saying that one well-known company had used it to find and fix more vulnerabilities in a week than in the whole previous year.
- The hope: by the end of this year many problems will have been fixed and the world will be safer than before. The period in between is the dangerous one.
- Oprah mentions that people worry about bioterrorism; he says they are right to worry.

### 7. Sleep and stress

Dario:

- Asked whether he sleeps well, he says honestly that he does not sleep all that well (Daniela says neither of them does).
- What he worries about is not only Mythos but everything; at the core is wanting to get things right. He says that however good the motives are, things are extremely complicated.
- His judgement of himself: he will certainly get some things wrong; the real question is whether he can get the big things right.

### 8. How he keeps himself from getting a big head

Dario tells one specific story:

- Numbers: the company now has about 3,500 people; six months ago it had about 1,200.
- He often talks to everyone on the company's internal Slack. He has a channel of his own, where normally only he posts, but he encourages others to speak.
- At one all-hands meeting he said something that was not well judged. An employee wrote directly in his channel: that was badly put, it upset people, and it should not have been said.
- His first reaction was to feel like a fool. He paused for two minutes, then came round to feeling glad that someone was willing to say it, and replied with thanks.
- Afterwards many people messaged him privately to say they had not realised you could push back like that, directly, against the CEO of a company of several thousand people.

Daniela (recorded separately):

- Everything comes back to the mission. She mentions the public benefit corporation structure and the pledge to donate 80%.
- Her friends are still the ones from high school and university, and they speak plainly to her.
- When the company started, among the first seven or eight people only one had one child; now there are 11 children in all. She thinks having a family and a life outside work keeps people grounded.
- The two of them keep each other in check; all the co-founders are still at the company; employees can raise objections through their managers or through anonymous channels.

### 9. Why believe they can get it right

Dario:

- Honestly, he has never been sure. They believe they are doing their best, but the decisions are complicated. Take Mythos: give it to more people faster, or to fewer people more slowly, and whom to trust. So besides getting the principles right, the details all have to be right too.
- What gives him hope is precisely that they worry about it every day and are close to paranoid about it. But he says at once that this is no guarantee: they have already made mistakes and will make more.

### 10. What he wants the public to remember

Dario:

- Something very big is happening. This is not cryptocurrency, not the mobile internet, not a new gadget or a buzzword.
- It is being built by very few people, yet it is happening to all of humanity, and it has to be made useful for everyone.
- Everyone has to get the decisions right together, and face the changes to daily life, work, government and civil liberties. If we get it right, all of these could be better than before: many diseases cured, life more interesting. If we get it wrong, it could easily look very different.
- This depends on everyone. He admits that some people are placed closer to the centre, and says that this itself should change. There is no single fix; many things have to be done.

Daniela (recorded separately): the benefits and the risks are both real, and neither should be overstated; this is not something tech companies can do alone, and they should not do it alone; the first step is not to fear it, but to learn, ask questions and stay critical.

### 11. What is a life well lived

Dario:

- He says he means the same as Daniela and is only putting it differently: always acting with dignity and with principle. Looking back, not being ashamed of what you did, and not regretting that you should have done otherwise at the time.
- People make mistakes, but you should put every bit of effort into getting things right.
- He speaks of responsibility: to the co-founders and the people around him, to users, and to people across the country and the world.
- In the end you should be able to say that all of this pointed towards one consistent goal. It may not work out; you may get it wrong; you may make big mistakes. But having a clear vision and pursuing it with integrity is the only thing you can control. He says this matters more than the outcome, and also says that of course he wants a good outcome.
- His own words include this line: "doing that is all you can control".

Daniela (recorded separately): a life well lived is having autonomy and using it to become the best version of yourself, being able to reflect and to learn from mistakes.

### 12. Speaking habits in this interview

- When he speaks to a general audience his sentences are short and his comparisons everyday (train passenger, steam engine, weapon, defenders and attackers).
- He repeatedly opens by saying he is being honest or that he does not want to dress things up, and then gives an answer that does not flatter (sleeps badly, was afraid, is not sure, will make mistakes).
- He likes the pattern that both things are true, but the good one only happens if we get it right.
- When he talks about principle he always pairs it with a specific event (The New York Times piece, 99 to 1, being criticised by an employee on Slack).
- He says directly that he does not know the answer, but points out what is missing.

---

## (d) The Builders, July 2026

The full video subtitles for this interview were read later; see video-2026-b.md.

## (e) The Circuit, June 2026

The full video subtitles for this interview were read later; see video-2026-a.md.

## Synthesis across interviews (this part is my judgement, not wording from the sources)

### Positions that keep recurring

1. Follow the curve forward. The academics of 2014, later the enterprise world, the investors, and the people who laughed at GPT-2 in 2019 are all put by him in the group that applies the previous generation's experience. His standard answer is that today's limitation will not be a limitation in six to twelve months (a, b, d, e).
2. The benefits are urgent, and that is why he talks about risk. His father's death is the anchor he returns to every time (a, c).
3. He criticises both ends: at one end the people who say it definitely cannot be made safe, at the other the people who say leave everything alone. He places himself in the middle, where actual work has to be done (a, e).
4. The reason he left OpenAI was trust and honesty, not the safety disagreement in itself. He put it most strongly in 2025 (working for insincere people amounts to contributing to something bad) and more abstractly in 2026 (disagreements in good faith can be resolved, those in bad faith cannot) (a, d, e).
5. Set the example and let others catch up: do it first, publish the method, do not use it as a weapon (a, e).
6. Model quality is the only thing that matters in the long run; open source, price and form are all secondary (a, b, e).
7. His advice to young people is stable: do work that deals with people, work in the physical world, and things built on AI; the most important thing is critical thinking (b, e).
8. Power needs checks and balances, including on him: the Trust can remove him, employees can push back to his face, and what he says at an all-hands meeting does not count as a decision (c, d, e).

### How he makes hard decisions

- He first asks whether this is where the company's core values lie. If so, he says it publicly and accepts the cost of offending people (the state regulation proposal, the Pentagon).
- He tests it by asking whether his past self would be proud of his present self (c).
- He admits fear and uncertainty, and does not present the decision as easy (c).
- He sees a decision as a many-step dial that can be adjusted, not a one-off bet (a, e). He will state the conditions under which he would change his mind.
- He takes responsibility only for the part he can control: we will not do it, but we will not stop others; have a clear vision and act with integrity, and the outcome cannot be controlled (c, d).

### How he answers challenges

- He first corrects the facts or the way he was relayed, and does not let a wrong premise stand.
- He first accepts the part of the question that is right (for example, agreeing that elected leaders should decide, or that it is rational not to trust them).
- He breaks the question apart or redefines it (it depends what you mean; this is really a question about people).
- He offers a concrete record as evidence, not a guarantee.
- What he will not do, he says directly he will not do: naming names, recommending stocks, answering biology questions he does not know about, promising never to build first-party products.
- When his motives are called impure he gets visibly angry (strongest in a; the same with the marketing accusation in e).

### Verbal habits

- Framing words he uses often: exponential curve, race to the top, red lines, checks and balances, dial, growing the pie, comparative advantage, good faith.
- He likes analogies: train passenger, surgeon, aviation safety, X-ray, loyalty review, doomsday device, chess.
- Common sentence patterns, in paraphrase: I actually think...; to be honest...; I do not want to dress this up...; both things are true; right?
- He habitually adds a limit straight after an affirmation (but this is not a guarantee; but this cannot be generalised to every industry).
- With a general audience (c) his sentences are short and his analogies everyday; with industry hosts (a, b, e) he gives numbers and mechanisms.

---

## Parts I could not read word for word (listed as they are)

1. (d) The Builders: both happyscribe pages returned 403. I did not get the automatic transcript on the iHeart page word for word; I only got the fetch tool's close paraphrase in three parts. Speaker labels are uncertain in several places. The audio has not been checked.
2. (e) The Circuit: there is no official transcript. The content comes from a condensed Chinese compilation, a paraphrase of a third-party automatic transcript, and an English summary. In six places the speaker attributions contradict each other; these are marked as attribution uncertain. The numbers (80 times, 271 vulnerabilities, 3,000 people and so on) have not been verified against the video.
3. (a)(b)(c): what I read are singjupost's third-party transcripts, not official ones, and they were not checked against the audio. This time I read only the second half; the first half was read in the previous round and I did not reread it.
4. The transcript on the omny.fm show page is loaded dynamically and I could not get it; Kaleidoscope's Substack has only a promotional blurb; the htx.com page came back empty.
5. The profile page on ceointerviews.ai also lists a batch of appearances and statements from September to December 2026 (the UN Security Council, the IPO, the long essay in December and so on). These are outside the scope of this task, I have not verified them, and these notes do not use them.

## Source links

- (a) https://singjupost.com/transcript-anthropic-ceo-dario-amodeis-interview-on-big-technology-podcast/
- (b) https://singjupost.com/people-by-wtf-w-dario-amodei-the-ai-tsunami-is-here-transcript/
- (c) https://singjupost.com/oprah-podcast-w-co-founders-of-claude-ai-transcript/
- (d) https://www.iheart.com/podcast/105-techstuff-26941194/episode/the-builders-dario-daniela-amodei-348597952/ ; corroboration https://finance.biggo.com/podcast/667528a17c6176a9 ; show information https://omny.fm/shows/the-builders/dario-and-daniela-amodei-this-is-gonna-determine-the-fate-of-nations-and-the-future-of-humanity
- (e) https://news.qq.com/rain/a/20260707A03CN300 ; https://ceointerviews.ai/interview/1056451/ ; https://dealroom.co/news/seedv-6-inside-the-mind-of-anthropic-ceo-dario-amodei/
