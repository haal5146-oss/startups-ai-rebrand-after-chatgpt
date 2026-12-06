# Did Startups Rebrand as "AI" Companies After ChatGPT?

Haziq Ali · INFO 4617 Final Project Report

## 1. Question and audience

ChatGPT came out on November 30, 2022. Within a year it felt like every software company was calling itself an AI company. That feeling is easy to repeat and hard to check, because a company's homepage today doesn't show what it said three years ago. This project checks it with archived homepages.

**The question:** how many of the 2021 Forbes Cloud 100 startups added "AI" to their homepages between 2019 and 2025, and did that shift start before or after ChatGPT's public release?

I picked the 2021 Forbes Cloud 100 on purpose. It is a list of 100 private, venture backed cloud software companies, published in August 2021, more than a year before ChatGPT. So these companies weren't chosen for having anything to do with AI. The list includes payment companies (Stripe, Checkout.com), design tools (Canva), HR software (Gusto, Culture Amp), and a handful that already sold AI or data products (DataRobot, Databricks, Scale AI). If the list had been picked in 2024, it would be full of AI companies, and the answer would be built into the sample.

**Who would care:**

- **Founders and investors**, who are deciding how to pitch a company and want to know whether "AI" on the homepage has become something everyone expects.
- **Tech reporters**, who keep writing that "everyone rebranded as AI" and could use actual counts instead of anecdotes.
- **Regulators and lawyers** watching for "AI washing," which is when a company overstates how much it uses AI. The SEC brought its first AI washing cases in 2024, so this is a live issue.
- **Researchers who study hype**, since this is a clean case of one event and an industry's language changing after it.

**What I expected going in:** almost no homepages mentioning AI before late 2022, most mentioning it by the end of 2024, and the biggest jump in the two or three quarters right after ChatGPT. In the proposal I also wrote down what would surprise me: a big share already saying "AI" in 2019 to 2021, a rise that didn't show up until 2024 or later, or companies adding AI and then taking it back off. Two of those three turned out to be at least partly true.

## 2. Data

**The company list.** The 2021 Forbes Cloud 100 came from Forbes' own list data (`forbesapi/org/cloud100/2021`) as the Wayback Machine archived it on August 10, 2021. Using the archived copy means the list is exactly what Forbes published then, not a later edited version. Forbes gave a website for 52 of the 100 companies. I looked up the other 48 by hand, checked each one against the archive, and marked them as `added` in `data/companies.csv`.

**The homepages.** The Internet Archive's Wayback Machine has saved copies of most websites going back decades. Its CDX Server API lists every capture of a page with its date and HTTP status. For each company and each quarter from Q1 2019 to Q4 2025, I picked the first capture with status 200 (or the first redirect, if there was no 200) and downloaded its raw HTML through the archive's `id_` address, which returns the page as it was saved, without the archive's toolbar added.

**How much.** 100 companies × 28 quarters = 2,800 company-quarters. 2,683 of them had a capture. The other 117 didn't, mostly because the Internet Archive refuses requests for three of the sites (Toast, Klaviyo and Miro return status 403) and blocks Loom's later domain too. Of the 2,683 captures:

| Status | Pages | Meaning |
|---|---:|---|
| `ok` | 2,586 | Downloaded and parsed |
| `thin_text` | 64 | Under 200 characters of visible text, usually a page built with JavaScript |
| `fetch_failed` | 32 | The archive couldn't return it |
| `error_page` | 1 | The archive saved an error message instead of the homepage |

Only the 2,586 `ok` pages are counted. Each quarter has between 89 and 95 of them. Toast, Klaviyo, Miro and Loom have no usable page at all, so the company-level results cover 96 companies.

**When.** Collection started on November 8, 2026 at 19:39 UTC and finished on November 9 at 06:02 UTC, in two passes: Q4 of every year first, so I would have a yearly dataset even if the full run failed, and then the other quarters.

## 3. Methods

All the collecting is in `collect.py`, and all the cleaning and analysis is in `analysis.ipynb`, which runs top to bottom from the files `collect.py` saves.

**Cleaning.** Each page goes through BeautifulSoup. Scripts, styles and `noscript` blocks are removed, and what's left is the visible text plus the page title. If a company changed its domain (KeepTruckin's homepage now redirects to gomotive.com, for example), the archived homepage redirects, and the page it redirected to is the one parsed, so the company is followed to its new site instead of dropping out. Pages with under 200 characters of text are marked `thin_text`. This matters: Notion's homepage in 2019 was almost entirely JavaScript, and counting it as "no AI" would be wrong, because there was nothing to read either way.

**Counting AI terms.** Four terms:

- "AI" as a whole word in capital letters. Matching whole words keeps "said" from counting, and requiring capitals keeps the "ai" inside "OpenAI" or random lowercase strings from counting.
- "artificial intelligence", "machine learning" and "generative", in any case.

A homepage **mentions AI** if any of the four appears at least once. Then, for each quarter, the share of usable homepages that mention AI. This is Figure 1.

**When each company started.** For each company I found two dates. The **first mention** is the first usable capture that mentions AI at all. But a single "AI" in a footer link isn't a rebrand, so I also found the **for good** date, the first capture after which every later capture mentions AI too. Each date is sorted into one of four groups: already mentioning AI in the company's first usable capture, started before ChatGPT, started after ChatGPT, or never. I also flagged companies that mentioned AI and later stopped, since that was one of the surprises the proposal named.

**Robustness check.** The number of usable homepages moves between 89 and 95 per quarter. If, say, AI companies happened to have more captures in later years, the share could rise without anyone changing anything. So I reran the share using only the 65 companies with a usable homepage in all 28 quarters.

**Bag of words.** Using Chapter 7's bag-of-words method, I compared each company's Q4 2021 and Q4 2025 homepages. Only the 86 companies with a usable English page in both quarters are included. Two things came out of this. The first is gensim's similarity score between the two versions of each homepage, from 0 (no words in common) to 1 (the same words). The second is how many homepages used each word in each year, which shows what words came in and went out along with "AI".

## 4. Findings

### The shift came after ChatGPT, but not right away

![Line chart of the share of homepages mentioning AI by quarter, flat around 30 to 40 percent until mid-2023, then rising to 84 percent by the end of 2025, with a dashed line at ChatGPT's release](figures/ai_share_by_quarter.png)

**Figure 1.** Share of usable 2021 Forbes Cloud 100 homepages mentioning AI each quarter, 2019 to 2025. The dashed line is ChatGPT's release on November 30, 2022.

The share sat between 30% and 42% from 2019 until the middle of 2023. It was 37.8% in Q4 2022, the quarter ChatGPT came out, and still only 39.8% in Q2 2023, two quarters later. Then it jumped to 51.6% in Q3 2023 and went up every single quarter after that: 56.5% at the end of 2023, 72.8% at the end of 2024, and 84.3% by Q4 2025.

So my guess about the timing was off. I expected the jump in the two or three quarters right after ChatGPT. It came about two to three quarters later than that. One possible explanation is that a homepage redesign takes time: a company has to decide it has an AI story, build or at least announce an AI feature, and then rewrite its marketing. My data can show the delay but not the reason for it.

The robustness check gives the same shape. The 65 companies with a usable homepage in every quarter went from 41.5% in Q4 2022 to 40.0% in Q2 2023, jumped to 56.9% in Q3 2023, and ended at 80.0% in Q4 2025. So the rise is companies changing what their homepages say, not different companies showing up in the later quarters.

### A big chunk already said "AI" before ChatGPT

About 30% of homepages mentioned AI back in Q1 2019, and the share drifted up to around 40% in 2021. That was one of the things I said would surprise me, and it did.

A few of these were companies whose product was AI or data, and they mentioned it a lot: DataRobot's homepage had 30 mentions in Q4 2019, Databricks had 17, and Scale AI had 14. But many were ordinary software companies with one or two mentions, such as Stripe and Braze. One mention can be a product name, a blog link, or a line about fraud detection, so the 2019 number says AI was already part of the vocabulary, not that 30% of these companies were selling themselves as AI companies.

There was also a small dip before ChatGPT, from 41.9% in Q2 2021 to 35.2% in the first half of 2022. I didn't dig into which companies drove it, so I'm not reading anything into it beyond noting that the trend before ChatGPT was flat, not rising.

### Most companies that adopted AI for good did it after ChatGPT

![Bar chart of the number of companies that started mentioning AI for good each year: 3, 6, 2 and 2 from 2019 to 2022 before ChatGPT, then 22, 18 and 11 from 2023 to 2025 after it](figures/ai_start_year.png)

**Figure 2.** The year each company's homepage started mentioning AI in every later capture, for the 64 companies that started after their first usable capture. Gray is before ChatGPT and red is after.

Out of the 96 companies with usable pages:

| | First mention | Mentions for good |
|---|---:|---:|
| Already at first capture | 28 | 14 |
| Started before ChatGPT | 28 | 13 |
| Started after ChatGPT | 29 | 51 |
| Never | 11 | 18 |

The two columns tell different stories, which is why I used both. Going by first mention, it looks almost even: 56 companies had mentioned AI at some point before ChatGPT and 29 after. But many of those early mentions came and went. Going by the date AI stayed on the homepage for good, 51 companies started after ChatGPT against 27 before it, almost two to one. The 51 are bunched up: 22 in 2023, 18 in 2024 and 11 in 2025. The 13 that started before ChatGPT are spread thinly over four years, never more than six in one year.

So the answer to the question depends on what "added AI" means. Saying the word somewhere was common before ChatGPT. Committing to it on the homepage, quarter after quarter, mostly happened after.

### Taking it back was rare

Seven companies mentioned AI at some point and then had no mention in their last capture: Calendly, Carta, Guild Education, HashiCorp, Jushuitan (JST), MX and OwnBackup. That's 7 out of the 85 that ever mentioned it. I didn't check each one by hand, so some may be redesigns that dropped a single line rather than a decision to stop talking about AI, and Jushuitan's homepage is in Chinese, so its English count was low to begin with. Either way, it happened, but rarely, and it didn't slow the overall trend.

### The new words are AI words

![Horizontal bar chart of the ten words that gained the most homepages from 2021 to 2025, led by ai, agents and trust, and the ten that lost the most, led by twitter and covid](figures/word_changes.png)

**Figure 3.** The ten words that gained the most homepages and the ten that lost the most between Q4 2021 and Q4 2025, out of 86 companies with a usable English homepage in both.

The biggest gain in the bag of words is "ai" itself, from 28 homepages to 73. Next comes "agents", which went from 3 homepages to 38, and "agentic" went from 0 to 21. "agent" (4 to 24) is just outside the top ten. That's a second wave inside the first one: by 2025 the language had already moved past "AI-powered" to "AI agents". Other words that grew, like "workflows", "trust" and "faster", fit the same pitch of AI that does work for you, though they aren't AI words on their own.

On the other side, "machine" fell from 15 homepages to 5, which fits "machine learning" being replaced by the shorter "AI". Most of the other words that fell are dated, such as "covid" and "twitter".

Even so, the homepages didn't get rewritten from scratch. The median company's 2025 homepage has a similarity of 0.635 to its 2021 version, so most kept a good part of their wording. Guild Education changed the most (0.284) and Automattic the least (0.888). The picture is companies adding AI to an existing pitch, not throwing the old pitch out.

## 5. Limitations

- **Saying is not doing.** A homepage mentioning AI is not the same as a product using AI. Everything here measures what companies say, not what they built. That's exactly the gap the AI washing concern is about, but this data can only measure one side of it.
- **One capture per quarter.** I used the first working capture in each quarter. A homepage that changed in week two of a quarter and changed back would be missed, and the timing of each change is only known to within about three months.
- **The homepage only.** Companies can talk about AI on product pages, blogs and press releases long before it reaches the homepage. The homepage is a good measure of what a company leads with, but a late date here doesn't mean the company wasn't doing AI.
- **Simple word counts.** The four terms miss words like "copilot", "LLM" or "intelligent", and they count any mention, including "AI" in a footer link or a customer's job title in a testimonial. Requiring capital "AI" avoids most false matches but would miss an "Ai" written in an unusual way.
- **Pages the method can't read.** 64 captures were too thin to count, mostly pages built with JavaScript, such as Notion's in 2019. Two companies' homepages are in Chinese (FanRuan and Jushuitan), and the archive caught Canva's homepage in German in 2019, so English counts undercount them. They were left out of the bag of words for that reason.
- **Missing companies.** Toast, Klaviyo, Miro and Loom have no usable pages, so their results are missing. Because the share is out of usable pages only, missing pages never count as "no AI", but the companies I lost could have behaved differently from the ones I kept.
- **One list.** These are 100 well-funded cloud software companies from 2021. The results don't automatically apply to small startups, older public companies, or other industries.
- **Timing isn't cause.** The shift starts after ChatGPT, and the bag of words points straight at AI language, but this is a before-and-after comparison with no control group. Something else that happened in 2023 could explain part of it. I can say the change followed ChatGPT; I can't say ChatGPT alone caused it.

## 6. Ethics

- **Terms and robots.txt.** I collected everything from the Internet Archive, not from the companies' own sites. web.archive.org has no robots.txt (the request returns 404), and the Internet Archive's Terms of Use allow access for scholarship and research. The sites the archive refuses to serve (status 403) were respected and left out, not worked around.
- **Being polite.** Every request sends a User-Agent that identifies me and my class (`WebDataScience/1.0 (INFO 4617; haal5146@colorado.edu)`), waits 5 seconds afterward, and backs off on 429 and 5xx answers. Everything is cached to disk, so no page is requested twice.
- **Personal information.** Some homepages show customer testimonials with real people's names and photos. None of that is in the published data. The cleaned dataset only holds the company, the capture date, the page title, the language, the text length and the word counts.
- **What stays off GitHub.** The raw HTML stays on my laptop. It's the companies' copyrighted marketing pages, it's where the testimonials live, and my proposal promised not to publish it. The full cleaned file stays local too; the repository has a sample of the ten highest-ranked companies, a data dictionary, and the code to rebuild everything.

## 7. Conclusion

Did the 2021 Forbes Cloud 100 rebrand as AI companies after ChatGPT? Mostly yes, with two catches.

The first catch is that a lot of them were already saying "AI" before ChatGPT: about 30% of homepages in 2019 and around 40% in 2021. The second is that the rebrand didn't start right away. The share stayed flat for two quarters after ChatGPT and only jumped in Q3 2023. After that it went up every quarter, from under 40% to 84% by the end of 2025. Counting by when AI stayed on a homepage for good, 51 of 96 companies made the switch after ChatGPT, against 27 before. The words that came in with it are AI words, "ai", "agents" and "agentic", while most homepages kept the rest of their pitch.

For founders, this says AI on the homepage has gone from something some companies said to the default for these ones: by the end of 2025, a cloud company in this group that doesn't mention AI is in the minority. For reporters, "everyone rebranded" is close, but "most rebranded, starting about nine months after ChatGPT" is more accurate. For anyone worried about AI washing, it shows how fast the claims spread, and the next step would be to check those claims against what the products actually do, which is the part a homepage can't tell you.

## AI use

I used Claude (Anthropic) as a helper throughout this project. It helped me write and debug `collect.py` and the notebook, make the figures, and draft and edit the README and this report from my results. I chose the question, the company list and the method, ran the collection, and checked the numbers in this report against the notebook output.
