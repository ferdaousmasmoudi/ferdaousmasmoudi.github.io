---
layout: default
permalink: /blog/
title: blog
nav: true
nav_order: 5
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<div class="post">

  {% assign blog_name_size = site.blog_name | size %}
  {% assign blog_description_size = site.blog_description | size %}

  <header class="blog-hero page-banner">
    {% if blog_name_size > 0 %}
      <p class="page-kicker">Blog</p>
      <h1>{{ site.blog_name }}</h1>
    {% else %}
      <h1>Blog</h1>
    {% endif %}
    {% if blog_description_size > 0 %}<p class="blog-lead">{{ site.blog_description }}</p>{% endif %}
  </header>

  {% assign featured_posts = site.posts | where: "featured", "true" %}
  {% if featured_posts.size > 0 %}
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

                      <h3 class="card-title">{{ post.title }}</h3>
                      <p class="card-text">{{ post.description }}</p>

                      {% if post.external_source == blank %}
                        {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
                      {% else %}
                        {% assign read_time = post.feed_content | strip_html | number_of_words | divided_by: 180 | plus: 1 %}
                      {% endif %}
                      {% assign year = post.date | date: "%Y" %}

                      <p class="post-meta">
                        {{ read_time }} min read &nbsp; &middot; &nbsp;
                        <span>
                          <i class="fa-solid fa-calendar fa-sm"></i> {{ year }}
                        </span>
                      </p>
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

  <ul class="post-list">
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

      <li>
        {% if post.thumbnail %}
          <div class="row">
            <div class="col-sm-8">
        {% endif %}

        <h3>
          {% if post.redirect == blank %}
            <a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
          {% elsif post.redirect contains '://' %}
            <a class="post-title" href="{{ post.redirect }}" target="_blank" rel="noopener noreferrer">{{ post.title }}</a>
            <svg width="1.2rem" height="1.2rem" viewBox="0 0 40 40" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <path d="M17 13.5v6H5v-12h6m3-3h6v6m0-6-9 9" class="icon_svg-stroke" stroke="#999" stroke-width="1.5" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round"></path>
            </svg>
          {% else %}
            <a class="post-title" href="{{ post.redirect | relative_url }}">{{ post.title }}</a>
          {% endif %}
        </h3>

        <p>{{ post.description }}</p>
        {% if post.edition_root %}{% include blog-editions.liquid root=post.edition_root article_title=post.title %}{% endif %}

        <p class="post-meta">
          {{ read_time }} min read &nbsp; &middot; &nbsp;
          {{ post.date | date: "%B %d, %Y" }}
          {% if post.external_source %}
            &nbsp; &middot; &nbsp; {{ post.external_source }}
          {% endif %}
        </p>

        <p class="post-tags">
          <span>
            <i class="fa-solid fa-calendar fa-sm"></i> {{ year }}
          </span>

          {% if post.tags and post.tags.size > 0 %}
            &nbsp; &middot; &nbsp;
            {% for tag in post.tags %}
              <span>
                <i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}
              </span>
              {% unless forloop.last %}
                &nbsp;
              {% endunless %}
            {% endfor %}
          {% endif %}

          {% if post.categories and post.categories.size > 0 %}
            &nbsp; &middot; &nbsp;
            {% for category in post.categories %}
              <span>
                <i class="fa-solid fa-tag fa-sm"></i> {{ category }}
              </span>
              {% unless forloop.last %}
                &nbsp;
              {% endunless %}
            {% endfor %}
          {% endif %}
        </p>

        {% if post.thumbnail %}
            </div>
            <div class="col-sm-4">
              <img class="card-img{% if post.edition_root %} archive-thumbnail{% endif %}" src="{{ post.thumbnail | relative_url }}" alt="{{ post.image_alt | default: post.title | escape }}">
            </div>
          </div>
        {% endif %}
      </li>
    {% endfor %}
  </ul>

  {% if page.pagination.enabled %}
    {% include pagination.liquid %}
  {% endif %}

</div>
