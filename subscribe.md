---
layout: page
title: Subscribe
permalink: /subscribe/
description: "Subscribe to Jinfan Frank Hu's newsletter: new posts, new projects, and a monthly reading list by email."
---

<p id="subscribe-thanks" class="subscribe-thanks" role="status" hidden>Thanks, you're on the list! Emails come straight from me, so if one ever lands in spam, marking it "not spam" helps.</p>

{% include subscribe-form.html plain=true %}

<script>
  // Kit redirects here with ?thanks=1 after a signup.
  if (new URLSearchParams(window.location.search).get('thanks') === '1') {
    document.getElementById('subscribe-thanks').hidden = false;
    document.querySelector('.subscribe').hidden = true;
  }
</script>
