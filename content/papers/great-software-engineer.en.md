---
title: "What Makes a Great Software Engineer?"
date: 2026-12-16
type: paper
publish: true
description: "An ICSE 2015 paper that interviews 59 experienced engineers at Microsoft and organizes 53 attributes of great software engineers into four areas: personal characteristics, decision making, teammates, and the software product."
---
## Bibliographic Information

- title: What Makes A Great Software Engineer?
- authors: Paul Luo Li, Amy J. Ko, Jiamin Zhu
- institution: Microsoft; The Information School, University of Washington
- venue / publisher: ICSE
- publication year: 2015
- link / code & data:
  - paper: https://faculty.washington.edu/ajko/papers/Li2015GreatEngineers.pdf

---

## TL;DR

![Figure 1](../../assets/great-software-engineer/figure-1.png)

- All we really knew about what makes a "great software engineer" were vague stereotypes like "excellent communicators" and "great teammates."
- This study interviews 59 software engineers at Microsoft and finds 53 attributes of great engineers.
- From that, it suggests that good software engineering isn't just about technology. Understanding your teammates and your organization well matters too.

---

## Summary

### Motivation

- Software engineering research has covered a lot of the factors that make or break a project. e.g., processes, tools, programming languages, requirements elicitation. But it has rarely looked at the most basic factor of all: the engineer.
- "What makes a great software engineer?" is a question everyone wants answered. Companies want to hire great engineers and keep them, universities want to train them, and new engineers want to become them.
- But the research so far has two big limitations.
  - Not enough research: there isn't much work on software engineers specifically. Most of it just studies what makes a good employee in general.
  - Prescriptive, not descriptive: even when a study does focus on software engineers, it doesn't describe great software engineers as they are. It's done in order to design a curriculum for becoming one.
- So the goal of this study follows naturally: "Let's collect the attributes of great software engineers just as they are."

### Method

- To answer the question, the authors run interviews. They picked Microsoft, a company with all kinds of engineering needs.
- Interview procedure
  - Checking expertise: people at Microsoft who are Software Development Engineer Level 2 or above.
  - Stratified random sampling: these people are split into buckets by "product × experience level," and a set number is picked from each bucket. In practice, though, the authors emailed people at random and ended up interviewing the 59 who replied.
  - Interview format: a one-hour semi-structured interview with each person.
- The key question is this: "Think back to someone you've worked with that you thought was a great software engineer. What were some attributes that made the person 'great' in your mind?"
- The collected answers are then coded with a grounded theory approach. That means finding every meaningful statement and sorting it by some criterion.
  - For example, say a participant says, "... is always interested in new things ...". That statement then gets coded as the attribute 'Curious'.

### Results

- The analysis turned up 53 attributes of great engineers. In short, here's the picture of a great engineer that the participants painted.
  - They're passionate about their work and never stop improving.
  - They build and maintain practical decision-making models based on theory and experience.
  - They grow their ability to build software that's elegant, creative, and anticipates future needs.
  - They weigh tradeoffs at many levels of abstraction, from low-level technical details to big-picture strategy.
  - Their teammates trust them and want to work with them.
- Of course, most of these are probably just traits of a good employee or, more broadly, a good person. But picking out the ones that make a great software engineer is what makes this study worthwhile.
- Anyway, here are the 53 attributes.

#### Personal characteristics

- The first area is about what kind of person the engineer is. Participants felt that many of these attributes are traits formed while growing up, so they're hard (maybe impossible) to change.
- The authors go into detail on four of them.
  - **Improving:** They're never satisfied with the status quo and keep trying to improve themselves, their product, and their surroundings. Nobody starts out as a great engineer. On top of that, the software field changes fast, so if you stop learning, you can't become great or stay great.
  - **Passionate:** They're interested in the work itself, not in outside rewards like a paycheck. Participants thought that high quality takes a good fit between a person's passion and the project. Even a great engineer loses motivation and underperforms in the wrong place.
  - **Open-minded:** When new information comes in, they change their thinking, with good judgment. This matters for two reasons. First, outcomes in software are hard to predict. e.g., back when Myspace was already around, nobody knew Facebook would explode. Second, software products are big, complex, and always changing, so it's hard to understand the whole thing. That's why you have to stay willing to change your mind.
  - **Data-driven:** They measure their own actions and their product, and evaluate the results. The idea is that, whenever possible, decisions should be made with data, not intuition or arguments. It's also a way to avoid confirmation bias, where you only take in information that fits what you already think.
- The other 14 are: systematic, productive, perseverant, hardworking, curious, risk-taking, adaptable, self-reliant (solving problems on their own initiative), self-aware, aligned (with the product's goals), executing, prideful, creating (wanting to build things), and focused.

#### Decision making

- The second area is the ability to make decisions. Participants stressed that book knowledge alone isn't enough. A great engineer doesn't just know how things should go. They also know how things can go, and how they're likely to go, in the messy real world.
- These decisions rest on knowledge of the context. Participants named five kinds of knowledge: the technical domain, customers and the business, tools and building materials (e.g., fundamentals like data structures and algorithms), engineering processes (e.g., code reviews, unit tests), and people and the organization.
  - **Knowledgeable about people and the organization:** This means knowing what your teammates are responsible for, what they know, and what their tendencies are. If you know who owns what, you can find the stakeholders for a decision and get aligned with them. If you know who knows what, you can find the right person to ask for help, and if you're a leader, you can put a senior person where experience is needed. If you know people's tendencies, you can adapt your approach to each person and get the outcome you want.
  - **Sees the forest and the trees:** They look at a situation at many levels of abstraction, such as technical details, industry trends, the company's vision, and what customers and the business need. That keeps them from getting stuck in local optimization and lets them make the best decision overall.
  - **Updates their mental models:** They weigh the changes around them and keep the models in their head up to date. If being open-minded is the willingness to change your thinking, this is the process of actually changing it. Sometimes you have to boldly throw out an existing model (painful as that may be). e.g., in the old days, you counted instructions when optimizing performance. But processors kept getting faster and memory references didn't, so at some point counting memory references became the right thing to do.
  - **Handles complexity:** They grasp and reason about complex, tangled ideas. At Microsoft in particular, products have to stack new technology on top of many layers of existing technology, so it was important to picture the dependencies accurately in your head.
- The one that's left is "models states and outcomes." That is, building a model in your head that links the current state, the possible actions, the probabilistic outcomes, and the value of those outcomes.

#### Relationships with teammates

- The third is how they deal with other people. Participants felt that a great engineer should have a good influence on teammates. Many of the participants were leads or managers, and for them, that was also an important part of the job.
- Among these, the authors go into detail on the ones about communication, as follows.
  - **Creates shared context:** This is what participants named as the heart of effective communication. It means getting the other person to understand the situation, and to do that, they tailor the message to the other person's perspective and level. Software is built by many people together, so everyone having the same understanding is a must for success. This skill matters more as you move up, because you talk more and more with people who see the situation differently, like partner teams, customers, and management.
  - **Creates shared success:** They make sure everyone involved succeeds. If needed, they make personal compromises too. Software development brings together people whose personal motivations and organizational goals differ, so someone has to get everyone making decisions toward one shared goal. This goes both ways between managers and individual contributors. Managers need to put engineers in a position to succeed, and engineers, who know the details better, need to warn their managers ahead of time about problems down the road. The authors think this attribute helps avoid a "time famine," a situation where crises hit the team because there's no shared understanding of status and goals.
  - **Creates a safe haven:** They create an environment where teammates can learn from mistakes without worrying about being penalized. It's an attribute mostly expected of leaders. When people are afraid of mistakes, they grow more slowly, and people leave teams where it's hard to grow.
  - **Honest:** This was named the most important attribute when it comes to trust. They don't spin the situation in their own favor, and they give information you can rely on, because teammates have to act on that information. And when a problem comes up, they don't waste time shifting the blame. They focus on solving it.
- The other 13 are: integrates contexts, well-mannered, acquires context, not making it personal, mentoring, raises challenges, walking-the-walk, manages expectations, has a good reputation, stands their ground *(Author's note. Especially under pressure, not giving up too easily on the principles that make for good software.)*, trading favors, personable, and asks for help.

#### Software product

- The last area is the software itself that the engineer builds. Just as artists recognize other artists' masterpieces, participants saw beauty in the software that great engineers build.
- The authors go into detail on three attributes.
  - **Elegant:** What was picked as most important is an elegant, simple design. Complex solutions mean more bugs and higher maintenance costs, and a design that's brittle to change is also expensive to fix.
  - **Creative:** They come up with new solutions based on an understanding of the problem's constraints, the existing solutions, and the limits of those solutions. But this also includes knowing when not to be creative. Known solutions usually cost less and have fewer errors, so reinventing what already exists is a waste. Still, new problems come up often in software, so the ability to come up with new solutions is still needed.
  - **Anticipates needs:** They build software so that it can handle even future requirements that nobody could know about when it was first built. The future needs participants brought up most were scale (e.g., more users), feasibility (e.g., things that become possible as technology advances), and integration (e.g., working with other products). One participant gave the example of the chat program QQ: it was designed when it had a few million users, and it still works at hundreds of millions. But this is also the attribute participants warned about the most. It's easy to over-prepare for an uncertain future and pay a high price for flexibility you never need. One participant said that trying to predict the future is foolish in the first place, and that they'd rather design for today's needs and refactor when necessary.
- The other 6 are: makes tradeoffs (making the tradeoffs explicit), attentive to details, fitted (a design that fits its surrounding context), evolving (breaking the structure into pieces so that many people can each improve it), long-termed, and carefully constructed.

### Limitations

- The authors point out three main limitations.
  - First, the definition of "software engineer" isn't clear. In this study, the authors and the participants mostly went into the interviews understanding it as "someone who writes code that customers will use."
  - Next, there are limits to the interviews and the analysis. Participants probably only mentioned the few standout attributes that came to mind on the spot.
  - Last, there are limits to the sample. It's a single company, Microsoft, and only 59 of its tens of thousands of engineers at that. Only 3 were women, and all of them worked in Seattle. So we can't tell whether the same results would show up in other cultures, in organizations with a different size and different practices like start-ups, or in industries where software isn't the core business, like finance or retail.
- Even so, the authors think the results are meaningful because they come from a successful organization that makes software used by billions of people.

### Discussion

- The authors draw three implications from their list of attributes.
  1. Productivity is just one measure of excellence. Software engineering isn't a purely technical job. It's a sociotechnical one, with people tangled up in it. Great software engineers look at their work from many angles. e.g., managing expectations with their managers, creating a safe haven for the people who report to them, asking teammates for help, creating shared success with partners, and being perseverant themselves.
  2. Good decision-making is key. Yet the software engineering literature has barely touched it. Whatever the job, the options are endless and the outcomes are always unclear. Even so, we always have to choose, and those choices determine overall excellence.
  3. The ability to learn new technical skills matters more than any particular skill. Participants used different technologies even within the same division, and there was no consensus that any one technical topic is essential. Instead, most of them stressed that you have to keep learning new skills, and nearly all saw this as a core attribute of great engineers.
- The authors also suggest who can use these results and how.
  - Researchers: Existing research has focused on processes, cost estimation, coordination, and requirements engineering. But some attributes haven't been considered until now, like being aligned with the organization or creating a safe haven. As far as the authors know, there also aren't any tools that help you write well-mannered emails or weigh tradeoffs when making a decision. And if someone builds measures for these attributes, their effects on teams and outcomes can be studied rigorously.
  - New engineers: It's a list that tells them what to aim for. They can also use it to gauge whether a team they're applying to is a good fit, or to present themselves in resumes and interviews.
  - Managers: They can use it to grow leadership attributes like mentoring and walking the walk in themselves, to hire people who fit the team, and to build a culture where great engineers gather, grow, and stay.
  - Educators: Decision-making is a core skill, yet it's missing from the ACM curricula, so it's worth adding a course on it. Also, most of the attributes are about the "how," not the "what," while classes mostly teach knowledge and skills, that is, the "what." Finally, for things that are hard to teach in school, like solving problems on your own initiative (self-reliant), students should at least be told that such things exist.

---

## Reflections

- We probably can't have them all, but let's keep honing ourselves so that we aren't badly lacking in any of the 53 attributes. Becoming a good professional isn't unrelated to becoming a good person.
- Methodologically, I wonder if the codes overlap too much. For example, labels that can't really be pulled apart, like "open-minded" and "updates their mental models," might have been better merged into one with a bit of quantitative analysis.

---

## Takeaways

- Your attitude and the way you work are what make a good engineer.

---

## Next reading

- None

---

#software #organization #expertise
