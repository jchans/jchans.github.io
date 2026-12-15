---
title: 每日雜記
date: 2025-11-20
show: false
---

希望每天都寫點雜記，只會貼能公開的東西。

{% assign journals = collections.journal | reverse %}
{% assign count = 0 %}
{% for journal in journals %}
{% if journal.data.show != false and count < 3 %}
{% assign count = count | plus: 1 %}

---

## {{ journal.data.title }}

{{ journal.data.preview }}

.... [(繼續閱讀)]({{ journal.url }})

{% endif %}

{% endfor %}

---

## [全部雜記清單](index-all)
