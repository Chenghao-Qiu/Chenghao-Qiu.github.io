---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a PhD student (2025–) in Computer Science at [Texas A&M University](https://www.tamu.edu)<img class="inline-logo" src="/images/logos/tamu.png" alt="TAMU logo">, advised by Dr. [Yi Zhou](https://sites.google.com/site/yizhouhomepage/home). I hold my B.S. degree in Computer Science from [Tianjin University](https://en.tju.edu.cn/)<img class="inline-logo" src="/images/logos/tju.png" alt="TJU logo">.

My contact info is in the sidebar, and here is my [CV](/cv/).

Research
======
See the <a href="/publications/">full publication list</a> or my <a href="{{ site.author.googlescholar }}" target="_blank">Google Scholar profile</a>.

My current research mainly focuses on machine learning and foundation models, particularly LLM In-Context Learning (ICL). I also work on efficient and robust neural networks, including analog compute-in-memory (CIM).

<span style="color: #c0392b;">If you're interested in collaborating or just want to chat about research, feel free to email me!</span>

Selected Publications
------
<p class="home-pubs__note">
  <sup>*</sup> equal contribution &nbsp;·&nbsp; <sup>†</sup> corresponding author
</p>
<div class="home-pubs">
{% for post in site.publications reversed %}
  {% if post.selected %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}
</div>

News
======
<div class="news-list">

  <span class="news-date">Sep, 2026</span>
  <span class="news-text">
    Our paper "OASIS" accepted by NeurIPS 2026! 🎉
    <a href="https://openreview.net/forum?id=yjVSLVS0Dh" target="_blank">link</a>
  </span>

  <span class="news-date">Jul, 2026</span>
  <span class="news-text">
    Our paper "DAPA" accepted by COLM 2026! 🎉
    <a href="https://openreview.net/forum?id=6EJ27eMSBB" target="_blank">link</a>
  </span>

  <span class="news-date">Nov, 2025</span>
  <span class="news-text">
    Passed my PhD qualifying exam! 🤠
  </span>

  <span class="news-date">Aug, 2025</span>
  <span class="news-text">
    Started my PhD in <a href="https://engineering.tamu.edu/cse" target="_blank">Computer Science</a> at <a href="https://www.tamu.edu" target="_blank">Texas A&M University</a>. 🤠
  </span>

  <span class="news-date">May, 2025</span>
  <span class="news-text">
    Our paper "GERM" accepted by ICML 2025! 🎉 Many thanks to all my co-authors.
    <em>(Co-first author)</em>
    <a href="https://openreview.net/forum?id=oyUiJmkD7H" target="_blank">link</a>
  </span>

  <!-- 添加更多新闻条目：复制下面两行，放到列表最上面 -->
  <!-- <span class="news-date">Mon, YYYY</span>
  <span class="news-text">Another news item here...</span> -->
</div>

Academic Service
======
- **Area Chair**: ES-Reasoning @ ICLR 2026
- **Journal Reviewer**: DMLR
- **Conference Reviewer**: ICLR 2026/2027, ICML 2026, NeurIPS 2026
- **Workshop Proposal Reviewer**: ICLR 2027

<!-- A data-driven personal website
======
Like many other Jekyll-based GitHub Pages templates, Academic Pages makes you separate the website's content from its form. The content & metadata of your website are in structured markdown files, while various other files constitute the theme, specifying how to transform that content & metadata into HTML pages. You keep these various markdown (.md), YAML (.yml), HTML, and CSS files in a public GitHub repository. Each time you commit and push an update to the repository, the [GitHub pages](https://pages.github.com/) service creates static HTML pages based on these files, which are hosted on GitHub's servers free of charge.

Many of the features of dynamic content management systems (like Wordpress) can be achieved in this fashion, using a fraction of the computational resources and with far less vulnerability to hacking and DDoSing. You can also modify the theme to your heart's content without touching the content of your site. If you get to a point where you've broken something in Jekyll/HTML/CSS beyond repair, your markdown files describing your talks, publications, etc. are safe. You can rollback the changes or even delete the repository and start over -- just be sure to save the markdown files! Finally, you can also write scripts that process the structured data on the site, such as [this one](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb) that analyzes metadata in pages about talks to display [a map of every location you've given a talk](https://academicpages.github.io/talkmap.html).

Getting started
======
1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
2. Fork [this repository](https://github.com/academicpages/academicpages.github.io) by clicking the "fork" button in the top right. 
3. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
4. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](http://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
5. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
6. Check status by going to the repository settings, in the "GitHub pages" section

Site-wide configuration
------
The main configuration file for the site is in the base directory in [_config.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_config.yml), which defines the content in the sidebars and other site-wide features. You will need to replace the default variables with ones about yourself and your site's github repository. The configuration file for the top menu is in [_data/navigation.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_data/navigation.yml). For example, if you don't have a portfolio or blog posts, you can remove those items from that navigation.yml file to remove them from the header. 

Create content & metadata
------
For site content, there is one markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory).

**Markdown generator**

I have also created [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual markdown files that will be properly formatted for the Academic Pages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the markdown files, then commit and push them to the GitHub repository.

How to edit your site's GitHub repository
------
Many people use a git client to create files on their local computer and then push them to GitHub's servers. If you are not familiar with git, you can directly edit these configuration and markdown files directly in the github.com interface. Navigate to a file (like [this one](https://github.com/academicpages/academicpages.github.io/blob/master/_talks/2012-03-01-talk-1.md) and click the pencil icon in the top right of the content preview (to the right of the "Raw | Blame | History" buttons). You can delete a file by clicking the trashcan icon to the right of the pencil icon. You can also create new files or upload files by navigating to a directory and clicking the "Create new file" or "Upload files" buttons. 

Example: editing a markdown file for a talk
![Editing a markdown file for a talk](/images/editing-talk.png)

For more info
------
More info about configuring Academic Pages can be found in [the guide](https://academicpages.github.io/markdown/). The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful. -->
