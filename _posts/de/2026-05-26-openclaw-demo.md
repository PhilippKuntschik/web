---
layout: post
title: "OpenClaw - Vom Workflow Agent zum Persönlichen Assistenten"
description: "OpenClaw zeigt, wie persönliche KI-Assistenten arbeiten, warum sie gefährlich sind und was Organisationen zum Schutz tun können."
categories: ki openclaw demo
permalink: openclaw-demo
page_id: openclaw-demo
lang: de
faq:
  - q: "Was unterscheidet einen persönlichen KI-Assistenten von einem Workflow-Agenten?"
    a: >
      Workflow-Agenten automatisieren Prozesse quer durch die Organisation.
      Persönliche Assistenten begleiten einen einzelnen Menschen bei seiner Arbeit
      und seinen Aufgaben. Sie lernen zur Laufzeit, passen sich an und erweitern
      ihren eigenen Werkzeugkasten.
  - q: "Warum sind persönliche KI-Agenten gefährlich?"
    a: >
      Der Agent arbeitet mit den Berechtigungen des lokalen Benutzers und kann
      seinen Werkzeugkasten autonom erweitern. Unter Umständen kann ein
      Aussenstehender ihn über Prompt-Injection beeinflussen. Installieren lässt
      sich so ein Agent meist ohne Administrationsrechte, etwa über npm — an der
      IT vorbei.
  - q: "Was können Unternehmen tun, um sich zu schützen?"
    a: >
      Technisch durch Konzepte wie Zero Trust, Privileged Access Management und
      MFA. Organisatorisch durch Aufklärung, Training und Governance. Ein Verbot
      ist nicht realistisch — die Eindämmung des Schadenpotenzials hingegen schon.
---

Mit OpenClaw entsteht eine neue Perspektive im Umgang mit KI: neben den bekannten Workflow-Agenten treten persönliche Assistenten auf den Plan.
Workflow-Agenten automatisieren Prozesse quer durch die Organisation.
Persönliche Assistenten begleiten einen einzelnen Menschen bei seiner Arbeit und seinen Aufgaben.

Die Präsentation gibt einen Einblick in dieses neue Paradigma: Was ist es? Was wird dadurch möglich? Warum ist es heute noch so gefährlich? Was können Unternehmen tun, um sich zu schützen?

{% include presentation.html path="/p/decks/2026-openclaw-demo/index.html" title="OpenClaw - Vom Workflow Agenten zum Persönlichen Assistenten" pdf="/assets/2026-05-26-openclaw-demo/2026-05-26-kuntschik-openclaw-persoenlicher-assistent.pdf" %}

## Der Agent in Aktion

Bei einer Live-Demo zeigen wir mit zwei Alltagsproblemen, wie OpenClaw mit seiner Umgebung interagiert.
Wir steuern die API einer SaaS-Lösung für Zeiterfassung an und schauen dem Agenten dabei zu, wie er zur Laufzeit lernt, ein ihm unbekanntes Display anzusteuern.

Gefährlich ist der Agent deshalb, weil er mit den Berechtigungen des lokalen Benutzers arbeitet und in der Lage ist, autonom seinen eigenen Werkzeugkasten zu erweitern.
Dies geschieht im besten Fall auf Geheiss des Benutzers, kann unter Umständen aber auch durch einen Aussenstehenden beeinflusst werden (Stichwort Prompt-Injection).
Installieren lässt sich so ein Agent meist ohne Administrationsrechte, etwa über npm - an der IT vorbei und gegebenenfalls auch ohne Kenntnis des Nutzers selbst.

## Was Organisationen mindestens tun sollten

Die Nutzung zu verbieten, ist nicht realistisch.
Unternehmen müssen sich also damit beschäftigen, wie sie das Schadenpotenzial wirkungsvoll eindämmen oder verlangsamen.
Technisch durch Konzepte wie Zero Trust, Privileged Access Management und MFA.
Organisatorisch durch Aufklärung, Training und Governance.

{% include cta.html
  title="Wollen Sie den Umgang mit KI-Agenten in Ihrer Organisation klären?"
  text="Wir erarbeiten eine Einschätzung der Risiken und Handlungsempfehlungen, die zu Ihrer Situation passen."
  action="[Lassen Sie uns darüber sprechen](contact)"
%}
