---
title: "Biblioteczka"
permalink: /library/
layout: single
author_profile: false
---
<p style="font-size: 1.25em; line-height: 1.5; margin-bottom: 1.5em;">
  Książki, które ukształtowały moje spojrzenie na technologię, psychologię i to, co dzieje się na styku człowieka z maszyną. Możesz przeszukać je po słowach kluczowych albo przefiltrować po tagach.
</p>

<div class="library-controls">
  <input type="text" id="book-search" placeholder="Szukaj po tytule, autorze lub opisie..." />
  <div id="tag-filters" class="tag-buttons">
    <button class="tag-btn active" data-tag="all">Wszystkie</button>
    {% assign all_tags = site.data.books | map: "tags" | flatten | uniq | sort %}
    {% for tag in all_tags %}
      <button class="tag-btn" data-tag="{{ tag | downcase }}">#{{ tag }}</button>
    {% endfor %}
  </div>
</div>

<div id="books-list">
  {% for book in site.data.books %}
    <div class="book-card" 
         data-tags="{{ book.tags | join: ',' | downcase }}" 
         data-search="{{ book.title | downcase }} {{ book.author | downcase }} {{ book.review | downcase }}">
      <div class="book-cover">
        <img src="{{ book.cover | relative_url }}" alt="Okładka książki {{ book.title }} – {{ book.author }}">
      </div>
      <div class="book-info">
        <h3>{{ book.title }}</h3>
        <p class="book-author">{{ book.author }}</p>
        <div class="book-tags">
          {% for tag in book.tags %}
            <span class="book-tag">#{{ tag }}</span>
          {% endfor %}
        </div>
        <p class="book-review">{{ book.review }}</p>
      </div>
    </div>
  {% endfor %}
</div>

<style>
  .library-controls {
    margin-bottom: 2em;
  }
  #book-search {
    width: 100%;
    padding: 0.6em 0.8em;
    margin-bottom: 0.8em;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 0.95em;
  }
  .tag-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4em;
  }
  .tag-btn {
    padding: 0.3em 0.75em;
    border: 1px solid #888;
    border-radius: 15px;
    background: transparent;
    cursor: pointer;
    font-size: 0.8em;
    transition: all 0.2s;
  }
  .tag-btn.active, .tag-btn:hover {
    background: #333;
    color: #fff;
    border-color: #333;
  }
  .book-card {
    display: flex;
    gap: 1.5em;
    margin-bottom: 2em;
    padding-bottom: 1.5em;
    border-bottom: 1px solid rgba(128,128,128,0.25);
  }
  .book-cover img {
    width: 120px;
    min-width: 120px;
    height: auto;
    border-radius: 4px;
    box-shadow: 0 3px 8px rgba(0,0,0,0.2);
  }
  .book-info h3 {
    margin-top: 0;
    margin-bottom: 0.2em;
  }
  .book-author {
    font-weight: bold;
    opacity: 0.8;
    margin-bottom: 0.5em;
    font-size: 0.95em;
  }
  .book-tags {
    margin-bottom: 0.8em;
  }
  .book-tag {
    display: inline-block;
    font-size: 0.75em;
    padding: 0.15em 0.5em;
    margin-right: 0.3em;
    background: rgba(128,128,128,0.15);
    border-radius: 4px;
  }
  .book-review {
    font-size: 0.95em;
    margin-bottom: 0;
  }
  @media (max-width: 600px) {
    .book-card {
      flex-direction: column;
      align-items: center;
      text-align: center;
    }
    .book-cover img {
      width: 140px;
    }
  }
</style>

<script>
  document.addEventListener("DOMContentLoaded", function() {
    const searchInput = document.getElementById("book-search");
    const tagButtons = document.querySelectorAll(".tag-btn");
    const bookCards = document.querySelectorAll(".book-card");
    let activeTag = "all";

    function filterBooks() {
      const query = searchInput.value.toLowerCase().trim();
      bookCards.forEach(card => {
        const tags = card.getAttribute("data-tags").split(",");
        const searchText = card.getAttribute("data-search");
        const matchesTag = (activeTag === "all") || tags.includes(activeTag);
        const matchesSearch = searchText.includes(query);
        card.style.display = (matchesTag && matchesSearch) ? "flex" : "none";
      });
    }

    searchInput.addEventListener("input", filterBooks);

    tagButtons.forEach(btn => {
      btn.addEventListener("click", function() {
        tagButtons.forEach(b => b.classList.remove("active"));
        this.classList.add("active");
        activeTag = this.getAttribute("data-tag");
        filterBooks();
      });
    });
  });
</script>
