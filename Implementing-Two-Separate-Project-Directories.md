by @ pbatts

<h3>Implementing Two Separate Project Directories</h3>

The outline below will allow for the implementation of two separate project directories. The end result will be two new navigation points, in the sidebar navigation, for the two new project directories, and a new Home page. For the purpose of this exercise, the names of the two new directories will be Artwork and News.

1. Create the new Artwork directory with included project files. Name this directory `1.artwork`

2. Name this directory’s `.yml` file `artwork-category.yml`<br>
   The title `key: value` pair in this file should be `title: Artwork`. This will be the name that appears in the sidebar navigation.

3. Create the new News directory with included project files. Name this directory `2.news`

4. Name this directory’s `.yml` file `news-category.yml`<br>
   The title `key: value` pair in this file should be `title: News`. This will be the name that appears in the sidebar navigation.

5. Create a duplicate of the `templates/partials/navigation/category-lists.html` file.

6. Rename this duplicate `category-lists.html` file to `multi-category-lists.html`

7. Replace the contents of this `multi-category-lists.html` file with:

        {% if page.children %}
          <ul class="projects">
          {% for child in page.children %}
            <li class="col seven {{ child.id }}">
              <p class="date col one">{{ child.date | date("Y, M-") }}</p>
              <h2 class="col five">
                {% if child.thumb %}
                  <img src="{{ child.thumb.url }}" width="{{ child.thumb.width }}" height="{{ child.thumb.height }}" class="project-thumb" alt="">
                {% endif %}
                <a href="{{ child.url }}">{{ child.title }}</a>
              </h2>
            </li>
          {% endfor %}
          </ul>
        {% endif %}

8. Create one duplicate copy of `templates/default.html`

9. Rename this duplicate file to `artwork-category.html`

10. In this new `artwork-category.html` file:<br>
  Replace line 20 

  `{% include 'partials/navigation/category-lists.html' %}`
  
  With

  `{% include 'partials/navigation/multi-category-lists.html' %}`

11. Create one duplicate copy of the new `artwork-category.html` file.

12. Rename this duplicate `artwork-category.html` file to `news-category.html`

13. In the `templates/default.html` file:<br>
  Replace Line 20<br>

        {% include 'partials/navigation/category-lists.html' %}

  With

        <p class="date col one">&#160;</p>
          Home page content goes here

<h3>Custom text for “Next project” and “Previous project” navigation links in project pages for use when utilizing two separate project directories.</h3>

The following will allow for the “Next project” and “Previous project” navigation links that appear on the project pages to be renamed as desired. For example, using the previous examples for creating two project directories, the Artwork project pages next/previous navigation links could be changed to “Next Artwork Project” and “Previous Artwork Project”. Likewise, the News project pages next/previous navigation links could be changed to “Next News Article” and “Previous News Article”.

1. Create two duplicate copies of `templates/partials/next-page.html`

2. Rename one duplicate `next-page.html` to `artwork-next-page.html`

3. Replace the contents of the new `artwork-next-page.html` file with:

        {% for sibling in page.next_sibling %}
          <p><a href="{{ sibling.url }}">Next Artwork Project</a>: &rarr; {{ sibling.title }}</p>
        {% endfor %}

4. Rename the other duplicate `next-page.html` to `news-next-page.html`

5. Replace the contents of the new `news-next-page.html` file with:

        {% for sibling in page.next_sibling %}
          <p><a href="{{ sibling.url }}">Next News Article</a>: &rarr; {{ sibling.title }}</p>
        {% endfor %}

6. Create two duplicate copies of `templates/partials/previous-page.html`

7. Rename one duplicate of `previous-page.html` to `artwork-previous-page.html`

8. Replace the contents of the new `artwork-previous-page.html` file with:

        {% for sibling in page.previous_sibling %}
          <p><a href="{{ sibling.url }}">Previous Artwork Project</a>: &larr; {{ sibling.title }}</p>
        {% endfor %}

9. Rename the other duplicate of `previous-page.html` to `news-previous-page.html`

10. Replace the contents of the new `news-previous-page.html` file with:

        {% for sibling in page.previous_sibling %}
          <p><a href="{{ sibling.url }}">Previous News Article</a>: &larr; {{ sibling.title }}</p>
        {% endfor %}

11. Create two duplicate copies of `templates/project.html`

12. Rename one duplicate of `project.html` to `artwork-project.html`

13. Change lines 36 and 37 in the new `artwork-project.html` file.<br>
  Old           

        {% include 'partials/next-page.html' %}
        {% include 'partials/previous-page.html' %}

  New

        {% include 'partials/artwork-next-page.html' %}
        {% include 'partials/artwork-previous-page.html' %}

14. Rename the other duplicate of `project.html` to `news-project.html`

15. Change lines 36 and 37 of the new `news-project.html` file.

  Old

        {% include 'partials/next-page.html' %}
        {% include 'partials/previous-page.html' %}

  New

        {% include 'partials/news-next-page.html' %}
        {% include 'partials/news-previous-page.html' %}

16. Rename all `project.yml` files in the individual artwork project directories to `artwork-project.yml`

17. Rename all `project.yml` files in the individual news project directories to `news-project.yml`
