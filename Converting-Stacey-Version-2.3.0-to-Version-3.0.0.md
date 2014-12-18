By @pbatts

Converting Stacey Version 2.3.0 to Version 3.0.0

If you are already using Stacey version 2.3.0 and want to make the switch to version 3.0.0 it will take a little work but it can be done. Don’t worry, if you have custom templates that you've worked so hard on, you will not lose a thing. All of your hard work will be preserved. In the end you will have new found power in the Twig templating language that is at the heart of the new version of Stacey.

Following are some examples of syntax changes between the two versions. Basically, all you have to do is change your old syntax to the new syntax and everything will work perfectly.

You will need to make changes in your <code>template (.html)</code> files and in your <code>text (.txt)</code> files. In version 3.0.0 you will see references to <code>yaml (.yml)</code> files replacing the <code>text (.txt)</code> files. You can change the file extensions from <code>.txt</code> to <code>.yml</code> to make the conversion or leave the <code>.txt</code> file extension. Stacey 3.0.0 will work with both <code>.txt</code> and <code>.yml</code> file extensions. You are encouraged to learn and use <code>yaml</code> as it is a very powerful Data Serialization Language and a very powerful part of the new Stacey.

With the examples below, you will quickly see the pattern of changes.

Converting a <code>template.html</code> file:<br>
The following examples are from the v2.3.0 <code>templates/index.html</code> template file. In version 3.0.0 this is the <code>templates/default.html</code> template file.<br>
    
    Old Syntax = New Syntax
    @name's = {{ page.name }}'s
    @root_path/?/feed/ = {{ page.root_path }}?/feed/
    @root_path/public/docs/css/screen.css = {{ page.root_path }}docs/css/screen.css
    @root_path">@name = {{ page.root_path }}">{{ page.name }}
    @profession = {{ page.profession }}
    @email = {{ page.email }}
    :navigation = {% include 'partials/navigation/category-lists.html' %}
    Copyright @name @current_year = Copyright {{ page.name }} {{ page.current_year }}
    @root_path/?/feed/ = {{ page.root_path }}?/feed/

Converting the <code>text (.txt)</code> files:<br>
Examples of the v2.3.0 <code>content/about/about.txt</code> file. In version v3.0.0 this is the <code>content/about/about.yml</code> file. Note that the only changes are 1) the hyphen (-) line separator is eliminated. 2) a pipe ( | ) must follow the key: in some instances 3) the paragraph or new line must be indented by at least two spaces.<br>

    Old Syntax:
    title: About Ãame
    -
    content: 
    Lorem ipsum …

    New Syntax:
    title: About Ãame
    content: |
      Lorem ipsum…

You can find complete converted versions of Stacey Template 2 and Template 3 here:<br>
https://github.com/pbatts/stacey-template2<br>
https://github.com/pbatts/stacey-template3
