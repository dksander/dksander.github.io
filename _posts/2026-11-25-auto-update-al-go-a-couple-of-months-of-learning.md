---
layout: post
title: "Auto-update AL-Go – a couple of months of learning"
description: "What a couple of months of automatically updating AL-Go across 110 repositories taught us about dead repos, archived customers and repository guidelines."
date: 2026-11-25 08:00:00 +0100
categories: bc al devops
---

I've now had automatic updating of AL-Go running for a good while, and it has taught me a few things. A couple of them have surprised me along the way.

## When is a repository actually "dead"?

We are 8 developers with around 110 repositories. When I started, my idea was that repositories without any activity in the last 12 months could be considered "dead repos", and therefore didn't need to be part of the automatic AL-Go update.

But when I went through the list, I was surprised by how many repositories actually fell into that category. 😯

And even more important: that was definitely not the same as dead customers.

Several of our customers simply haven't needed any new development in the past year, but we still service them – whether it's consulting, licenses or existing solutions.

So my original assumption that 12 months of activity would be a good way to identify active repositories had to be reconsidered. My temporary conclusion is to raise the limit to 24 months and see how well that matches reality.

And then you might think: **Why have a limit at all?** 🤔

Simple. It costs resources to keep AL-Go up to date across the entire organization.

It's not just the machine time spent running workflows. When you start updating older repositories, other things tend to pop up: older versions of 3rd party extensions, old Business Central versions and other dependencies that also need attention.

So I don't want to blindly run automatic updates on everything.

## What about customers who are no longer customers?

Of course there are also repositories from customers who are no longer with us, but where the codebase still exists.

I've actively been through our GitHub organization and archived the repositories we no longer service, and I don't include those repos.

That's why it came as an even bigger surprise how many "dead" repositories were still left afterwards. 🩻

## Repositories that don't follow our guidelines

Another side effect I hadn't quite expected was discovering how many of our repositories didn't follow our current guidelines. 😱

Among other things, some repositories couldn't run a proper CI/CD flow, or they were missing branch policies, pull request checks or the structure we normally expect today.

Some repositories are simply so old that they were created before we had the guidelines and processes we work by today.

In other places, the need for things like a proper CI/CD flow has just never really been there.

But it actually turned out to be a positive side effect.

Automatic AL-Go updates became a way to find some of the loose ends that are otherwise easily overlooked.

Plus, it gives me an updated list of repos to fix, and going forward it will give me a list of places to have a friendly conversation 😉 about why the guidelines aren't being followed.

## The biggest lesson so far

And that may also be one of the most important lessons so far:

Automatic updating of AL-Go isn't only about keeping AL-Go up to date.

It also works as a kind of continuous health check of our repositories, and it makes it very clear where our current standards and reality don't quite match.
