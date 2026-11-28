---
layout: page
title: New members
lead: Congratulations on joining Pi Alpha Alpha. Here is what happens between your acceptance and commencement.
description: What new Pi Alpha Alpha members at Cal State Fullerton need to know about fees, the induction banquet, cords, pins and certificates.
---

## 1. Pay your membership fee

The {{ site.fee }} one-time fee covers lifetime membership, including national dues, chapter dues, honor cords and a membership pin. Payment instructions are in your welcome email.

## 2. Come to the induction banquet

{% assign cycle = site.data.cycle %}{% if cycle.banquet.date and cycle.banquet.date != "" %}The {{ cycle.term | split: " " | last }} banquet is on **{{ cycle.banquet.date | date: "%A, %B %-d, %Y" }}**{% if cycle.banquet.time != "" %}, {{ cycle.banquet.time }}{% endif %}{% if cycle.banquet.place != "" %}, at {{ cycle.banquet.place }}{% endif %}. {{ cycle.banquet.note }}{% else %}The chapter holds its induction banquet at the end of each spring semester. The date and place will be posted here and on the [home page](/#upcoming).{% endif %}

New members are recognized at the banquet and receive their honor cords and membership pin there.

## 3. Can't make the banquet?

- **Cords and pin:** the faculty advisor will email you instructions for picking them up afterward.
- **Certificate:** we mail it to the address on your application, so let the advisor know if your address changes.

## 4. Wear your cords at commencement

Your honor cords mark your membership at graduation. Members can also purchase medallions and other items that signify their society affiliation.

## 5. Stay involved

- Add Pi Alpha Alpha to your résumé and LinkedIn profile.
- See what chapters across the country are doing on the [national chapter activities page](https://pialphaalpha.org/chapter-activities/).
- Questions? Email [{{ site.advisor.email }}](mailto:{{ site.advisor.email }}).
