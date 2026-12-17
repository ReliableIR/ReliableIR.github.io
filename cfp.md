---
---

# Call for Papers

Retrieval agents write their own queries, search several sources, and decide when they have enough evidence to answer. Each extra search costs time and money, and stopping too early can make the answer wrong. ReliableIR invites work on **how reliable retrieval agents are under real limits on cost, and how to measure it**.

{% include status_banner.html %}

## Topics

We welcome submissions on topics including, but not limited to:

- Agentic search, multi-step retrieval, and retrieval-augmented generation (RAG)
- Retrieval and inference budgets, adaptive computation, and stopping policies
- Evidence selection, verification, source attribution, and conflicting evidence
- Uncertainty estimation, calibration, and selective answering
- Robustness to misleading evidence, corpus poisoning, and prompt injection
- Test collections, evaluation metrics, and human or LLM-based judging

We especially welcome studies that evaluate the same system under different resource limits.

## Important Dates

{% include key_dates.md %}

## Tracks

- **Research papers** (4–8 pages): original research, methods, benchmarks, or empirical studies.
- **Short and position papers** (2–4 pages): early results, negative results, open research problems, or extended abstracts of published work.

## Submission Requirements

Papers should use the [ACM two-column conference format](https://www.acm.org/publications/proceedings-template) with this document class:

```latex
\documentclass[sigconf,anonymous,review]{acmart}
```

Page limits exclude references. Reviewing is **double-blind** for all reviewed tracks, so every paper, including extended abstracts of published work, must be anonymized. Each paper receives at least two reviews.

The workshop is **non-archival**, so that authors may later publish extended versions at archival venues. Preprints on arXiv and other non-archival venues are welcome. Papers under review at other venues may be submitted concurrently, subject to ACM SIGIR policies.

Accepted papers are presented as a 10-minute talk or a poster, based on the reviews and the available time. We expect four talks and 8 to 11 posters. Both research and short papers can be chosen for either format. With the authors' permission, accepted papers and slides will be posted on the [Papers]({{ site.baseurl }}/papers) page after author notification.

At least one author of each accepted paper must register for the workshop. Presentations are in person by default. Authors who cannot travel because of visa or funding constraints may have their poster or talk presented by a co-author or an organizer.

Submission site: {% if site.edition.submission_url != "" %}**[{{ site.edition.submission_url }}]({{ site.edition.submission_url }})**{% else %}**to be announced**{% endif %}.

## Program Committee

Reviewing is handled by a [program committee]({{ site.baseurl }}/organizers#program-committee) from academia and industry. Papers are judged on technical soundness, relevance, and contribution.

We follow ACM and SIGIR policies on authorship, conflicts of interest, and AI use. Organizers and reviewers declare their conflicts and take no part in reviewing or deciding on those papers. A paper by an organizer is handled by an organizer without a conflict and by independent reviewers. If no organizer is free of conflict, we will appoint an external chair.

## Attending

Attendance is open to all registered workshop participants, subject to room size. You do not need to submit a paper to attend. We especially welcome PhD students and early-career researchers.

{% include contact.md %}
