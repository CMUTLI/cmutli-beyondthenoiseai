---
layout: default
title: Call for Proposals
nav_order: 1
permalink: /call-for-proposals/
description: Proposals for Beyond the Noise, May 24-25, 2027 at Carnegie Mellon University, describe a change made in light of AI and the research that studies its impact.
---

# Share Your Research on AI and Learning

We welcome completed studies and works in progress. Each proposal should describe work that aims to both:
{: .text-intro}

1. Adjust some aspect of teaching or learning in light of AI (e.g., via an
   AI-enabled educational innovation or by directing students' use or nonuse
   of AI) **and**
2. Study impacts of the adjustments with rigorous study designs (e.g.,
   collecting direct measures of student performance and including a
   relevant comparison group, perhaps via an experimental or
   quasi-experimental design).

## Session Formats

| Format | Which Work to Bring |
| --- | --- |
| **Research Talk** | Present your instructional strategy, research methods and findings. This format is mostly for completed studies. |
| **Research Idea Exchange** | Give a short, informal presentation, mostly on a work in progress. Bring questions for feedback or ideas for collaboration. |
| **Poster** | Discuss a completed study or work in progress with attendees at your poster. |

## Essential Proposal Criteria

Describe both the instructional change and the study design.

1. **The proposal should describe some aspect of teaching or learning that
   has been, or is planned to be, changed in light of AI.** This could
   involve incorporating an AI-enabled educational innovation or creating a
   new assignment or assessment that leverages AI. It could just as well
   involve implementing a strategy or process that directs students'
   _limited_ use or _nonuse_ of AI. A wide variety of adjustments, at the
   course or academic program level, could meet this criterion. This
   criterion applies in the same way to completed studies and works in
   progress.
2. **The proposal should also describe a few key aspects of the research
   designed to investigate the impacts of the targeted adjustments.** This
   criterion applies somewhat differently for completed studies and works
   in progress.
   - **For completed studies,** the proposal should describe (a) what kinds
     of impact the study was seeking to investigate, (b) what data was
     collected to measure the impacts, (c) from whom the data was collected
     and (d) the results from this data collection, along with potential
     interpretations or explanations of them.
   - **For works in progress,** the proposal should describe (a) what kinds
     of impact the study is seeking to investigate, (b) what data might be
     or will be collected to measure the impacts and (c) from whom the data
     might be or will be collected.

Criterion 2a is the same for completed studies and works in progress.
Criteria 2b and 2c differ: a proposal for a completed study describes data
collection that already happened, and a proposal for a work in progress
describes preliminary ideas for it. Criterion 2d applies only to completed
studies.

<div class="cmu-Callout">
  <p class="cmu-label">Works in Progress</p>
  <p>You can propose a study before collecting data. Describe the outcome you want to investigate, the data you might collect and who would provide it.</p>
</div>

## Examples

- A proposal that implements an AI-related educational strategy but does
  _not_ have any intention or preliminary planning for collecting data on
  the impacts of that strategy would meet criterion 1 but **not** criterion
  2.
- A proposal that describes an AI-related educational strategy that has not
  yet been implemented, along with some preliminary ideas for collecting
  data on the impacts of that strategy, would meet criterion 1 **and**
  criterion 2.

## Dates

{% assign opens = site.data.dates.milestones | where: "name", "Proposal Submissions Open" | first -%}
{% assign opens = opens.date -%}
{% assign closes = site.data.dates.milestones | where: "name", "Proposal Submissions Close" | first -%}
{% assign closes = closes.date -%}
{% if opens and closes -%}
Proposal submissions open {{ opens }} and close {{ closes }}.
{%- elsif opens -%}
Proposal submissions open {{ opens }}. The closing date will be announced soon.
{%- else -%}
The dates for proposal submissions will be announced soon.
{%- endif %}
See [Important Dates](../#important-dates) for the rest.

[Submit a Proposal]({{ site.proposal_url }}){: .Button .external}
{: .Buttons .Buttons--alt}

[Subscribe for Event Updates]({{ site.subscribe_url }}){: .Button .external}
{: .Buttons}
