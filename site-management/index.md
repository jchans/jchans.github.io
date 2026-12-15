---
title: 網誌管理備忘
preview: 一些寫法的備忘
tag: post
---

紀錄一些這個網誌的使用上的備忘

---

## 摘要

- 就我目前的寫作習慣與整理檔案的方式，也許 Eleventy 對我來說是比較適合的工具？
- [工具筆記待整理](tool-notes-all)
- 這個靜態網站的 CSS 用 Claude Code 整理過。本來是我自己寫，但我寫得東拼西湊，後來還是決定請 AI 調整看看，覺得還算順眼，就先沿用了。2026-12-14

## 文章中放圖片

```
![A wizard commanding the pen to write](/assets/images/by-date/2026/LaohansTRPG_2026_cover.jpg)
```

結果：

![A wizard commanding the pen to write](/assets/images/by-date/2026/LaohansTRPG_2026_cover.jpg)

## 測試 Quote

寫法參考： https://css-tricks.com/blockquote-bulge/

這裡寫點引用的東西

> 引用會是什麼形式？
> 測試空行
>
> 這是空一行之後
>
> 測試長句子一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十一二三四五六七八九十

引用之後再寫點東西

看來是段落？

## 測試 Code Block

寫法參考： https://css-tricks.com/considerations-styling-pre-tag/

```
sudo apt update
sudo apt upgrade
```

## 列出文章

https://www.11ty.dev/docs/collections/

```
{% raw %}
{% for post in collections.post reversed %}

<h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
<p>{{ post.data.preview }}</p>

{% endfor %}
{% endraw %}
```

目前 Liquid 的語法是用以下方式去寫，但可能有更好的作法，待研究（25-1125）。

- https://github.com/11ty/eleventy/issues/791

```
{% raw %}
{% raw %}
{% endraw %}
```

比較長的 code ，修改了 css 的設定讓 codeblock 內容可以捲動 。（這顯然是想到以前那個 [糖果的廣告](https://www.youtube.com/watch?v=QYElO9T2JkU) ）

```
long long long long long long long long long long long long long long long long long long long long long long long long long long long long long long long long long
```

## log

- 2026-12-15 ，把網站標題從「老翰記事本」改成「老翰點踢打不溜」，好像有點重要？記一下。
- 2026-12-14 ，把 bundle.css 給 Claude Code 整理過。
- 2025-11-20 ，把這 Eleventy 做的靜態頁面整理好，今天開始慢慢把一些寫的東西集中、搬過來吧。
