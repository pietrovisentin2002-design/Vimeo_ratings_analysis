# What happened to Vimeo's mobile app?

I wanted to see what working on an acquired product looks like from the inside, so I picked one: Vimeo, the video platform Bending Spoons acquired in November 2025. I am a Management Engineering student at Politecnico di Milano, and this is an independent project. It is not affiliated with Vimeo or Bending Spoons, and it uses only public data.

## The question

Vimeo's app reviews have been getting worse for years. I wanted to know whether something specific had changed recently and, if so, what.

## What I did

1. Downloaded 20,000 Google Play reviews, from 2015 to December 2026.
2. Tagged each negative review by theme, such as billing, account access, playback or crashes, and compared periods with Fisher and Mann-Whitney tests.
3. Ran BERTopic on the negative reviews, so the themes could emerge without relying on my own keyword list.
4. Collected quarterly subscriber figures from Vimeo's SEC filings and compared them with the review trends.
5. Signed up as a new user on iPhone to see the experience for myself.

## What I found

- **A long decline.** The yearly average rating went from 4.2 to 2.1 as Vimeo shifted its focus toward business customers.
- **A sharper drop in autumn 2025.** From September 2025, when Vimeo introduced age verification in the EU and UK, the average rating fell from 2.74 to 2.22, p = 0.001. The drop starts before the acquisition closed.
- **A change in what people complain about.** Comparing the year before the acquisition with the months after, account access went from 11% to 29% of negative reviews, and age verification became the largest topic in recent negative reviews.
- **Reviews do not drive subscribers.** Reviews and Self-Serve subscribers move together over the years, but not from one quarter to the next.
- **The experience matches the data.** As a new user, I was asked to start a trial, got empty search results with no explanation, and was asked to verify my age only when I opened a video I had just uploaded.

![Average rating and number of reviews per year](figures/rating_and_volume.png)

![Main themes in negative reviews](figures/complaint_themes.png)

![Subscribers and reviews by quarter](figures/kpis_vs_reviews.png)

## What I would do

Age verification is a legal requirement, so the question is not whether to ask but when and how. The memo sets out my hypotheses, three possible solutions and the A/B tests I would run, in the order I would run them: [memo.pdf](memo.pdf)

## Limitations

The reviews are English-language and come from one store. There are few reviews after the acquisition, the themes come from keywords and topic models rather than human labels, and there are no public financials after Q3 2025. These are signals worth testing, not proof.

## How to run it

Open the notebooks in Google Colab. The first one downloads the reviews and the SEC filings; the second runs the analysis. The review dataset is not included in this repository, because the first notebook recreates it. The comments in the notebooks are in Italian.

**Tools:** Python, pandas, google-play-scraper, EdgarTools, SciPy, BERTopic, sentence-transformers, matplotlib.
