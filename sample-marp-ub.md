---
marp: true
backgroundImage: url('template/background.png')
paginate: false
style: |
  * {
    font-family: Arial, sans-serif;
    color: black;
  }

  h1, h2, h3 {
    font-family: 'Arial Black', Gadget, sans-serif;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: black;
  }

  div.title {
    font-family: 'Arial Black', Gadget, sans-serif;
    font-size: 1.2em;
    color: black;
    text-align: right;
    margin-top: 1em;
  }

  div.mk {
    font-size: 1em;
    color: black;
    text-align: right;
    margin-top: em;
  }

  div.subtitle {
    font-family: 'Arial Black', Gadget, sans-serif;
    font-size: 1em;
    color: black;
    text-align: right;
    margin-top: 1em;
  }

  div.kode {
    font-size: 1em;
    color: black;
    text-align: right;
    margin-top: 0.5em;
  }

  div.subbab {
    font-size: 2em;
    color: black;
    text-align: left;
    margin-left: 1.5em;
  }

  li.item1 {
    margin-left: 18em;
    color: black;
  }

  .slide-with-image {
    display: flex;
    align-items: center;
    gap: 2em;
  }

  .slide-content {
    flex: 1;
    max-width: 60%;
  }

  .slide-image {
    flex: 0 0 35%;
    text-align: center;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .slide-image img {
    max-width: 100%;
    height: auto;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }
---

<!-- _backgroundImage: url(template/cover.png) -->
<!-- _backgroundSize: cover -->

## <div class="subtitle">Information Retrieval <br> and Text Mining</div>  
# <div class="title">Data Collection <br> & Sources
</div>

<div class="kode">Rizal Setya Perdana, S.Kom., M.Kom., Ph.D.</div>

---
<!-- Slide 1 -->
<div class="slide-with-image">
<div class="slide-content">

# Why is Data Collection Critical?

- Text mining success depends on **quality** and **relevance** of data
- Poor data collection leads to:
  - Biased results
  - Incomplete insights
  - Failed model performance
- **Garbage in, garbage out** principle applies strongly to text data

</div>

<div class="slide-image">

![Data Quality](assets/garbage-in-garbage-out.png)

</div>
</div>

---

<!-- Slide 2 -->
# Data Collection in Text Mining Pipeline

Text mining follows this sequence:
1. **Data Collection** ← We are here
2. Text Preprocessing
3. Feature Extraction
4. Modeling / Analysis
5. Evaluation & Visualization

Data collection is the **foundation** that supports all subsequent steps.

---

<!-- Slide 3 -->
# Types of Text Data Sources

**Primary Sources:**
- Direct collection from original creators
- Social media posts, surveys, interviews

**Secondary Sources:**
- Existing datasets, published documents
- News articles, research papers, books

**Tertiary Sources:**
- Aggregated or processed data
- Review compilations, meta-analyses

---

<!-- Slide 4 -->
<div class="slide-with-image">
<div class="slide-content">

# Social Media as Data Source

**Platforms:**
- Twitter/X → Real-time opinions, trending topics
- Facebook → Personal posts, discussions
- Instagram → Visual content with captions
- LinkedIn → Professional, industry insights
- Reddit → Forum discussions, niche communities

</div>
<div class="slide-image">

![Data Quality](assets/background-social-media-3.png)

</div>
</div>

---
<!-- Slide 4 -->
# Social Media as Data Source
**Characteristics:**
- High volume, real-time
- Informal language, slang, emojis
- Rich in sentiment and emotion

---

<!-- Slide 5 -->
# Web Content Sources

**News Websites:**
- Breaking news, current events
- Structured articles with headlines, body text

**Blogs & Forums:**
- Personal opinions and experiences
- Community-generated content

**E-commerce Platforms:**
- Product reviews and ratings
- Customer feedback and complaints

---

<!-- Slide 8 -->
# Data Formats & Structures (1 of 2)

**Plain Text:**
- Simple .txt files
- Easy to process, minimal structure

**Structured Formats:**
- JSON → Key-value pairs, nested data
- XML → Hierarchical markup
- CSV → Tabular text data

---

<!-- Slide 8 -->
# Data Formats & Structures (2 of 2)

**Rich Formats:**
- HTML → Web pages with markup
- PDF → Formatted documents
- DOC/DOCX → Word processing documents

---

<!-- Slide 9 -->
<div class="slide-with-image">
<div class="slide-content">

# Web Scraping Fundamentals

**What is Web Scraping?**
- Automated extraction of data from websites
- Uses HTTP requests to fetch web pages
- Parses HTML to extract relevant text

**Common Tools:**
- Beautiful Soup (Python)
- Scrapy (Python framework)
- Selenium (Browser automation)

</div>
<div class="slide-image">

![Data Quality](assets/web-scraping-tools.png)

</div>
</div>

---

<!-- Slide 10 -->
# API-Based Data Collection

**Application Programming Interfaces (APIs):**
- Structured way to access platform data
- Official channels provided by platforms
- More reliable than scraping

**Popular Text APIs:**
- Twitter/X API → Tweets and user data
- Reddit API → Posts and comments
- News APIs → Article content
- Google Custom Search API → Web search results

---

<!-- Slide 11 -->
# Data Quality Considerations

**Volume:**
- Sufficient data for reliable analysis
- Balance between quantity and quality

**Variety:**
- Diverse sources prevent bias
- Multiple perspectives and contexts

---

<!-- Slide 11 -->
# Data Quality Considerations

**Veracity:**
- Accuracy and trustworthiness
- Source credibility assessment

**Velocity:**
- Timeliness of data collection
- Real-time vs. historical data needs
---

<!-- Slide 12 -->
# Ethical & Legal Considerations

**Privacy Concerns:**
- Personal information protection
- User consent and anonymization
- GDPR and data protection laws

**Copyright Issues:**
- Intellectual property rights
- Fair use guidelines
- Attribution requirements

---

<!-- Slide 13 -->
# Common Data Collection Challenges

**Technical Challenges:**
- Dynamic content loading (JavaScript)
- Anti-scraping measures (CAPTCHAs)
- Rate limiting and IP blocking

**Data Quality Issues:**
- Spam and irrelevant content
- Duplicate data
- Missing or incomplete information

---

<!-- Slide 14 -->
# Best Practices for Data Collection

**Planning Phase:**
- Define clear objectives and requirements
- Identify appropriate sources
- Consider legal and ethical implications

**Implementation:**
- Use respectful scraping practices
- Implement error handling and retries
- Document data collection methodology

---

<!-- Slide 15 -->
# Summary

**Key Takeaways:**
- Data collection is the foundation of successful text mining
- Multiple sources provide richer, less biased datasets
- Technical, ethical, and legal considerations are crucial
- Quality matters more than quantity


Remember: **Good data collection strategy determines 80% of your project's success**

---