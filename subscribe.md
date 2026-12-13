---
layout: page
title: Subscribe
permalink: /subscribe/
description: "Subscribe to Jinfan Frank Hu's newsletter: new posts, new projects, and a monthly reading list by email."
---

<p id="subscribe-thanks" class="subscribe-thanks" hidden>Thanks! Now check your inbox to confirm your subscription.</p>

{% include subscribe-form.html plain=true %}

<script>
  // Kit redirects here with ?thanks=1 after a signup.
  if (new URLSearchParams(window.location.search).get('thanks') === '1') {
    document.getElementById('subscribe-thanks').hidden = false;
  }
</script>
