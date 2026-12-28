---
layout: post
title: "AI – a couple of months of intense use"
description: "A couple of months of jumping into AI with both feet: courses from Anthropic and Microsoft, spec-driven development, and why I still have a lot to learn."
date: 2026-12-28 08:00:00 +0100
categories: ai udvikling
---

Let me get one thing straight: AI is still moving at the same crazy speed 😉, and my need for it hasn't changed either. What has changed over the last few months is me: I decided to jump in with both feet.

I've been using AI for a long time, but I want to really understand it – and use it for a lot more than I used to.

## How did I learn more?

First and foremost, I've used AI far more for things other than development over the last few months – debloating my TV (who knew there was [a prompt for that](https://github.com/ansub/tv-detox){:target="_blank" rel="noopener"}?), prioritizing my calendar, assessing security risks and even creating funny images for the family group chat.

After several months of trial and error, with all the frustrations and late nights that come with it, I had learned a lot. (Yes, that's how I learned programming all those years ago, and apparently it still works for me: staring at the same problem until I go cross-eyed, with 37 tabs open that all describe it 😉) But it had also made me hungry for even more knowledge, so I decided to try some of the official routes.

I chose to go all in on Claude. Anthropic has a learning platform, [Claude Academy](https://academy.claude.com/){:target="_blank" rel="noopener"}, where you can work your way through a whole lot of courses. But you can only earn three badges a day, and that wasn't enough to satisfy my hunger, sooooo I needed to add something else to my study path.

That was, of course, Microsoft Learn. I started researching which certifications make sense with an agentic mindset, and landed on [AB-100: Agentic AI Business Solutions Architect](https://learn.microsoft.com/en-us/credentials/certifications/exams/ab-100/){:target="_blank" rel="noopener"}. I'm not planning to take the exam, but I've chosen to work my way through the material for it: [Architect AI solutions for business productivity](https://learn.microsoft.com/en-us/training/paths/architect-agentic-ai-business-solutions/){:target="_blank" rel="noopener"}.

Of course, you shouldn't compare the learning paths directly, as they have very different purposes. But you can't help noticing how different the material is, and how differently the two platforms approach teaching this. Anthropic is very "hands-on, try and learn", whereas Microsoft is very explanatory and puts a lot of emphasis on explaining how you should approach it.

Whether one is more right than the other isn't my call, but both have taught me something new and definitely given me a new perspective on approaches and solutions.

## What difference does it make to my day?

First of all, the whole journey has changed my mindset from *"I wonder if I can use AI to make this easier – I'll have to look into that at some point"* to *"I wonder if I can use AI to make this easier – let me look into it right away"*.

That has given me an incredible number of eureka moments 😅 In one case, I ended up developing a custom integration for a Power Automate solution, scoped at 30 hours, in just 3! My part was writing the AI spec, based on the extensive requirements spec that had already been made. That is fu.... amazing 🤯

## What works really well?

Well, coding, ofc 😉

But besides coding, I've worked a lot with spec-driven development. Writing specs with AI works. It's genius, and it teaches us to think things through, not just code.

One example: a customer wanted us to skip some of the verification in the North American localization of Business Central. Writing the spec showed how much development that would actually require – so before writing any code, we went back to the customer and talked about a completely different setup. Previously, we could have spent 50+ hours on development before having a long talk about what went wrong and how to move forward.

(Be aware that while I'm actually writing specs with an AI, I hate the AI model and keep asking myself why I'm putting myself through this.)

But then it dawns on me how many important decisions we've made together, and how many design choices were made correctly up front instead of just being patched in later. That makes my inner coding monkey so happy 🐒

## What took some work?

It's completely fair that a clean AI model doesn't know the way we work. But that meant part of using a coding agent was getting the very basics in place, and that took some time and energy: `CLAUDE.md`, `AGENTS.md`, coding guidelines, source code management guidelines and so on. (Hint: an upcoming blog post)

Luckily, we already had both a coding guideline and a Git guideline. The coding guideline describes how we structure and name things in AL – modular apps, folders, files, variables and object numbers – so we can easily understand each other's code. The Git guideline describes how we use feature branches, meaningful commit messages and pull requests with a mandatory build check, so what we have in test and production is always stable.

The work was turning them into something an AI agent could actually follow. I started by giving the AI model both documents, and got two raw skills out of it, which I have been fine-tuning over the last couple of months.

A small example is how we name our objects. Before the skill, a new codeunit was named like this:

```al
codeunit 50000 "Shipmondo Shipment Mgt."
{
}
```

With the skill in place, the same codeunit gets our prefix, so we can always tell our own objects from everyone else's:

```al
codeunit 50000 "NVI Shipmondo Shipment Mgt."
{
}
```

## The biggest lesson so far

My biggest lesson so far? I haven't learned nearly enough 😉

AI is good, and it's going to change the world – in both positive and negative ways. So we need to learn, to understand how and why.

Next up: how we turned our guidelines into skills, and a closer look at the cloud agent on GitHub.
