---
layout: default
title: About Me
---

<img class="profile-picture" src="{{ site.baseurl }}/assets/images/profile.png" alt="Karina Tehusijarana">

# Hello! I'm Karina.

Welcome to **Sok Tehu**, my personal playground of essays, commentary, random thoughts, and photographs. 

The name is a playful play on the Indonesian phrase *"sok tahu"* (meaning "know-it-all" or "pretending to know") and my last name, **Tehusijarana**. It's a fitting space for someone who likes to write essays and think about things a bit too much.

I used to host my essays on Medium, but I wanted a space that felt truly mine—where I could control the structure, details, and photography without algorithmic recommendations or paywalls in the way.

---

<section class="essay-section">
    <h2>Recent Essays</h2>
    
    {% if site.posts.size > 0 %}
        <ul class="essay-list">
            {% for post in site.posts limit: 5 %}
                <li class="essay-item">
                    <div class="essay-meta">
                        <span class="essay-date">{{ post.date | date: "%B %d, %Y" }}</span>
                        <span class="essay-meta-separator">•</span>
                        <span class="essay-read-time">
                            {% assign words = post.content | number_of_words %}
                            {% if words < 360 %}
                                1 min read
                            {% else %}
                                {{ words | divided_by: 180 | plus: 1 }} min read
                            {% endif %}
                        </span>
                    </div>
                    <h3 class="essay-title">
                        <a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a>
                    </h3>
                    <p class="essay-excerpt">
                        {% if post.description %}
                            {{ post.description }}
                        {% else %}
                            {{ post.excerpt | strip_html | strip_newlines | truncate: 150 }}
                        {% endif %}
                    </p>
                </li>
            {% endfor %}
        </ul>
    {% else %}
        <p class="no-essays">No essays posted yet. Watch this space!</p>
    {% endif %}
</section>

