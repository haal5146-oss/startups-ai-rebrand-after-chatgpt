# Did Startups Rebrand as "AI" Companies After ChatGPT?

**Haziq Ali** · INFO 4617 Final Project

The full write-up is in [`report.md`](report.md), the proposal in [`proposal.md`](proposal.md), and all of the cleaning and analysis in [`analysis.ipynb`](analysis.ipynb).

## Summary

How many of the 2021 Forbes Cloud 100 startups added "AI" to their homepages between 2019 and 2025, and did that shift start before or after ChatGPT's public release on November 30, 2022? This project uses the Internet Archive's Wayback Machine to collect one capture per quarter of each company's homepage, then counts mentions of AI terms in the page text and title. The 2021 list came out before ChatGPT, so these companies weren't chosen for having anything to do with AI, which makes it possible to see whether the rebrand was already underway or followed ChatGPT.

## Data

**Source.** The company list is the 2021 Forbes Cloud 100, taken from Forbes' own list data (`forbesapi/org/cloud100/2021`) as the Wayback Machine archived it on August 10, 2021. Forbes gave a website for 52 of the 100 companies; I added the other 48 by hand, checked each against the archive, and marked them in `data/companies.csv`. The homepages come from the Internet Archive's Wayback Machine: the CDX Server API lists each homepage's captures, and each chosen capture is downloaded raw, through its `id_` address.

**When.** Collected on November 8, 2026, starting at 19:39 UTC. Every request sends a User-Agent that identifies me and waits 5 seconds after it.

**How many records.** 100 companies × 28 quarters (Q1 2019 to Q4 2025) = 2,800 company-quarters. 2,683 of them have a capture in the archive; 117 don't, mostly because the Internet Archive refuses requests for three of the sites (Toast, Klaviyo and Miro, status 403) and because Loom's later domain is blocked too. Collection ran in two passes: Q4 of every year first, then the other quarters. It finished on November 9, 2026 at 06:02 UTC. All 2,683 captures were requested: 2,586 are usable (`ok`), 64 have too little text to count (`thin_text`), 32 couldn't be downloaded (`fetch_failed`), and 1 is an error message the archive saved instead of the homepage (`error_page`).

**What the repository holds.** `data/companies.csv` (all 100 companies), `data/sample_homepages_clean.csv` (every quarter for the ten highest-ranked companies) and `data/data_dictionary.md` (every field and what it means).

**What I kept out, and why.**

- **The raw HTML** (`cache/`). The homepages are the companies' copyrighted marketing pages, some show customer testimonials with real people's names and photos, and the full set is thousands of files. My proposal promised it would stay on my laptop. `collect.py` downloads it again.
- **The full cleaned file** (`data/homepages_clean.csv`). The repository has a sample, as the assignment asks, and `analysis.ipynb` rebuilds the full file from the cache.

**Known issues.** Some captures are pages built with JavaScript that have almost no text, such as Notion's in 2019; they are marked `thin_text` instead of counted as "no AI". Two companies' homepages are in Chinese (FanRuan and Jushuitan), and the archive caught Canva's homepage in German in 2019, so English word counts undercount them.

## Methods

All of the analysis is in `analysis.ipynb`, which runs top to bottom from the files `collect.py` saves.

1. **Picking captures.** For each homepage and quarter, the first capture the archive saved with status 200, or the first redirect if there was none. When a homepage redirected, usually because the company changed its domain, the page it redirected to is the one parsed.
2. **Cleaning.** BeautifulSoup removes scripts, styles and `noscript` blocks, which leaves the visible text and the title. Pages with under 200 characters of text are marked `thin_text`, and an error message saved instead of the homepage is marked `error_page`. Neither is counted, and neither are quarters with no capture or a failed download.
3. **Counting AI terms.** "AI" as a whole word in capitals (so "said" and "OpenAI" don't count), plus "artificial intelligence", "machine learning" and "generative" in any case. A page mentions AI if any of the four appears at least once.
4. **Share by quarter.** The share of usable homepages that mention AI, for each of the 28 quarters, with ChatGPT's release marked (Figure 1). Each quarter has 89 to 95 usable homepages, so the share is checked again on just the 65 companies with a usable homepage in all 28 quarters.
5. **When each company started.** The first usable capture that mentions AI, and the first capture after which every later capture mentions AI too ("for good"), which ignores a single stray mention. Each date is sorted as already there at the company's first capture, before ChatGPT (November 30, 2022), after ChatGPT, or never. Companies that mentioned AI and then stopped are counted too.
6. **Bag of words.** Chapter 7's method on the Q4 2021 and Q4 2025 homepages of the 86 companies with a usable English page in both: gensim's similarity between each company's two versions, and how many homepages used each word in each year.

## Findings

The report explains each of these in full.

![Line chart of the share of homepages mentioning AI by quarter, flat around 30 to 40 percent until mid-2023, then rising to 84 percent by the end of 2025, with a dashed line at ChatGPT's release](figures/ai_share_by_quarter.png)

**Figure 1.** The share of homepages mentioning AI stayed between 30% and 42% from 2019 until the middle of 2023, then rose every quarter after that to 84% by the end of 2025.

- **The shift came after ChatGPT, but not right away.** The share was 37.8% in Q4 2022 and still 39.8% in Q2 2023. It jumped to 51.6% in Q3 2023 and rose every quarter after that. I expected the jump in the two or three quarters right after ChatGPT, and it came about two to three quarters later than that.
- **A big chunk already said "AI" before ChatGPT.** About 30% of homepages mentioned AI in 2019, which is one of the things I said would surprise me. A few of them sell AI or data products and mentioned it a lot, such as DataRobot (30 mentions in Q4 2019), Databricks (17) and Scale AI (14), but many were ordinary software companies with one or two mentions, such as Stripe and Braze.
- **Same companies, same shape.** The 65 companies with a usable homepage in every quarter went from 41.5% in Q4 2022 to 56.9% in Q3 2023 and 80.0% in Q4 2025, so the rise is companies changing their homepages, not different companies in the later quarters.
- **Most companies that adopted AI for good did it after ChatGPT.** 51 of the 96 companies with usable pages started mentioning AI for good after ChatGPT, 22 of them in 2023 and 18 in 2024. 27 were there before it, and 18 never mentioned AI for good (Figure 2).

![Bar chart of the number of companies that started mentioning AI for good each year, a few each year before ChatGPT and 22, 18 and 11 in 2023, 2024 and 2025](figures/ai_start_year.png)

**Figure 2.** When companies started mentioning AI on their homepage for good, by year.
- **Taking it back was rare.** 7 companies mentioned AI and then had no mention in their last capture: Calendly, Carta, Guild Education, HashiCorp, Jushuitan (JST), MX and OwnBackup.
- **The new words are AI words.** Between 2021 and 2025, "ai" went from 28 homepages to 73, and "agents", "agentic" and "agent" went from almost nowhere to 21 to 38 homepages each. "machine" fell from 15 homepages to 5, which fits "machine learning" being replaced by "AI". The median company's 2025 homepage still has a similarity of 0.635 to its 2021 version (Figure 3).

![Horizontal bar chart of the ten words that gained and the ten that lost the most homepages from 2021 to 2025, led by ai and agents, and by twitter and covid](figures/word_changes.png)

**Figure 3.** Words gained and lost on homepages between Q4 2021 and Q4 2025.

**Limits.** A mention of AI is not the same as a product that uses AI, so these counts measure what companies say, not what they do. One capture per quarter only dates a change to within three months, and the homepage is only one page of each site. Some homepages are built with JavaScript and have little text, and two are in Chinese, so their counts are low. The timing follows ChatGPT, but with no comparison group it doesn't prove ChatGPT caused it. The report lists the rest.

## Ethics

- **Terms and robots.txt.** Everything comes from the Internet Archive, not from the companies' own sites. web.archive.org has no robots.txt (it returns 404), and the Internet Archive's Terms of Use allow access for scholarship and research. Sites the archive refuses to serve (status 403) are left out, not worked around.
- **Polite collection.** Every request sends the User-Agent `WebDataScience/1.0 (INFO 4617; haal5146@colorado.edu)`, waits 5 seconds, and backs off on 429 and 5xx answers. Every response is cached, so nothing is requested twice.
- **Personal information.** Testimonials with customers' names and photos stay in the raw HTML, which is not published. The published data holds only the company, capture date, title, language, text length and word counts.

## How to reproduce

Python 3.10 or later.

```bash
git clone https://github.com/haal5146-oss/startups-ai-rebrand-after-chatgpt.git
cd startups-ai-rebrand-after-chatgpt
pip install -r requirements.txt
python -m nltk.downloader stopwords
python collect.py Q4   # optional: Q4 of every year first
python collect.py      # every quarter; takes about 10 hours at 5 seconds a request
jupyter lab analysis.ipynb
```

`collect.py` caches everything in `cache/`, so stopping and starting it again picks up where it left off. Run `analysis.ipynb` from top to bottom (Run > Run All Cells, or `jupyter nbconvert --to notebook --execute --inplace analysis.ipynb`); it rebuilds `data/homepages_clean.csv`, the sample and the three figures in `figures/`. The notebook in the repository is saved with its output, so you can read every result without running anything. It needs the `cache/` folder that `collect.py` builds, which isn't in the repository.

## AI use

I used Claude (Anthropic) as a helper throughout: writing and debugging `collect.py` and the notebook, making the figures, and drafting and editing this README and the report from my results. I chose the question, the company list and the method, ran the collection, and checked the numbers against the notebook output. The proposal's own AI note is at the end of `proposal.md`.
