---
layout: bio
---

Shan-Yuan Teng is an **Assistant Professor** and Yushan Young Fellow in the **Department of Computer Science & Information Engineering** (CSIE) at **National Taiwan University** (NTU) in Taipei, Taiwan, where he leads the [Dexterous Interaction Lab](https://lab.tengshanyuan.info).

Shan-Yuan's research advances **multimodal user interfaces**, with a focus on **haptic devices** that create programmable sensations of touch and force. These devices aim to enhance users' dexterity in virtual and augmented reality (VR/AR/XR), wearables, and assistive technologies. His work has been published at premier **Human-Computer Interaction (HCI)** venues, including **ACM CHI and UIST**, and demonstrated at SIGGRAPH and IEEE Haptics. He has served as an **Associate Chair** for CHI, UIST, DIS, and SIGGRAPH Asia Emerging Technologies.

Shan-Yuan received his PhD in Computer Science from the **University of Chicago**, advised by [Prof. Pedro Lopes](http://plopes.org/). Shan-Yuan also holds an M.S. in Computer Science and a B.S. in Electrical Engineering from National Taiwan University.

[&nbsp;tengshanyuan@csie.ntu.edu.tw&nbsp;] [&nbsp;[CV](/ShanYuanTeng_CV.pdf)&nbsp;] [&nbsp;[Google&nbsp;Scholar](https://scholar.google.com/citations?user=FOngQGAAAAAJ)&nbsp;] [&nbsp;[ORCID](https://orcid.org/0000-0002-1079-097X)&nbsp;]  [&nbsp;[dblp](https://dblp.org/pid/198/1884.html)&nbsp;]\\
<small>* Shan-Yuan is my first name</small>

## Publications

<div class="project-list">
  <ul>
    {% assign pub_count = 0 %}
    {% for project in site.projects reversed %}

    {% capture project_year %}{{project.date | date: "%Y"}}{% endcapture %}
    {% capture project_published %}{{project.published}}{% endcapture %}
    {% capture project_category %}{{project.category}}{% endcapture %}

    {% if project_published != 'false' %}
    {% if project_category == 'research' %}
      {% assign pub_count = pub_count | plus: 1 %}
      <li{% if pub_count > 6 %} class="pub-extra" style="display: none;"{% endif %}>

          <div class="project-col-wrapper">
              <div class="project-col project-col-1">
                  {% if project.paper %}
                  <a href="{{ project.paper }}" title="read PDF...">
                  {% endif %} 
                  <img src="{{ project.thumbnail }}" alt="{{ project.title }}"/>
                  {% if project.paper %}
                  </a>
                  {% endif %} 
              </div>
              <div class="project-col project-col-2">
                  <span class="project-title">{{ project.title }}</span>
                  {% if project.description %}
                  <div class="project-description">{{ project.description }}</div>
                  {% endif %}
                  {% if project.author %}
                  <div class="project-author">{{ project.author }}</div>
                  {% endif %}
                  {% if project.publication %}
                  <div class="project-publication">{{ project.publication }}</div>
                  {% endif %}            
                  
                  {% if project.award %}
                  <div class="project-award"><b>{{ project.award }}</b></div>
                  {% endif %}
                  {% if project.funding %}
                  <div class="project-funding"><b>🌱 Funding: {{ project.funding }}</b></div>
                  {% endif %}
                  
                  <div class="project-link">
                  {% if project.paper %}
                  [
                  <a href="{{ project.paper }}">Paper (PDF)</a>
                  {% endif %}
                  {% if project.doi %}
                  <a href="{{ project.doi }}">(DOI)</a>
                  {% endif %}
                  {% if project.paper %}
                  ]
                  {% endif %}
                  {% if project.video %}
                  [
                  <a href="{{ project.video }}">Video (YouTube)</a>
                  {% endif %}
                  {% if project.video_download %}
                  <a href="{{ project.video_download }}">(MP4)</a>
                  {% endif %}
                  {% if project.video %}
                  ]
                  {% endif %}
                  {% if project.permalink %}
                  [
                  <a href="{{ project.url | prepend: site.baseurl }}">Project page</a>
                  ]
                  {% endif %}
                  {% if project.website %}
                  [
                  <a href="{{ project.website }}">Project page</a>
                  ]
                  {% endif %}
                  </div>

              </div>
          </div>

      </li>
    {% endif %}
     {% endif %}
    {% endfor %}
  </ul>
  {% if pub_count > 6 %}
  <p><a href="#" id="pub-toggle">> More publications...</a></p>
  <script>
    document.getElementById('pub-toggle').addEventListener('click', function (e) {
      e.preventDefault();
      var extras = document.querySelectorAll('.pub-extra');
      var show = this.textContent === '> More publications...';
      for (var k = 0; k < extras.length; k++) extras[k].style.display = show ? '' : 'none';
      this.textContent = show ? '> Fewer publications...' : '> More publications...';
    });
  </script>
  {% endif %}
</div>

## Demos

<div class="project-list">
  <ul>
    {% for project in site.projects reversed %}

    {% capture project_year %}{{project.date | date: "%Y"}}{% endcapture %}
    {% capture project_published %}{{project.published}}{% endcapture %}
    {% capture project_category %}{{project.category}}{% endcapture %}

    {% if project_published != 'false' %}
    {% if project_category == 'demo' %}
      <li>

          <div class="project-col-wrapper">
              <div class="project-col project-col-1">
                  {% if project.paper %}
                  <a href="{{ project.paper }}" title="read PDF...">
                  {% endif %} 
                  <img src="{{ project.thumbnail }}" alt="{{ project.title }}"/>
                  {% if project.paper %}
                  </a>
                  {% endif %} 
              </div>
              <div class="project-col project-col-2">
                  <span class="project-title">{{ project.title }}</span>
                  {% if project.description %}
                  <div class="project-description">{{ project.description }}</div>
                  {% endif %}
                  {% if project.author %}
                  <div class="project-author">{{ project.author }}</div>
                  {% endif %}
                  {% if project.publication %}
                  <div class="project-publication">{{ project.publication }}</div>
                  {% endif %}            
                  
                  {% if project.award %}
                  <div class="project-award"><b>{{ project.award }}</b></div>
                  {% endif %}
                  
                  <div class="project-link">
                  {% if project.paper %}
                  [
                  <a href="{{ project.paper }}">Paper (PDF)</a>
                  {% endif %}
                  {% if project.doi %}
                  <a href="{{ project.doi }}">(DOI)</a>
                  {% endif %}
                  {% if project.paper %}
                  ]
                  {% endif %}
                  {% if project.video %}
                  [
                  <a href="{{ project.video }}">Video (YouTube)</a>
                  {% endif %}
                  {% if project.video_download %}
                  <a href="{{ project.video_download }}">(MP4)</a>
                  {% endif %}
                  {% if project.video %}
                  ]
                  {% endif %}
                  {% if project.permalink %}
                  [
                  <a href="{{ project.url | prepend: site.baseurl }}">Project page</a>
                  ]
                  {% endif %}
                  {% if project.website %}
                  [
                  <a href="{{ project.website }}">Project page</a>
                  ]
                  {% endif %}
                  </div>

              </div>
          </div>

      </li>
    {% endif %}
     {% endif %}
    {% endfor %}
  </ul>
</div>

<h2 id="workshop">Workshop</h2>

<div class="project-list">
  <ul>
    {% for project in site.projects reversed %}

    {% capture project_year %}{{project.date | date: "%Y"}}{% endcapture %}
    {% capture project_published %}{{project.published}}{% endcapture %}
    {% capture project_category %}{{project.category}}{% endcapture %}

    {% if project_published != 'false' %}
    {% if project_category == 'workshop' %}
      <li>

          <div class="project-col-wrapper">
              <div class="project-col project-col-1">
                  {% if project.paper %}
                  <a href="{{ project.paper }}" title="read PDF...">
                  {% endif %} 
                  <img src="{{ project.thumbnail }}" alt="{{ project.title }}"/>
                  {% if project.paper %}
                  </a>
                  {% endif %} 
              </div>
              <div class="project-col project-col-2">
                  <span class="project-title">{{ project.title }}</span>
                  {% if project.description %}
                  <div class="project-description">{{ project.description }}</div>
                  {% endif %}
                  {% if project.author %}
                  <div class="project-author">{{ project.author }}</div>
                  {% endif %}
                  {% if project.publication %}
                  <div class="project-publication">{{ project.publication }}</div>
                  {% endif %}            
                  
                  {% if project.award %}
                  <div class="project-award"><b>{{ project.award }}</b></div>
                  {% endif %}
                  
                  <div class="project-link">
                  {% if project.paper %}
                  [
                  <a href="{{ project.paper }}">Paper (PDF)</a>
                  {% endif %}
                  {% if project.doi %}
                  <a href="{{ project.doi }}">(DOI)</a>
                  {% endif %}
                  {% if project.paper %}
                  ]
                  {% endif %}
                  {% if project.video %}
                  [
                  <a href="{{ project.video }}">Video (YouTube)</a>
                  {% endif %}
                  {% if project.video_download %}
                  <a href="{{ project.video_download }}">(MP4)</a>
                  {% endif %}
                  {% if project.video %}
                  ]
                  {% endif %}
                  {% if project.permalink %}
                  [
                  <a href="{{ project.url | prepend: site.baseurl }}">Project page</a>
                  ]
                  {% endif %}
                  {% if project.website %}
                  [
                  <a href="{{ project.website }}">Project page</a>
                  ]
                  {% endif %}
                  </div>

              </div>
          </div>

      </li>
    {% endif %}
     {% endif %}
    {% endfor %}
  </ul>
</div>

<h2 id="thesis">PhD thesis</h2>

<div class="project-list">
  <ul>
    {% for project in site.projects reversed %}

    {% capture project_year %}{{project.date | date: "%Y"}}{% endcapture %}
    {% capture project_published %}{{project.published}}{% endcapture %}
    {% capture project_category %}{{project.category}}{% endcapture %}
    {% capture project_subcategory %}{{project.subcategory}}{% endcapture %}

    {% if project_category == 'defense' and project_subcategory == 'first-author' and project_published != 'false' %}
      <li>

          <div class="project-col-wrapper">
              <div class="project-col project-col-1">
                  {% if project.video %}
                  <a href="{{ project.video }}" title="watch defense...">
                  {% endif %} 
                  <img src="{{ project.thumbnail }}" alt="{{ project.title }}"/>
                  {% if project.video %}
                  </a>
                  {% endif %} 
              </div>
              <div class="project-col project-col-2">
                  <span class="project-title">{{ project.title }}</span>
                  {% if project.description %}
                  <div class="project-description">{{ project.description }}</div>
                  {% endif %}
                  {% if project.author %}
                  <div class="project-author">{{ project.author }}</div>
                  {% endif %}
                  {% if project.publication %}
                  <div class="project-publication">{{ project.publication }}</div>
                  {% endif %}
                  {% if project.award %}
                  <div class="project-award"><b>{{ project.award }}</b></div>
                  {% endif %}
                  <div class="project-link">
                  {% if project.paper %}
                  [
                  <a href="{{ project.paper }}">Dissertation (PDF)</a>
                  {% endif %}
                  {% if project.doi %}
                  <a href="{{ project.doi }}">(DOI)</a>
                  {% endif %}
                  {% if project.paper %}
                  ]
                  {% endif %}
                  {% if project.video %}
                  [
                  <a href="{{ project.video }}">Defense recording</a>
                  {% endif %}
                  {% if project.video_download %}
                  <a href="{{ project.video_download }}">(MP4)</a>
                  {% endif %}
                  {% if project.video %}
                  ]
                  {% endif %}
                  {% if project.permalink %}
                  [
                  <a href="{{ project.url | prepend: site.baseurl }}">More info</a>
                  ]
                  {% endif %}
                  {% if project.website %}
                  [
                  <a href="{{ project.website }}">Project website</a>
                  ]
                  {% endif %}
                  </div>
              </div>
          </div>

      </li>
    {% endif %}
    {% endfor %}
  </ul>
</div>

## Teaching

<div class="project-list">
  <ul>
    <li>
      <div class="project-col-wrapper">
        <div class="project-col project-col-1">
          <a href="https://lab.tengshanyuan.info/class/making-devices"><img src="/assets/teaching/making-devices.jpg" alt="A student's copper-taped robot from the final project"/></a>
        </div>
        <div class="project-col project-col-2">
          <span class="project-title">CSIE5647: Making and Inventing Interactive Devices</span>
          <div class="project-publication">Fall semester (undergrad elective, English), National Taiwan University</div>
          <div class="project-link">
            [ <a href="https://lab.tengshanyuan.info/class/making-devices">Class page</a> ]
          </div>
        </div>
      </div>
    </li>
    <li>
      <div class="project-col-wrapper">
        <div class="project-col project-col-1">
          <a href="https://lab.tengshanyuan.info/class/multimodal-HCI"><img src="/assets/teaching/multimodal-HCI.jpg" alt="A clear acrylic robotic arm demo at the class mini expo"/></a>
        </div>
        <div class="project-col project-col-2">
          <span class="project-title">CSIE7641: Multimodal Human-Computer Interaction</span>
          <div class="project-publication">Spring semester (graduate elective, English), National Taiwan University</div>
          <div class="project-link">
            [ <a href="https://lab.tengshanyuan.info/class/multimodal-HCI">Class page</a> ]
          </div>
        </div>
      </div>
    </li>
  </ul>
</div>

{% include footer.html %}
