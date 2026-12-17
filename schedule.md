---
---

# Schedule

Below is a **tentative** schedule for the {{ site.edition.format }} workshop on {{ site.edition.date }}.

<table class="table schedule-table">
  <caption>All times are in {{ site.edition.timezone_label }}</caption>
  {% for s in site.data.schedule %}
  <tr><td class="schedule-time">{{ s.time }}</td><td>{{ s.item | markdownify | remove: '<p>' | remove: '</p>' }}</td></tr>
  {% endfor %}
</table>

The panel asks how retrieval agents should be evaluated under real limits on cost and computation, whether benchmarks should report results at several budgets, and how to tell when an agent has enough evidence or should decline to answer. At least half of the panel is reserved for audience questions.

In the open research discussion, an organizer leads a conversation on the questions raised during the day. Attendees can point out limits of current evaluation methods, suggest new test collections, and find collaborators. No preparation is needed.
