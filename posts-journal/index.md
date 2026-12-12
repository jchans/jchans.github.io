---
title: 雜記
date: 2025-11-20
show: false
---

想法雜記， 2026-12-12 之後再繼續每天寫看看

{% for journal in collections.journal reversed %}

{% if journal.data.show != false %}

---

## {{ journal.data.title }}

{{ journal.data.preview }}

.... [(繼續閱讀)]({{ journal.url }})

{% endif %}

{% endfor %}
