---
layout: page
title: Posts
permalink: /posts/
---
<div class="tag-hub">
  <div id="tag-buttons"></div>
  <p id="tag-status" class="tag-status" aria-live="polite"></p>

  <ul id="tagged-posts"></ul>
</div>

{% include tag-filter.html %}

<script>
const posts = [
  {% for post in site.posts %}
    {
      title: {{ post.title | jsonify }},
      url: {{ post.url | relative_url | jsonify }},
      date: {{ post.date | date: "%b %-d, %Y" | jsonify }},
      tags: {{ post.tags | jsonify }},
      minutes: {{ post.content | number_of_words | divided_by:250 | ceil }}
    },
  {% endfor %}
];

const postsList = document.getElementById('tagged-posts');

function renderPosts(shown) {
  postsList.innerHTML = '';
  shown.forEach((post, i) => {
    const li = document.createElement('li');
    li.classList.add('custom-post-item');

    // Cat bullet, cycling through four cats
    const img = document.createElement('img');
    img.src = `/images/cat${i % 4 + 1}.png`;
    img.alt = '';
    img.className = 'cat-bullet';

    const a = document.createElement('a');
    a.href = post.url;
    a.textContent = post.title;

    const div = document.createElement('div');
    div.className = 'post-content';
    div.appendChild(a);

    const readTime = document.createElement('span');
    readTime.className = 'read-time';
    readTime.textContent = `${post.date} · ~${post.minutes} min read`;
    div.appendChild(readTime);

    li.appendChild(img);
    li.appendChild(div);
    postsList.appendChild(li);
  });
}

TagFilter({
  container: document.getElementById('tag-buttons'),
  status: document.getElementById('tag-status'),
  items: posts,
  render: renderPosts,
  noun: ['post', 'posts']
});
</script>
