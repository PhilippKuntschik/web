---
layout: post
title: "OpenClaw - From Workflow Agent to Personal Assistant"
description: "A live demo of OpenClaw as a personal AI assistant - what becomes possible, why it is dangerous today, and what organizations should do about it."
categories: ki openclaw demo
permalink: openclaw-demo
page_id: openclaw-demo
lang: en
faq:
  - q: "What sets a personal AI assistant apart from a workflow agent?"
    a: >
      Workflow agents automate processes across the organization. Personal assistants
      stay with a single person, supporting their work and tasks. They learn at
      runtime, adapt, and extend their own toolbox.
  - q: "Why are personal AI agents dangerous?"
    a: >
      The agent runs with the local user's permissions and can extend its toolbox
      on its own initiative. An outsider can potentially steer it via prompt injection.
      Such agents often install without administrator rights, for instance via npm —
      bypassing IT entirely.
  - q: "What can organizations do to protect themselves?"
    a: >
      Technically through concepts like zero trust, privileged access management,
      and MFA. Organizationally through awareness, training, and governance.
      Banning the technology is not realistic — containing the potential for harm is.
---

OpenClaw marks a shift in how we work with AI: alongside the familiar workflow agents, a new kind of personal assistant arrives.
Workflow agents automate processes across the organization.
Personal assistants stay with a single person, supporting their work and their tasks.

The presentation introduces this paradigm: What is it? What does it make possible? Why is it still so dangerous today? And what can companies do to protect themselves?

{% include presentation.html path="/p/decks/2026-openclaw-demo/index.html" title="OpenClaw - From Workflow Agent to Personal Assistant" pdf="/assets/2026-05-26-openclaw-demo/2026-05-26-kuntschik-openclaw-persoenlicher-assistent.pdf" %}

*The deck and PDF are in German. Would an English version be useful to you? [Just ask](contact).*

## The Agent in Action

A live demo walks through two everyday problems to show how OpenClaw interacts with its environment.
We point it at the API of a SaaS time-tracking tool and watch the agent learn, at runtime, how to drive a display it has never seen before.

What makes the agent dangerous is that it runs with the local user's permissions and can extend its own toolbox on its own initiative.
At best this happens at the user's request, but under the right circumstances an outsider can steer it too - prompt injection is the keyword here.
An agent like this potentially installs without administrator rights, for instance via npm - bypassing IT, and possibly without the user even noticing.

## What Organizations Should Do at a Minimum

Banning the technology is not realistic.
Companies have to engage with the real question: how to contain or at least slow down the potential for harm.
Technically through concepts like zero trust, privileged access management, and MFA.
Organizationally through awareness, training, and governance.

{% include cta.html
  title="Want to get a handle on personal AI agents?"
  text="We develop a risk assessment and actionable recommendations that fit your organization's situation."
  action="[Let's talk](contact)"
%}
