---
layout: default
title: 查詢文章
permalink: /search/
---

# 查詢文章

<div style="display:flex; gap:0.5rem; flex-wrap:wrap; margin-bottom:1rem;">
  <input id="q" type="search" placeholder="輸入關鍵字（標題、標籤、內文）..." style="flex:1; min-width:220px; padding:0.5rem; font-size:1rem;">
  <select id="filter-topic" style="padding:0.5rem;">
    <option value="">所有主題</option>
  </select>
  <select id="filter-year" style="padding:0.5rem;">
    <option value="">所有年份</option>
  </select>
</div>

<ul id="results" class="article-list"></ul>

<script>
(async function () {
  const res = await fetch('{{ "/search.json" | relative_url }}');
  const data = await res.json();

  const qEl = document.getElementById('q');
  const topicEl = document.getElementById('filter-topic');
  const yearEl = document.getElementById('filter-year');
  const resultsEl = document.getElementById('results');

  const topics = [...new Set(data.map(d => d.topic).filter(Boolean))].sort();
  topics.forEach(t => topicEl.add(new Option(t, t)));

  const years = [...new Set(data.map(d => d.year).filter(Boolean))].sort().reverse();
  years.forEach(y => yearEl.add(new Option(y + ' 年', y)));

  function render() {
    const q = qEl.value.trim().toLowerCase();
    const topic = topicEl.value;
    const year = yearEl.value;

    const matched = data.filter(item => {
      if (topic && item.topic !== topic) return false;
      if (year && item.year !== year) return false;
      if (!q) return true;
      const haystack = [
        item.title,
        item.topic,
        (item.tags || []).join(' '),
        item.summary,
        item.content
      ].join(' ').toLowerCase();
      return haystack.includes(q);
    });

    if (matched.length === 0) {
      resultsEl.innerHTML = '<li>找不到符合條件的文章。</li>';
      return;
    }

    resultsEl.innerHTML = matched.map(item => `
      <li>
        <span>
          ${item.topic ? `<span class="badge">${item.topic}</span>` : ''}
          <a href="${item.url}">${item.title}</a>
        </span>
        <span class="meta" style="margin:0;">${item.date}</span>
      </li>
    `).join('');
  }

  qEl.addEventListener('input', render);
  topicEl.addEventListener('change', render);
  yearEl.addEventListener('change', render);
  render();
})();
</script>
