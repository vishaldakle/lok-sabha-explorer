Lok Sabha Explorer
Open the dashboard · Find your MP in 2025 · Data notes

Which ministries received the most questions? How often did MPs ask questions together? Lok Sabha Explorer lets you explore 1,50,629 distinct questions recorded from 21 July 2015 to 2 April 2026.
Try it
1. In National overview, choose a year to see individual and joint questions, ministries and topic tags. The first and last years have partial coverage.
2. In Find your MP, type a constituency such as Baramati or a surname such as Sule. This section covers 458 MP IDs in 2025 and stays on 2025 when you change the national year.
3. Select a record and open View question IDs and dates to check each entry and its ministry.
Why the totals differ
In 2025, the archive contains 14,997 distinct questions. Add up the entries across all MP profiles and you get 24,592. A question with three MPs appears once in the national count and once in each of their three profiles.

Coverage	Individual	Joint	Distinct questions
2025	11,751	3,246	14,997
Full archive period	1,09,267	41,362	1,50,629
Method and limits
- I filtered the annotations to Lok Sabha records, checked question IDs for duplicates and split the MP IDs on joint questions. I matched members to constituencies using both MP ID and Lok Sabha term.
- A constituency identifies an MP’s seat. The question may concern a different place. Some identities or seat matches may be incomplete, and MPs with no recorded questions are absent from the search.
- Ministry names are standardised. Topic tags use keyword matches, can overlap and may miss relevant questions.
- The dashboard shows metadata. To verify wording or a government response, look up the question in the source archive. An unavailable answer in the archive does not establish that the government failed to reply.
- Question counts describe one part of parliamentary activity. They cannot establish who drafted a joint question or whether an issue was resolved.
Run locally
Download and extract the repository, then open index.html with data.js in the same folder. No build step, API key or database is required.

The dashboard uses HTML, CSS and JavaScript. I prepared the data with Python and pandas. The repository contains the precomputed snapshot in data.js, the interface in index.html and the share graphic in social.png.
Data credits
- Piyush Zaware (2026), Parliamentary questions: MP identities, ministry mapping and scheme tags, v1.0.0, CC BY 4.0. This project filters, aggregates and visualises the Lok Sabha records.
- Sammit Jain / OpenSansad, Lok Sabha questions and answers, sourced from Sansad, CC BY 4.0.
- The annotation release also credits anudit’s Rajya Sabha archive. This dashboard excludes Rajya Sabha records.
Built by Vishal Dakle. Found a mismatch? Open an issue with the question ID, date and supporting source..
