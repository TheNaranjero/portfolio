# RepuSense: Crisis Reputation Radar
 
A full-stack web application (hackathon prototype, runs locally) that finds local businesses with online reputation problems and turns them into qualified sales leads, with a personalized first-contact email for each one.
 
**No Country 2026 · Cohort S10-26 · Team 23**
 
<img src="cover.png" alt="RepuSense cover" width="50%">

**See the app in action:** [Demo video](https://youtu.be/BfxC47cSe7w)
 
**Download the code:** [GitHub](https://github.com/TheNaranjero/RepuSense)
 

 
## The project in 30 seconds
 
RepuSense scrapes business listings and customer reviews and filters them by user-defined criteria. It then uses Gemini to analyze the reviews and classify each business's main problems into a set of predefined categories (price, delays, customer service, after-sales support, and so on), and drafts an outreach email for every lead.
 
**Stack:** Python (scraping) · NestJS + Prisma + PostgreSQL (backend) · React + Vite (frontend) · Google Gemini (AI)
 
This was a team project. This README focuses on **the parts I built and led**.
 
---
 
## My contributions
 
| Area | What I did |
| --- | --- |
| **Quality assurance** | Performed QA on all the scraping code of the project |
| **Issue classification (LLM)** | Wrote the code that calls Gemini to classify each business's problems into a set of predefined categories, processed in batches to reduce token usage |
| **Outreach emails (LLM)** | Wrote the code that calls Gemini to draft a personalized email for each detected lead, also batched to optimize token consumption |
| **Team leadership** | Organized the team and supported teammates across the project, despite different time zones, countries, and schedules (most participants also had full-time jobs outside the hackathon) |
 
I also worked on two pieces that were not part of the final version:
 
| Area | What I did |
| --- | --- |
| **Scraping** | Built an independent, fully functional scraping pipeline, developed in parallel to the one used by the app |
| **KPI dashboard** | Built the charts and designed the KPIs for the lead search. Due to time constraints it did not make it into the final build |
 
---
 
### QA of the scraping code
 
This was my first time doing QA. I took it seriously: I downloaded each new version of the code, tested it, and read it. My main contribution was noticing that many filters applied after scraping all the leads could be applied earlier, reducing the number of web pages visited. More than 90% of the leads did not pass the filters, so this change cut the number of pages visited by up to roughly 90%.
 
### Batched issue classification with Gemini
 
Each business's reviews are classified into a fixed list of problem categories, so results are consistent and comparable across businesses. Instead of one API call per business, requests are grouped in batches, which cuts the number of tokens spent on repeated instructions.
 
```text
Reviews of 20 businesses  ──►  one batched prompt  ──►  structured category per business
```
 
Using AI to read, analyze, and classify text was new to me, and as a statistician I was cautious. I first tried a word-frequency approach and a TF-IDF matrix approach, and both reached only about 80% accuracy. Unless we could build a massive dataset (my own large search only produced 1,500 leads), the LLM approach was the better option. To validate it, I manually reviewed a random sample of 50 classifications made by the LLM, and all 50 were correct.
 
<img src="reviews_problems.png" alt="Classified issues" width="50%">

#### How were the categories designed?
 
A search of 100 different business types in 5 of the most populated cities in Latin America produced the initial dataset: 1,500 leads with 5 reviews each.
 
An LLM classified these reviews into categories and subcategories. Those results were then given back to the LLM as input and the analysis was run again. Categories were merged or split, and the subcategories were used as a reference for what each category contained. This process was repeated until the analyst (me) obtained a stable and satisfactory list. Finally, an "other" category was added to catch anything that did not align with the definition of any other category.
 
| Category | Label used in the app | What it covers |
| --- | --- | --- |
| Customer service | atención al cliente | Staff treatment and contact channels |
| Quality | calidad | The product or service received is deficient |
| Pricing and charges | precios y cobros | What is charged is excessive or incorrect |
| Delays | demoras | The service or product arrives late or after an excessive wait |
| Refunds and payments | reembolsos y pagos | The business must return or pay money and does not, or does so late |
| Facilities | instalaciones | Condition, comfort, and equipment of the premises |
| Availability | disponibilidad | The customer cannot access the service or product |
| Cleanliness | limpieza | Hygiene of the premises, the staff, or the service delivered |
| Misleading advertising | publicidad engañosa | What was advertised does not match reality |
| After-sales support | postventa | Problems resolving the product or service after purchase |
| Negligence | negligencia | Errors or carelessness causing serious harm to the health or integrity of people or pets |
| Safety and security | seguridad | Theft, crime, and physical risks to people or their belongings |
| Other | otros | Problems that do not reasonably fit any of the above |
 
### Personalized emails, also batched
 
For every detected lead, Gemini drafts a first-contact email that mentions the business's actual problems. Sender, company, offer, call to action, tone, and signature are configurable through environment variables. Batching is applied here too.
 
<img src="email.png" alt="Generated email" width="30%">

### Team organization
 
I coordinated the team's work and supported teammates across the project. This was challenging because of the different time zones and countries of the participants (up to 4 hours of difference). Although my specialty is data and statistics, I learned the basics of quality control, LLMs, web scraping, Docker, database administration, and back-end development so I could understand the timing and needs of each part of the project.
 
I designed a Trello board to visualize all tasks and our progress, divided by field. I also made sure that every major task or deliverable for each meeting had an owner, while general and minor tasks were open for anyone to take.
 
<img src="trello.png" alt="Trello board" width="50%">

### Parallel scraping pipeline
 
Since nobody on the team had much scraping experience, rather than building a single common version, each of us built our own and then we compared and merged the results. For me it was a learning experience: it gave me the knowledge to read and understand my teammate's code and to spot an optimization opportunity (filters applied after scraping instead of before), which we then fixed.
 
The scraper accessing Google Maps and searching for "Bike repair shops" in the city of San Pedro, Argentina:
 
<img src="webscrapper.png" alt="Scraper running" width="50%">

### KPI dashboard (ready, not merged)
 
I proposed several charts to simplify the search results. They are listed here from left to right as they appear in the dashboard:
 
**Number of reviews.** Horizontal bar chart. The more reviews a business has, the better the lead.
 
<img src="reviews.png" alt="Number of reviews" width="30%">

**Rating.** Histogram of average ratings. By default, the search looks for ratings between 1.5 and 3.5.
 
<img src="rating.png" alt="Rating histogram" width="30%">

**Percentage of negative reviews.** Histogram of the share of reviews with 1 or 2 stars out of 5.
 
<img src="negative_reviews.png" alt="Negative reviews histogram" width="30%">

**Months since the last review.** Horizontal bar chart. The more recent the last review, the more up-to-date the information.
 
<img src="months_since_last_review.png" alt="Months since last review" width="30%">

**Contact channel.** Horizontal bar chart (email, phone, or social media). The project focuses on contacting by email, but other channels can be used.
 
<img src="contact.png" alt="Contact channel" width="30%">

**Leads by country.** Map of the Americas, with countries colored according to the number of leads found.
 
<img src="country.png" alt="Leads by country" width="30%">

**Most frequent words.** Word cloud of the most frequent words in the reviews.
 
<img src="wordcloud.png" alt="Word cloud" width="30%">

---
 
## Skills used
 
`Python` · `Web scraping` · `LLM integration (Gemini)` · `Prompt design` · `Batch processing` · `Token optimization` · `Statistical modeling` · `NLP baselines (word frequency, TF-IDF)` · `QA / testing` · `Data dashboards` · `Project management (Trello)` · `Docker` · `Team leadership`
 
