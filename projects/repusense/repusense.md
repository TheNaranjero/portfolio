# RepuSense: Crisis Reputation Radar

A hackathon prototype that finds local businesses with online reputation problems and turns them into qualified sales leads, with a personalized first-contact email for each one.

**No Country 2026 · Cohort S10-26 · Team 23**

![RepuSense cover](cover.png)

**Demo video: [Demo video](https://youtu.be/BfxC47cSe7w)**

**Github: [Github]()** <!--   LINK   --->
---

## The project in 30 seconds

RepuSense scrapes business listings and customer reviews, filter them by user-defined criterias, uses Gemini to analyze the reviews and classifies the main problems business into a ser of predefine categories (price, delays, client attention, postsale, etc), and drafts an outreach email for every lead. 

**Stack:** Python (scraping) · NestJS + Prisma + PostgreSQL (backend) · React + Vite (frontend) · Google Gemini (AI)

This was a team project. This README focuses on **the parts I built and led**.

---

## My contributions

| Area | What I did |
| --- | --- |
|**Quality assurance** | Performed QA on all the scraping code of the project |
| **Issue classification (LLM)** | Wrote the code that calls Gemini to classify each business's problems into a set of predefined categories, processed in batches to reduce token usage. Also tested agains a word frequency approach but the data set gathered was too small to gain enough accuracy. |
|**Outreach emails (LLM)** | Wrote the code that calls Gemini to draft a personalized email for each detected lead, also batched to optimize token consumption |
| **Team leadership** | Organized the team and supported teammates across the project. This was specially challenging due to difference in time zones, countries and schedules (as most participants also have full time jobs outside the hackathon) |

While not applied to the final version I also gained experience in these areas:

| Area | What I did |
| --- | --- |
|**Scraping** | Built an independent, fully functional scraping pipeline, developed in parallel to the one used by the app.  |
|**KPI dashboard** | Built a dashboard with KPIs on the lead search. It was finished and ready to integrate, but did not make it into the final build due to time constraints. |

---

### QA of the scraping code

This was a first time for me, as I took very seriously the part of downloading each new version of the code, testing it and reading it. My main contribution here was that many filters happening after scrapping all the leads could be applied earlier, reducing the number of webpages visited. This might sound small but it is safe to say that more than 90% of the leads didn't make the filters, so this suggestion was already saving us 90% of the time.

### Batched issue classification with Gemini

Each business's reviews are classified into a fixed list of problem categories, so results are consistent and comparable across businesses. Instead of one API call per business, requests are grouped in batches, which cuts the number of tokens spent on repeated instructions.

```text
Reviews of N businesses  ──►  one batched prompt  ──►  structured category per business
```

The use of AI to read, analyze and classify was new to me and as a statistician I was really prudent. But after using a wprd frequency approach and a CDF TF matrix approach for modeleing and finding a poor accuracy in my result, I decided that unless we could build a massive dataset (my own massive search only got 1500 leads) the LLM approach would be the better.

<!-- 📸 SCREENSHOT: a lead detail view with detected categories next to the original reviews. This is the most important image of the README. -->
![Classified issue](reviews_problems.png)

A search of 100 different rubros, in 5 of the most populated cities in Latin America produced the initial data set: 1500 leads with 5 reviews each.
An LLM model was used to classify them into Categories, and into subcategories. 
These were given to the LLM as inputs as the analysis was ran again. Categories were merged or divided, and subcategories were used as a reference for what each category contained. This process repeated over and over until a stable and satisfactory list (for the analyst) was obtained. 
Last, the "others" category was added.


| Categoría | Qué abarca |
|---|---|
| atención al cliente | Trato del personal y canales de contacto. |
| calidad | El producto o servicio recibido es deficiente. |
| precios y cobros | Lo que se cobra es excesivo o incorrecto. |
| demoras | El servicio o producto se recibe tarde o tras una espera excesiva. |
| reembolsos y pagos | El establecimiento debe devolver o pagar dinero y no lo hace, o lo hace tarde. |
| instalaciones | Estado, comodidad y equipamiento del local. |
| disponibilidad | El cliente no puede acceder al servicio o producto. |
| limpieza | Higiene del local, del personal o del servicio entregado. |
| publicidad engañosa | Lo anunciado no coincide con la realidad. |
| postventa | Problemas para resolver el producto o servicio después de la compra. |
| negligencia | Errores o descuido que causan daño grave a la salud o integridad de personas o mascotas. |
| seguridad | Robos, delincuencia y riesgos físicos para las personas o sus bienes. |
| otros | Problemas que no encajan razonablemente en ninguna de las anteriores. |



###  Personalized emails, also batched

For every detected lead, Gemini drafts a first-contact email that mentions the business's actual problems. Sender, company, offer, call to action, tone, and signature are configurable through environment variables. Batching is applied here too.

![email](email.png)


### Team organization

I coordinated the team's work and supported teammates across the project. This was specially challenging due to the different time zones and countries of each participants (working with up to 4 hours differences). Also, while my speciality is data and statistics, I was forced to learn about quality control, LLM, webscrapping, docker, database administration and back-end so I could understand the times and needs of each of the parts of the project.

I designed a trello to visulize all tasks and our current progress, dividing them by field. Also, I made sure that each major task or entregable for each meeting to have an owner (while some general and minor tasks would be free for anyone to take it)
![trello board](trello.png)

### Parallel scraping pipeline

I built a second scraper that worked independently from the one the app used, covering the same data. It served as a working alternative and a reference to compare against.

<!-- 📸 SCREENSHOT: your scraper running (terminal or notebook output), showing businesses/reviews being collected. -->
![Scraper running](images/screenshot-scraper.png)

> **Add here:** how many businesses/reviews it collected, and one sentence on what made it different (speed, robustness, structure).


###  KPI dashboard (ready, not merged)

I built a dashboard with KPIs on the lead search. It was complete and ready for integration, but we could not merge it before the deadline. The dashboard displa

<!-- 📸 SCREENSHOT: the dashboard, even from a local run or a separate branch. Include it with a short note that it was not part of the final build. -->
![KPI dashboard](images/dashboard.png)

---

## Skills used

`Python` · `Web scraping` · `LLM integration (Gemini)` · `Prompt design` · `Batch processing` · `Token optimization` · `QA / testing` · `Data dashboards` · `Team leadership`

