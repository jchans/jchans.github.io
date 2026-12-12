---
title: 雜記
date: 2025-11-20
show: false
---

26-1212 繼續每天寫

{% assign journals = collections.journal | reverse %}
{% assign count = 0 %}
{% for journal in journals %}
{% if journal.data.show != false and count < 5 %}
{% assign count = count | plus: 1 %}

---

## {{ journal.data.title }}

{{ journal.data.preview }}

.... [(繼續閱讀)]({{ journal.url }})

{% endif %}

{% endfor %}

---

## [全部文章清單](index-all)
