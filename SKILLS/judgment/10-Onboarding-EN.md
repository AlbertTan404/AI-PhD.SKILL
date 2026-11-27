# AI-PhD.SKILL: Onboarding

[← Index](../../README.md) · [中文原文](10-Onboarding.md) · English

I am in the fifth year of my AI PhD, and I have just started my fifth internship.

From multimodal computing at MSRA, to the large-model plus team at Xiaomi, to infrastructure at Xiaohongshu, then two months trying quantitative research (QR) at JoinQuant, and now Meituan's LongCat team.

Today I want to share some experience with onboarding: how to get familiar with a new team, find your place, and start making progress on concrete work. Internships are short. A few fewer days stuck at the beginning mean a little more time to get things done later.

I think four things matter most:

Reporting relationships and the team

How to use AI, and the available quotas

Access to compute and data, and the available quotas

The team's goals and your own.

Documentation runs through all of this. Throughout the process, use AI, read the docs, and use AI to read the docs.

0. First, know who you report to

When you join a new company, the first thing to establish is who you report to, who you will work with, and who you are accountable to.

This may sound a little calculating, but it matters. Know your mentor or direct manager (+1), and the leader one level above (+2). Understand what they are working on and what you will be doing with whom, so you can head in the right direction. This usually does not take long, but it is worth doing at the start.

In particular, know who provides day-to-day guidance, who sets task priorities, who evaluates your work, and who to ask about specific technical problems. Sometimes these roles belong to one person; sometimes they do not. Your mentor may be helping with experiments, another colleague may be waiting for your interface, and the team leader may want to know when the project will reach a conclusion. You need to understand what each person is waiting for.

Start by checking with your mentor: what regular meetings should you attend, where should you share progress, and whom should you contact when blocked? Then gradually get to know the relevant teammates and what each person owns. At least the next time you get stuck, you will know whom to ask, instead of posting “Does anyone know how to use this?” in a group chat and waiting for the right person to happen along.

1. Next, figure out how to use AI within the team

For me, a high priority is enabling AI to read the documentation.

Newcomers often lack context. You have never heard of the platforms, do not recognize the project abbreviations, and know little about past approaches. You open one document and find links to ten more. Human attention is limited. Reading everything page by page can leave you half a day in without knowing which documents matter to your task. Having AI search and organize the material first, then returning to the source with specific questions, can be much more efficient.

I would start by searching for documentation MCP integrations or skills, to see whether there is an existing way to connect the docs to company-approved local or internal AI tools. The documentation platform's built-in AI may also work. Then look into coding agents and model access, and find out which tools can access code, documentation, and the experiment environment.

Ask about quotas too: which models are available, how much usage you get, how it is measured, and whether you can request more and from whom. This directly affects your workflow. An agent that needs to run continuously has very different resource needs from an occasional question.

2. Get access and resources working, then actually run something

Next come the various access requests. These can proceed alongside reading the docs. Some require waiting for approval, so submitting them early can save you days later.

Broadly, you may encounter several kinds of platforms:

Compute platforms schedule computing resources

Orchestration platforms organize experiments and jobs

Data and storage platforms manage data

Code platforms host Git repositories.

Companies divide these responsibilities differently. Several functions may live on one platform, or a single experiment may need to pass through several systems.

Use the documentation and your first task to work out which platforms you will need, then see whether you can request access directly. If there is no self-service entry point, contact the owner or ask your mentor to help add you to the right access group. Explain the purpose of your request, such as which project you want to reproduce or which dataset you need. That makes it easier for others to determine the appropriate access.

One easy detail to miss: once you have access, you still need to confirm how many resources you can actually use. Being able to log in to the compute platform does not necessarily give you usable GPU quota. Seeing a data directory does not necessarily mean you can read the data your task needs. Find out early which resource group to use, which GPUs you can request, the concurrency and storage limits, and where the data lives. I think the most direct check is to take a small existing team task and run it from start to finish. Pull the code, prepare the environment, read a small amount of data, submit a job, inspect the logs, get a result, and know where the outputs are saved. If you will be training models, you can start with a few steps to exercise data loading, checkpointing, and evaluation.

This run will expose many hidden problems. Are the documented commands still valid? Can you pull the image, mount the data, and write the outputs? You find out by actually running it. When the research begins, you will at least be better able to distinguish a problem with the method from a problem with the environment.

3. Understand what the team needs, and what you are here to do

This expands on step 0. Once you know the reporting chain and your teammates, you also need to understand what the team is currently working on, what has high priority, what has already been tried, and why some directions were put on hold.

Weekly, monthly, quarterly, and half-yearly reports can all help. Start with recent progress and current projects, then trace the history when you encounter a decision you do not understand. AI can also help piece together a project's story: what it originally aimed to solve, what results already exist, where it is stuck, and what the next steps are.

Then establish whether you are mainly here to fill a gap or to explore.

The former may require you to join an ongoing project quickly and take responsibility for a specific component. Ask about dependencies, deliverables, who will use the output, and what counts as done. For example, does “hook up the evaluation” mean getting a script to run, or also aligning dataset versions, metric definitions, and existing results? The amount of work hidden in one sentence can vary enormously.

The latter requires you to actively explore worthwhile research questions. But “take some time to explore freely” is worth following up on: why is the team interested in this direction, what has already been tried, what resources can it support, and roughly when should you produce what evidence to help decide whether to keep investing? Exploration is uncertain. Agreeing early on how to assess progress makes later discussions easier.

In practice, these two kinds of work often overlap. You may maintain an existing pipeline while pursuing your own research. It helps to understand roughly how to divide your time and whom to discuss priorities with when the two conflict.

As a PhD intern, you also need to put your own goals on the table. Do you want to publish a paper, learn a new field, or convert the internship into a full-time role? Can the team's expectations connect with those goals? If a paper matters to you, discuss early whether the project has room for research, whether its results can be published, and what both the team and your advisor expect. Discovering several months later, after producing results, that everyone expected something different is difficult for both sides.

Once the goals are reasonably clear, work with your mentor to choose a bounded task that the team actually needs and that can yield feedback fairly quickly. It might be reproducing a baseline, adding an evaluation, or investigating a specific problem. Establish in advance when to show the work, to whom, and how they will judge it. The first task lets you experience how the team works and helps others understand what you can take on.

When you cannot move forward, ask your mentor or teammates. Reading documentation and asking people can alternate. In particular, more searching may not resolve problems with access, resources, or direction. Raise those blockers early.

Include the necessary context when asking: what you are trying to do, which documentation you followed, what you have already tried, exactly where you are stuck, and what you need the other person to confirm. For example: “I am reproducing project A's baseline. I submitted the job following this document, but it fails with a permissions error when reading the data. I have already joined group B. What additional access do I need?” This makes it much easier for someone to help you take the next step.

Throughout the process, you can keep your own onboarding document. Record common entry points, how to request resources and access, the relevant owners, commands that worked, and goals confirmed with your mentor. Keep the source links too, so the next time you or an AI agent picks up the work, you do not have to reconstruct the context from chat history. Then perhaps you can pass that document on and make onboarding a little smoother for the next person.
