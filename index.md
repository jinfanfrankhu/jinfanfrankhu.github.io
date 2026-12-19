<p>I'm a student at Yale University thinking of majoring in any of Math, Computer Science, and Linguistics. I like writing, I like cats, and I like learning. As of recent, I've been motivated by AI safety.

<p>Check out what I've been <a href="/reads">reading</a>, my <a href="/projects">projects</a>, some of my <a href="/posts">posts</a>, or more <a href="/about">about me</a>.</p>

<!-- Recent posts as a standalone section -->
<h2>Recent Posts</h2>
<ul class="custom-post-list">
  {% for post in site.posts limit:3 %}
    {% assign cat_index = forloop.index0 | modulo: 4 | plus: 1 %}
    <li>
      <img src="/images/cat{{ cat_index }}.png" class="cat-bullet" alt="" />
      <div class="post-content">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        <span class="read-time">{{ post.date | date: "%B %-d, %Y" }}</span>
      </div>
    </li>
  {% endfor %}
</ul>

<h2>Random Reads</h2>
<!-- Every read is rendered; the script below shows 3 at random on each visit
     (without JavaScript, the first 3 show) -->
<ul class="random-reads" id="random-reads">
  {% for item in site.data.reads %}
    {% assign cat = forloop.index0 | modulo: 4 | plus: 1 %}
    {% if forloop.index > 3 %}{% assign hide = true %}{% else %}{% assign hide = false %}{% endif %}
    {% include read-item.html item=item cat=cat hidden=hide %}
  {% endfor %}
</ul>

<script>
(function() {
  const list = document.getElementById('random-reads');
  if (!list) return;
  const items = Array.from(list.children);
  for (let i = items.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [items[i], items[j]] = [items[j], items[i]];
  }
  items.forEach((li, i) => {
    li.hidden = i >= 3;
    if (i < 3) {
      list.appendChild(li);
      const img = li.querySelector('.cat-bullet');
      if (img) img.src = `/images/cat${i + 1}.png`;
    }
  });
})();
</script>

{% assign latest_project = site.projects | where: "display", true | sort: "date" | last %}
<h2>A Recent Project</h2>
<div class="project-card">
  <a href="{{ latest_project.url | relative_url }}">
    <img src="{{ latest_project.image | relative_url }}" alt="{{ latest_project.title }} image" class="project-image"/>
  </a>
  <h2 class="project-title">
    <a href="{{ latest_project.url | relative_url }}">{{ latest_project.title }}</a>
  </h2>
  <p class="project-date"><time datetime="{{ latest_project.date | date_to_xmlschema }}">{{ latest_project.date | date: "%B %Y" }}</time></p>
  <p class="project-description">{{ latest_project.description }}</p>
</div>
