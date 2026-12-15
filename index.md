---
title: 關於老翰
layout: layouts/layout.html
---

<!-- 頭像照片 -->
<!-- 備註：大部分的時候不想用 html 語法，這裡是個例外 -->
<div align="center">
  <img class="portrait-image" src="/assets/images/by-people/laohanj_370x370.jpg" alt="老翰照片">
</div>

- TRPG 愛好者
- 2019 ~ 2026 有時會參與一些 TRPG 推廣的活動、開推廣團等等
- 2027 暫定休息，還沒想好之後要做什麼，先在一些朋友開的團當玩家跑團
- 喜歡一些科幻或奇幻作品例如鋼彈、星際大戰、 Star Trek 、魔戒（包含哈比人與三部曲）、龍槍等等，但現在看書少，看影視多（希望不要太沉迷於社群網站上的短片）

## 聯絡方式

有 TRPG 相關的事務想聊可以從以下幾個地方找到我。

- Email: dragonicnotes @ gmail
- [臉書頁面](https://www.facebook.com/DragonicNotes)
- [IG](https://www.instagram.com/laohanj)

## 其他連結

- [twitch](https://www.twitch.tv/laohanj)
- [YouTube](https://www.youtube.com/@laohanj)
- [噗浪](https://www.plurk.com/laohanj)
- [Level 1 Game Jam ](https://level1gamejam.itch.io/)

### 筆記與草稿的去處

- TRPG：[老翰的地下城v2](https://laohanj.blogspot.com/)

![自己畫的，正要進入地城的冒險者們](/assets/images/by-people/dungeon23_cover.jpg)

{% for post in collections.post reversed %}

{% if post.data.show != false %}

---

## {{ post.data.title }}

{{ post.content }}

{% endif %}

{% endfor %}
