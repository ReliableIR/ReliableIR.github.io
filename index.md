---
css: ["/css/figures.css"]
meta-title: "ReliableIR @ SIGIR 2027: Workshop on Reliable Information Retrieval in the Age of AI Agents"
---

{% include fig_budget.html %}

{% include status_banner.html %}

## Overview

Search is changing. A classic retrieval system returns a ranked list of documents. A retrieval agent writes its own queries, searches several sources, reads what it finds, and writes an answer. Being able to do all this does not make the agent reliable. It may stop searching too early, miss evidence that contradicts what it found, or give an answer its sources do not support.

More searching usually helps, but each extra search costs time and money. The figure above shows the problem. With 20 searches, the agent finds two sources that disagree and reports the conflict. With 3 searches, it finds only one of them and answers with full confidence. A benchmark that tests the agent at only one budget will not see this difference.

ReliableIR studies how retrieval cost, evidence quality, and answer reliability relate to each other. Cost can mean retrieval calls, tokens, latency, or money. We bring together researchers and practitioners from information retrieval, NLP, machine learning, and AI safety around five questions:

1. How does the reliability of a retrieval agent change with the budget it has?
2. How should agents handle incomplete, contradictory, or adversarial evidence, and when should they decline to answer?
3. How can evaluation separate retrieval errors from errors in choosing evidence and generating the answer?
4. How should agents divide effort between searching and reasoning, and when should they stop searching?
5. Which test collections, metrics, and human or automated judging methods can measure these behaviors consistently?

The workshop is about agents that retrieve information, not about agent capabilities in general.

## Program

The half-day program has two invited talks (one academic, one industry), four contributed talks, a poster session, a panel, and an open research discussion. After the workshop, we will write a report for *SIGIR Forum* that summarizes the discussions, the open research questions, and our recommendations for future evaluation. See the [schedule]({{ site.baseurl }}/schedule) for details.

## How ReliableIR Differs

AgentSearch (SIGIR 2026) is about finding and ranking AI agents; ReliableIR is about agents that do retrieval. ReNeuIR covers the efficiency of neural retrieval, and Gen-IR and LLM4Eval cover generative retrieval and LLM-based evaluation more broadly. Our focus is narrower: evaluating retrieval agents at different budgets, especially when the evidence is incomplete or conflicting.

## Speakers & Panelists
<div class="profile-section">
{% include profile_grid.html people=site.data.speakers %}
</div>

{% if site.edition.open_speaker_slots > 0 %}Further panelists will be announced.{% endif %}

## Organizers

<!-- prettier-ignore -->
<div class="profile-section">
{% include profile_grid.html people=site.data.organizers %}
</div>

{% if site.edition.open_organizer_slots > 0 %}Further organizers will be announced.{% endif %}

## News

{% for n in site.data.news %}
* {{ n.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}{% if n.link %} [{{ n.link_text }}]({{ site.baseurl }}/{{ n.link }}){% endif %}
{% endfor %}

## Important Dates

{% include key_dates.md %}

See the [call for papers]({{ site.baseurl }}/cfp) for full submission details.

ReliableIR is {% if site.edition.status == "proposal" %}proposed as {% endif %}an in-person, {{ site.edition.format }} workshop at [{{ site.edition.conference }}]({{ site.edition.conference_url }}), {{ site.edition.location }}.

{% if site.data.past_editions.size > 0 %}
## Past Editions

{% for p in site.data.past_editions %}
- [{{ p.name }}]({{ p.url }}){% endfor %}
{% endif %}

{% include contact.md %}
