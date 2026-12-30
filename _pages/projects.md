---
layout: default
permalink: /projects/
title: projects
nav: true
nav_order: 1
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 25
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<div class="post">

  {% if site.display_tags and site.display_tags.size > 0 or site.display_categories and site.display_categories.size > 0 %}
  <div class="tag-category-list">
    <ul class="p-0 m-0">
      <li>
        <a class="filter-pill is-active" href="{{ '/projects/' | relative_url }}" data-filter-type="all" data-filter-value="" aria-pressed="true">all</a>
      </li>
      <p>&bull;</p>
      {% for tag in site.display_tags %}
        <li>
          <a class="filter-pill" href="{{ tag | slugify | prepend: '/projects/tag/' | relative_url }}" data-filter-type="tag" data-filter-value="{{ tag | slugify }}" aria-pressed="false">
            <i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}
          </a>
        </li>
        {% unless forloop.last %}
          <p>&bull;</p>
        {% endunless %}
      {% endfor %}
      {% if site.display_categories.size > 0 and site.display_tags.size > 0 %}
        <p>&bull;</p>
      {% endif %}
      {% for category in site.display_categories %}
        <li>
          <a class="filter-pill" href="{{ category | slugify | prepend: '/projects/category/' | relative_url }}" data-filter-type="category" data-filter-value="{{ category | slugify }}" aria-pressed="false">
            <i class="fa-solid fa-tag fa-sm"></i> {{ category }}
          </a>
        </li>
        {% unless forloop.last %}
          <p>&bull;</p>
        {% endunless %}
      {% endfor %}
    </ul>
  </div>
  {% endif %}

  {% assign featured_posts = site.posts | where: "featured", "true" %}
  {% if featured_posts.size > 0 %}
  <br>

  <div class="container featured-posts">
    {% assign is_even = featured_posts.size | modulo: 2 %}
    <div class="row row-cols-{% if featured_posts.size <= 2 or is_even == 0 %}2{% else %}3{% endif %}">
      {% for post in featured_posts %}
      <div class="col mb-4">
        <a href="{{ post.url | relative_url }}">
          <div class="card hoverable">
            <div class="row g-0">
              <div class="col-md-12">
                <div class="card-body">
                  <div class="float-right">
                    <i class="fa-solid fa-thumbtack fa-xs"></i>
                  </div>
                  <h3 class="card-title text-lowercase">{{ post.title }}</h3>
                  <p class="card-text">{{ post.description }}</p>
                </div>
              </div>
            </div>
          </div>
        </a>
      </div>
      {% endfor %}
    </div>
  </div>
  <hr>
  {% endif %}

  <ul class="post-list projects-list">
    {% if page.pagination.enabled %}
      {% assign postlist = paginator.posts %}
    {% else %}
      {% assign postlist = site.posts %}
    {% endif %}

    {% for post in postlist %}
      {% if post.external_source == blank %}
        {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
      {% else %}
        {% assign read_time = post.feed_content | strip_html | number_of_words | divided_by: 180 | plus: 1 %}
      {% endif %}
      {% assign year = post.date | date: "%Y" %}
      {% assign tags = post.tags | join: "" %}
      {% assign categories = post.categories | join: "" %}

      {%- comment -%}
      Compute the primary link for the card (overlay).
      - Prefer post.url when no redirect.
      - If redirect has :// use as-is.
      - Else treat redirect as internal.
      {%- endcomment -%}
      {% capture card_href %}
        {% if post.redirect == blank %}
          {{ post.url | relative_url }}
        {% elsif post.redirect contains '://' %}
          {{ post.redirect }}
        {% else %}
          {{ post.redirect | relative_url }}
        {% endif %}
      {% endcapture %}

      {% capture tag_slugs %}{% for tag in post.tags %}{{ tag | slugify }},{% endfor %}{% endcapture %}
      {% capture cat_slugs %}{% for category in post.categories %}{{ category | slugify }},{% endfor %}{% endcapture %}

      <li class="project-item" data-tags="{{ tag_slugs | strip }}" data-categories="{{ cat_slugs | strip }}">
        <!-- The invisible overlay makes the whole block clickable -->
        <a class="card-link-overlay" href="{{ card_href | strip }}" aria-label="{{ post.title }}"></a>

        {% if post.thumbnail %}
        <div class="row">
          <div class="col-sm-9">
        {% endif %}

        <!-- Title is plain text now; overlay handles click -->
        <h3 class="post-title">{{ post.title }}</h3>
        <p>{{ post.description }}</p>

        <p class="post-tags">
          {% if tags != "" %}
            {% for tag in post.tags %}
              <a class="inner-link" href="{{ tag | slugify | prepend: '/projects/tag/' | prepend: site.baseurl }}" data-filter-type="tag" data-filter-value="{{ tag | slugify }}">
                <i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}
              </a>
              {% unless forloop.last %}&nbsp;{% endunless %}
            {% endfor %}
          {% endif %}

          {% if categories != "" %}
            &nbsp; &middot; &nbsp;
            {% for category in post.categories %}
              <a class="inner-link" href="{{ category | slugify | prepend: '/projects/category/' | prepend: site.baseurl }}" data-filter-type="category" data-filter-value="{{ category | slugify }}">
                <i class="fa-solid fa-tag fa-sm"></i> {{ category }}
              </a>
              {% unless forloop.last %}&nbsp;{% endunless %}
            {% endfor %}
          {% endif %}
        </p>

        {% if post.thumbnail %}
          </div>
          <div class="col-sm-3 project-thumb">
            {% if post.thumbnail_hover %}
              <div class="thumb-swap">
                <img class="card-img thumb-base" src="{{ post.thumbnail | relative_url }}"
                     alt="thumbnail for {{ post.title }}">
                <img class="card-img thumb-alt" src="{{ post.thumbnail_hover | relative_url }}"
                     alt="" aria-hidden="true">
              </div>
            {% else %}
              <img class="card-img" src="{{ post.thumbnail | relative_url }}"
                   alt="thumbnail for {{ post.title }}">
            {% endif %}
          </div>
        </div>
        {% endif %}
      </li>
    {% endfor %}
  </ul>

  <p class="projects-empty" id="projects-empty" hidden>No projects match this filter.</p>

  {% if page.pagination.enabled %}
    {% include pagination.liquid %}
  {% endif %}

</div>

<script>
  (function () {
    const items = Array.from(document.querySelectorAll(".projects-list .project-item"));
    const pills = Array.from(document.querySelectorAll(".tag-category-list .filter-pill"));
    const emptyMsg = document.getElementById("projects-empty");
    const reducedMotion = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    const finePointer = window.matchMedia && window.matchMedia("(hover: hover) and (pointer: fine)").matches;

    let activeType = "all";
    let activeValue = "";

    function matches(item, type, value) {
      if (type === "all" || !value) return true;
      const raw = type === "tag" ? item.dataset.tags : item.dataset.categories;
      return (raw || "").split(/[\s,]+/).filter(Boolean).includes(value);
    }

    function applyFilter(type, value, updateUrl) {
      if (type === activeType && value === activeValue && type !== "all") {
        type = "all";
        value = "";
      }
      activeType = type;
      activeValue = value;

      pills.forEach((pill) => {
        const isMatch = pill.dataset.filterType === type && (pill.dataset.filterValue || "") === value;
        pill.classList.toggle("is-active", isMatch);
        pill.setAttribute("aria-pressed", String(isMatch));
      });

      let visibleCount = 0;
      items.forEach((item) => {
        const show = matches(item, type, value);
        if (show) {
          visibleCount += 1;
          item.hidden = false;
          item.classList.remove("is-filtered-out");
          item.classList.add("is-revealed");
        } else {
          item.classList.add("is-filtered-out");
          if (reducedMotion) {
            item.hidden = true;
          } else {
            window.setTimeout(() => {
              if (item.classList.contains("is-filtered-out")) item.hidden = true;
            }, 180);
          }
        }
      });

      if (emptyMsg) emptyMsg.hidden = visibleCount > 0;

      if (updateUrl && window.history && window.history.replaceState) {
        const url = new URL(window.location.href);
        url.searchParams.delete("tag");
        url.searchParams.delete("category");
        if (type === "tag" && value) url.searchParams.set("tag", value);
        if (type === "category" && value) url.searchParams.set("category", value);
        window.history.replaceState({}, "", url.pathname + url.search + url.hash);
      }
    }

    document.querySelectorAll("[data-filter-type]").forEach((link) => {
      link.addEventListener("click", (e) => {
        if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) return;
        e.preventDefault();
        const type = link.dataset.filterType || "all";
        const value = link.dataset.filterValue || "";
        applyFilter(type, value, true);
      });
    });

    // Restore filter from URL query params on load
    const params = new URLSearchParams(window.location.search);
    if (params.get("tag")) {
      applyFilter("tag", params.get("tag"), false);
    } else if (params.get("category")) {
      applyFilter("category", params.get("category"), false);
    }

    // Subtle scroll-reveal for cards below the fold
    if (!reducedMotion && "IntersectionObserver" in window) {
      const vh = window.innerHeight || 800;
      const observer = new IntersectionObserver(
        (entries) => {
          entries
            .filter((entry) => entry.isIntersecting)
            .forEach((entry, idx) => {
              const el = entry.target;
              el.style.transitionDelay = `${Math.min(idx * 45, 220)}ms`;
              el.classList.add("is-revealed");
              observer.unobserve(el);
              window.setTimeout(() => {
                el.style.transitionDelay = "";
              }, 550);
            });
        },
        { threshold: 0.08, rootMargin: "0px 0px -24px 0px" }
      );

      items.forEach((item) => {
        if (item.hidden) return;
        const rect = item.getBoundingClientRect();
        if (rect.top > vh * 0.92) {
          item.classList.add("reveal-item");
          observer.observe(item);
        }
      });
    }

    // Cursor-reactive radial glow on project and featured cards
    if (finePointer && !reducedMotion) {
      document.querySelectorAll(".projects-list .project-item, .featured-posts .card").forEach((card) => {
        card.classList.add("cursor-glow");
        card.addEventListener("pointermove", (e) => {
          const rect = card.getBoundingClientRect();
          card.style.setProperty("--mx", `${e.clientX - rect.left}px`);
          card.style.setProperty("--my", `${e.clientY - rect.top}px`);
        });
      });
    }
  })();
</script>
