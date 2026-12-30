# Adoption and the frontline

Nakul Jain. Draft v0.2, 30 December 2026. Not published.

Building the technology has been one of the easier parts of this work. What makes the difference is how it reaches the ground, how it is deployed, and how it is adopted and used. On a product podcast in April 2026, I said you do not want to create a system that the teachers or the students will reject, or that makes them fear it might replace the work they do.

When AI in public systems fails to scale, the diagnosis is almost always about the model: more training data, better evaluation, more languages, cheaper inference. I think that diagnosis is almost always wrong. The harder part is everything around the model. Who has to use it. What their day already looks like. Who is paying for the time it takes to make the thing work. Where the citizen goes when the model is wrong.

## The frontline worker carries the cost of making it work

Every AI deployment in a public system has someone absorbing the cost of making it work. Most of the time that is a frontline worker. She learns the tool, troubleshoots it, and re-explains it.

A funded pilot pays for the model, the engineering, the evaluation, and sometimes the launch. It does not pay for the worker who learns the tool, trains others, troubleshoots it, enters data into it, checks what it produces, handles the citizens who interact with it, and re-explains decisions to her supervisor. That is time on top of an already heavy day. When the pilot ends and the deployment quietly stops, it gets called an evaluation finding. It is a labour cost nobody chose to budget for.

Frontline workers are often treated as users of software. They are also the layer that absorbs whatever each digital scheme drops on them.

## Several apps for one worker

A health worker at village level works on several programmes at once. A TB programme, a non-communicable disease programme, maternal and child health, and others can each give the same worker their own application, their own tools and their own way of reporting. The same data can end up being entered more than once.

There has been talk for years of one app for public health workers. The idea I have worked on is a shared workflow: the worker sees the households to visit and what to ask, the data goes to the right programme systems, and a new AI tool can be added into that workflow instead of becoming another app the worker has to learn.

## Resistance, fear of replacement, and trust

When a new system changes how people work, or how they collect data, resistance is common. I have seen this often in the field. It needs training, and it needs the tool to be easier to use, so that people can see it will help them over time. It is not the case that a new product arrives and everyone starts using it.

Some stakeholders worry they will be replaced. One doctor, asked to help annotate data for a clinical decision support tool, asked why he should help if the tool would eventually replace him. Others worry about blame: if something goes wrong, they will have to take responsibility. Field workers can struggle to use an AI tool in the way they use a rule-based system, and there is a trust deficit.

Even ordinary software needs handholding. AI is newer, because it can make a decision that was not written in advance by a person. So it matters more that the people using it are comfortable with it, and build trust in it.

In rural areas there are extra questions: how to get acceptance, how to get adoption, and how to make sure training happens in the field.

In The New Times in March 2026, I said poor adoption is often the result of too little contextualisation. Language, cultural differences, unsuitable data, and changes in workload that nobody anticipated can all undermine a system that works well in a controlled setting. I also said that when AI systems make incorrect decisions, it is the end user who bears the consequences, which is why responsibility has to be built into every stage.

In 2023 I said our solutions are designed with a human in the loop, to complement and support the people doing the work rather than replace them.

## Check how the tool is actually used

A model can do well on benchmarks, and the dashboard can show healthy usage numbers, and you can still be wrong about what is happening on the ground. What the dashboard shows is what people submit through the tool, not what they do around it. The question I have started asking at the start of a deployment is how we will know if the tool is being used the way we think it is. We now build that check into the design from the start. The difference between what people submit and what they do is some of the most useful information about whether a deployment is on track, and it does not show up in model metrics.

Building a large app for a health system can take a good team a few months. Getting it used can take years.

## When the model is wrong

Most public systems have grievance mechanisms designed for human errors and human discretion. They are not yet built for errors that come out of a model. When a citizen disagrees with what the model said, there is often no clear place to go, and the frontline worker gets asked to deal with it.

## Public sources

- Product Talk with Malthi SS, 10 April 2026. https://www.youtube.com/watch?v=NCqB3A4qcLs
- Tech Talk with Nakul Jain, Tech with Sukant, 25 June 2024. https://www.youtube.com/watch?v=2rA32w06idc
- ETHealthWorld, "It's time to unlock the potentials of AI in Public Health", 5 October 2023. https://www.youtube.com/watch?v=tfSmgeTW1Zk
- The New Times, 31 March 2026. https://www.newtimes.co.rw/article/34515/news/technology/from-india-to-africa-what-indias-public-sector-ai-experience-offers-rwanda-and-the-global-south
- Elets eHealth, 5 July 2023. https://ehealth.eletsonline.com/2023/07/transforming-healthcare-delivery-with-robotics-and-automation/
- X, 5 June 2026, 8 June 2026, 10 June 2026, 12 June 2026, 15 June 2026, 24 June 2026, 29 June 2026, 9 October 2026. https://x.com/nakuljain175
- LinkedIn, 12 May 2026, on checking whether a tool is used the way we think it is.
