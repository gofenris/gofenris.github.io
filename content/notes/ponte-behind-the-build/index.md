---
date: 2026-12-22
title: "Behind the Build: A Conversation About Project Ponte"
summary: >
  A conversation with Dave Gutelius, technical lead on Project Ponte, about what
  we built for Ponte and what we learned along the way. We discuss how we 
  centered the human experts, the key decisions we made, and why the tool
  advises but never makes edits. 
author: fenris
draft: false
---


One of the privileges of working at Fenris is the people I get to work with and the conversations we have along the way. 

[Dave Gutelius](https://www.linkedin.com/in/gutelius/) is a longtime collaborator and someone I’ve had the pleasure of working with on a number of projects over the years. Most recently, Dave served as the technical lead on [Project Ponte](https://www.project-ponte.org/), an AI-assisted tool that helps country teams strengthen their applications for climate finance. 

I wrote recently about [the collaboration behind Ponte and the milestone of demonstrating it at COP31](https://gofenris.com/notes/project-ponte-cop31/). I wanted to go behind the scenes a little.

So I caught up with Dave last Friday afternoon to talk about what we built, the decisions we made, and what we each took away from the experience. 

*A conversation between Aman Ahuja and Dave Gutelius, December 18, 2026. Edited, condensed, and reordered for clarity.*

### Did we actually prove anything?

**Aman:** Dave, I’m pretty excited about Ponte.

**Dave:** Me too.

**Aman:** This was my first time working in climate finance. I learned a ton. And we went through quite a journey in a very short amount of time. 

In a sense, what we built was just a prototype. Do you think we were able to prove something really important? Or does it feel more like a demo for funders that doesn’t necessarily prove something we didn’t know already going in? You know what I mean?

**Dave:** I think it does prove a couple of different things. First, it gave us a way to unpack the problem space from the perspective of the country teams, especially in Least Developed Countries and Small Island Developing States, and the pain they face in this process. 

There’s friction for everybody, but especially for teams who are already resource-constrained, who aren’t necessarily operating in English on a daily basis and are making decisions according to a multilateral funder’s criteria. They may have to wait a long time for review and feedback, and it can take many iterations of the application. Using the prototype to drive that conversation was super helpful, even if it had wound up being completely throwaway. Which it isn’t.

**Aman Ahuja:** Yeah.

**Dave:**: Then my big question was, what’s technically possible here and still valuable to those folks?

I think different people on the team had different preferred approaches to the technical or product solutions side of this, which is great. What we did really rapidly was set up a few different experiments with models, with more deterministic approaches, with simple classifiers, just trying to figure out, could we do something... 

That’s where the rapid prototyping process was super helpful, because we didn’t marry ourselves to any one approach at the outset.

That was an important part of this: taking a very evaluations-driven, careful approach to how you technically validate potential product pathways pretty rapidly, without necessarily investing a bunch in engineering. And being open to steering: when you hit a wall or an unexpected result that you know is going to add risk to some part of the project, taking another pathway. 

**Aman:** The cost of that pivot is so much smaller now. 

**Dave:** That’s one of the great things about developing today. You can move really rapidly when you have to. You can take a different path based on evidence.

## Is technology really the problem here?

**Aman:** When anyone wants to build a tool to help with complex systems and processes like this, I’m always asking, "Is technology really the solution here?" 

Ponte won’t fix this complex funding system. But if we can make it easier to navigate, this is one of those rare cases where you can say, "Hey, this might cut months off an application process."

**Dave:** And save money. I was surprised by how much of the work of driving an application can fall to consultants. And those consultants cost money, right? If we can take some of that money and redirect it towards countries and finance projects, that’s pretty high impact.

Those insights, I think, helped us prioritize what was the appropriate use of technology or design direction for the pipeline. It’s not fixing the entire thing. But there are really interesting pieces of the pipeline where technology, especially in that kind of augmentative role, can really help on the country side of the equation here. 

**Aman:** Right. Now, those consultants have experience in navigating this in ways that aren’t documented in the funder guidelines. That balance is always on my mind. Do we risk getting rid of something important when we reduce the need for these experienced people? Hopefully those roles evolve.

**Dave:** Yeah, and I think that’s the answer. Take the work of going through a country’s climate documents. Today that’s a very manual process, repeated over hundreds of cases. We could automate pulling out a set of hypotheses about what that country’s doing on climate mitigation and adaptation. But we confirmed quantitatively pretty quickly that we needed a step in the middle, where the expert input is critical. 

### What goes into a Ponte review?

**Aman:** Okay, let’s paint a picture for our readers. What is Ponte actually doing? 

**Dave:** There are three main inputs. What the expert has vetted from the country documents. A rubric we developed from the GCF guidelines. And the country team’s draft of the first section of the concept note, which we’ve been calling CN1.

*A little context: Before submitting a full funding proposal to the GCF, applicants prepare a concept note. The Ponte prototype focuses on one particularly important section of that document: the Climate Change Context (CN1). This is where applicants establish much of the climate rationale for their project: What climate hazard are they addressing? How does climate change contribute to that risk? Who or what is exposed, and how vulnerable are they? How does the proposed intervention align with national priorities? Answering these questions convincingly requires bringing together evidence from a range of sources.*

{{< figure src="ponte_concept_flow_diagram_01.webp" alt="Flow diagram of Ponte’s pipeline: expert-curated country context and a rubric distilled from funder guidelines combine with the applicant’s draft to form the three inputs to Ponte’s AI-assisted review." caption="How Ponte works. Two distinct expert workflows produce the country context and the structured review criteria. Together with the applicant’s draft, these form the three inputs to Ponte’s AI-assisted review. The applicant decides what to change." >}}

**Aman:** Tell me about the country cards real quickly.

**Dave:** We’re focused on two kinds of country documents right now: National Adaptation Plans (NAPs) and Nationally Determined Contributions (NDCs). We’re extracting just the bits we need for this one section, given what the GCF cares about.

The expert gets dozens, sometimes hundreds, of claims to accept, reject, or edit. It’s that vetted set of claims we use in the evaluation the country team sees.

### How did we get from "YOLO mode" to a rubric?

**Aman:** So we’re not using raw documents to get the climate context for each country. We’re using the country cards, and there’s a lot of human and expert review that goes into those cards. Similarly, on the funder-criteria side, we have this “schema” instead of directly uploading all of the funder’s docs. 

How did we go from “Hey, let’s just throw all of these documents into the system, YOLO style, and see how well it handles it” to “Oh, we need this schema, and it has to be really carefully reviewed”?

**Dave:** We actually started with Noah Abbott working on the user interface. We had this idea that there were discrete criteria the GCF was looking for in these concept notes that we could hang an interface off of.

I think one of the first things Noah did was just throw all the documents at Claude and see what it would do. He used the biggest model he could… and to an expert, that first draft was still plainly wrong.

That’s how we backed into needing this rubric. It made it easier for people to see what judgments the model was making and make corrections. Boiling down the GCF’s expectations from all those different official documents took a lot of human review. We had outside reviewers look at the rubric, too.

**Aman:** So the guidelines are still there for the model to use. The rubric just provides an index and maybe some context to help navigate them?

**Dave:** Yeah, but the rubric governs the judgment the model is making. When a request comes through, the model never gets the full documents. They’re there for reference.

If somebody wants to trace a piece of advice back to "Where in the guidelines does it say this?" they can do that. We took the same approach with the country cards. You can refer back to specific places without having to throw whole PDFs back and forth.

**Aman:** That idea of having experts review and edit the context that’s used by the AI, as a separate workflow in a product, I can see applying that to so many things. 

**Dave:** I’ve been thinking about a blog post just on this design pattern. Models are smart enough to do a pretty good job out of the box these days, but you never want to take control away from people. You certainly don’t want to take visibility away.

You get so much more out of the model when you can get the right judgment out of that human at the right place in the process.

### Why isn’t Ponte a chatbot?

**Aman:** I remember a very early sketch I made on my iPad with a red light / green light for each criterion. We’ve come a long way since then. Noah and Ant Johnson did a lot of work there. What does it look like now?

**Dave:** We always wanted a split-screen approach. You see the draft on one side and detailed advice on the other. Depending on which criterion you’re looking at, you’ll see different things highlighted to change or improve. Or it’s green and you don’t need to make any changes.

If we notice something in the country documents that’s missing from the draft and could be useful, we surface that, too. But we’re not writing anything for anybody. We made that decision basically the first day.

{{< figure src="ponte_screenshot_02.webp" alt="Screenshot of Ponte showing a highlighted passage in the applicant’s draft alongside the corresponding feedback and source reference." caption="Ponte’s review interface. A passage highlighted in the applicant’s draft on the right, with the corresponding feedback and source reference on the left." >}}

**Aman:** We’ve used that parallel screen approach several times on projects with the World Resources Institute (WRI). Personally, I find it a lot more powerful than the other way around. On Claude.ai, for example, you have a chat window and you can pull up the artifact on the right. You still have a shared surface to work on with the agent, but it always feels secondary to the chat.

This is a flip of that. It seems like a minor thing, but in practice it completely changes how you interact with the product.

**Dave:** Yeah, and it puts human thinking ahead of everything else, right? In a chat window you’re often being asked to outsource your thinking and decision-making to the model. There may be cases where that makes sense. For the problems we’re trying to solve, this other approach has been so much more valuable.

### What did we choose not to build?

**Aman:** From the Fenris perspective, given the time and budget we had, what were the toughest trade-offs?

**Dave:** Policing scope. Being pretty militant about not moving beyond that first section [of the concept note]. 

**Aman:** Just CN1.

**Dave:** Yeah. And honestly, I would have loved to be doing many more evaluations than we wound up doing. 

**Aman:** Evaluations meaning feedback from teams, or technical LLM evaluations?

**Dave:** Both. But we had more control over the system evaluations. We could say, "Hey, this is a pretty constrained prototype. This is the minimum viable evaluation for this thing right now."

**Aman:** For a while there, I thought we’d have the AI working on inputs we provided as a proof of concept. But we ended up with an early usable product, an EUP, with a user interface. That’s much more than the minimum we needed to have something in front of funders.

And we built a bunch of back-end systems to make it all work that aren’t even visible to a potential project funder.

**Dave:** Yeah, and they’re not even visible to much of the Ponte team! 

### What was the most fun part of the project for you?

**Dave:** I always like getting as close as possible to the users of the system.

**Aman:** Amen.

**Dave:** And sort of drawing off their energy. Getting to talk with users, with some of the folks at the GCF, seeing and feeling their excitement. They gave us all sorts of new ideas about directions we could take this. That’s always fun.

On the technical side, it’s this lesson I keep learning or relearning about having people in the loop. And having the data actually support it. Trying the different approaches, including "Hey, throw everything at the model, you only live once," and seeing, yeah, no, there’s a completely different way to think about solving these problems.

**Aman:** You and I have done a lot of projects together and separately. One thing that was new to me was getting to work with experts who were so different from the people we usually work with. I found that really interesting.

**Dave:** Yeah. Largely because of where WRI operates in the world, we suddenly had access to people we might never have had as an independent group.

**Aman:** I really enjoyed working with you on this.

**Dave:** Yeah, likewise.

### What happens after this successful prototype?

**Aman:** Before I get to my closing question, is there anything I forgot to ask you?

**Dave:** We’ve got a useful prototype. We’ve proven a bunch of things to ourselves and to stakeholders. And in true global development fashion, we’re now sort of in wait mode. How do we keep the momentum going?

**Aman:** As you know, this is one of those things I have my fists in the air about at all times.

The work of building the first few versions with a chunk of money that comes all at once, with a deadline -- that’s the easiest part. It’s so hard in this space to find the scaffolding to keep projects growing and alive and impactful, whether that’s funding or governance or ownership. One of my first questions on a project is always: Is this going to sustain itself?

I’m optimistic about Ponte, though.

### One last question. Where are you getting your ideas these days?

**Aman:** I was joking when I said, "What are three books you’d recommend to our listeners?" But are there projects or teams or readings you’d recommend to people interested in climate finance?

**Dave:** Not really. It was literally sitting with Anyse Pereira, our GCF expert, and then having deeper conversations with the GCF folks and the NDC Partnership. They all sit in different places. And then just trying to triangulate between them: Okay, here’s how this larger system is actually put together.

**Aman:** Yeah, you’re not alone. That’s how it works -- it’s not something that’s well documented. 

What about on the technical side, or from the product-building perspective? What’s shaping your ideas these days? 

**Dave:** I’m honestly developing that as I go. Some of it is looking at how [folks like] Jesse Vincent put together something like [Superpowers](https://github.com/obra/superpowers). He puts a process into code that helps people using coding agents stay aligned and test their work along the way, without taking over the process.

These are deeply experienced engineers and product builders who are themselves experimenting like crazy and putting what they learn into new techniques and approaches. That’s the model I’m trying to follow in my own small way. So I pay attention to the folks I respect and what they’re writing, in code especially.

**Aman:** How do you track them? RSS feed? Are you watching for them on Twitter or something?

**Dave:** No, I don’t pay any attention to Twitter. I’m basically absent from social media now. I look at their repos. Honestly, a lot of us are in WhatsApp groups or Signal groups or whatever. The signal-to-noise ratio in those is so much higher than on social media. I look for these private communities where we can be more open. 

**Aman:** That was really great. Thanks a lot, Dave! 

#### **AI use disclosure**
*For context on this disclosure, see [Aman's post on
disclosures.](https://amanahuja.me/posts/disclosure_of_ai_use/)*

> AI tools were used to process and clean the interview transcript, generate subtitles for the sections, and suggest omissions to make the post more concise. Each suggestion or edit was individually reviewed. The authors reviewed and edited the final version the old-fashioned way. 
