---
layout: default
title: Home
---

<section class="home-banner">

    <div class="home-banner-label">
        TRUSTWORTHY CYBER FUTURES LAB
    </div>

    <h1>
        Building a Secure and Trustworthy Digital Future
    </h1>

    <p>
        Advancing cybersecurity, digital forensics,
        and trustworthy artificial intelligence through
        innovative research, education, and collaboration.
    </p>

</section>


<section class="about-lab">

    <h2>About Our Lab</h2>

    <p>
        The <strong>Trustworthy Cyber Futures Lab (TruCyF Lab)</strong>
        is a research laboratory at the Department of Computer Science,
        MacEwan University, Edmonton, Canada.
        Our research focuses on addressing emerging cybersecurity
        challenges and developing innovative solutions for secure,
        resilient, and trustworthy digital systems.
    </p>

    <p>
        Our research brings together cybersecurity, digital forensics,
        artificial intelligence, and data-driven analytics to investigate
        cyber threats, protect critical infrastructure, and enhance
        the reliability of intelligent systems.
    </p>

    <div class="lab-mission">

        <h3>Our Mission</h3>

        <p>
            To advance cybersecurity research, develop practical and
            trustworthy technological solutions, and train the next
            generation of cybersecurity researchers and professionals
            through research, education, and collaboration with
            academic, industry, and government partners.
        </p>

    </div>

</section>


<section class="home-research">

    <h2>Research Areas</h2>

    <p class="research-intro">
        Our research addresses emerging cybersecurity challenges
        through four interconnected research pillars.
    </p>

    <div class="research-grid">

        <!-- Research Pillar 1 -->
        <div class="research-card">

            <div class="research-icon">
                <i data-lucide="bitcoin"></i>
            </div>

            <h3>Cryptocurrency Forensics and Blockchain Profiling</h3>

            <p>
                Cryptocurrency forensics, blockchain transaction analysis,
                behavioral profiling, illicit financial activity detection,
                and data-driven investigation of cryptocurrency-related cybercrime.
            </p>

            <a href="{{ '/research/#blockchain' | relative_url }}"
               class="research-link">
                Learn more &rarr;
            </a>

        </div>


        <!-- Research Pillar 2 -->
        <div class="research-card">

            <div class="research-icon">
                <i data-lucide="factory"></i>
            </div>

            <h3>Industrial and Critical Infrastructure Security</h3>

            <p>
                ICS/SCADA security, Industrial IoT, ransomware
                analysis, malware reverse engineering, and
                memory forensics.
            </p>

            <a href="{{ '/research/#industrial-security' | relative_url }}"
               class="research-link">
                Learn more &rarr;
            </a>

        </div>


        <!-- Research Pillar 3 -->
        <div class="research-card">

            <div class="research-icon">
                <i data-lucide="brain-circuit"></i>
            </div>

            <h3>Trustworthy AI and Public Safety</h3>

            <p>
                Explainable artificial intelligence, evidence
                reliability assessment, human-AI collaboration,
                and intelligent decision-support systems.
            </p>

            <a href="{{ '/research/#trustworthy-ai' | relative_url }}"
               class="research-link">
                Learn more &rarr;
            </a>

        </div>


        <!-- Research Pillar 4 -->
        <div class="research-card">

            <div class="research-icon">
                <i data-lucide="shield-check"></i>
            </div>

            <h3>Network Security and Privacy</h3>

            <p>
                DNS-based behavioral profiling, malicious web
                activity detection, network traffic analysis,
                and cybersecurity risk assessment.
            </p>

            <a href="{{ '/research/#network-security' | relative_url }}"
               class="research-link">
                Learn more &rarr;
            </a>

        </div>

    </div>

</section>



<section class="latest-news">

    <h2>Latest News and Achievements</h2>

    <div class="news-list">

        {% assign sorted_news = site.data.news | sort: "date" | reverse %}

        {% for item in sorted_news limit:5 %}

        <article class="news-card">

            <div class="news-icon">
                <i data-lucide="{{ item.icon }}"></i>
            </div>

            <div class="news-content">

                <div class="news-meta">

                    <span class="news-date">

                        {% if item.date_label %}
                            {{ item.date_label }}
                        {% else %}
                            {{ item.date | date: "%B %d, %Y" }}
                        {% endif %}

                    </span>

                    <span class="news-category">
                        {{ item.category }}
                    </span>

                </div>


                <!-- Publication or News Title -->

                <h3>{{ item.title }}</h3>


                <!-- List of Authors -->

                {% if item.authors %}

                <div class="news-authors">
                    {{ item.authors }}
                </div>

                {% endif %}


                <!-- Journal or Conference Name -->

                {% if item.venue %}

                <div class="news-venue">
                    {{ item.venue }}
                </div>

                {% endif %}


                <!-- Bibliographic Information -->

                {% if item.details %}

                <div class="news-details">
                    {{ item.details }}
                </div>

                {% endif %}


                <!-- Description -->

                <p>{{ item.description }}</p>


                <!-- Publication Link -->

                {% if item.url %}

                <a href="{{ item.url }}"
                   class="news-publication-link"
                   target="_blank"
                   rel="noopener noreferrer">

                    View Publication &rarr;

                </a>

                {% endif %}

            </div>

        </article>

        {% endfor %}

    </div>

    <div class="all-news-link">

        <a href="{{ '/news/' | relative_url }}"
           class="button">

            View All News and Achievements

        </a>

    </div>

</section>
