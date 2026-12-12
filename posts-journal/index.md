---
title: 雜記
date: 2025-11-20
show: false
---

想法雜記， 26-1212 繼續每天寫

{% for journal in collections.journal reversed %}

{% if journal.data.show != false %}

---

## {{ journal.data.title }}

{{ journal.data.preview }}

.... [(繼續閱讀)]({{ journal.url }})

{% endif %}

{% endfor %}
