# Reading the Fed: FOMC Minutes as Data

## Objective
I turned 243 sets of FOMC meeting minutes into numbers with TF-IDF and word-list sentiment to see how the Fed's language changed over time.

## Methodology
- Loaded the minutes of 243 FOMC meetings, from 2000-02-02 to 2026-07-29, from a saved copy of a HuggingFace dataset.
- Cleaned the text by making it lowercase, keeping only letters, removing stop words and words of one or two letters, and lemmatizing each word to its dictionary form.
- Built a TF-IDF matrix with scikit-learn's TfidfVectorizer, keeping terms used in at least 5 meetings and at most 85% of them, the 5,000 most common terms, and single words plus two-word pairs.
- Computed the textbook TF-IDF formula by hand for "recession" and "inflation" in the 16 December 2008 minutes.
- Counted words from three short lists in the style of Loughran-McDonald to score each meeting's net sentiment, which is positive minus negative over total tokens, and its uncertainty, which is uncertainty words over total tokens.
- Plotted both scores over time with a 12-month rolling average and marked four events: Lehman, the taper remarks, the COVID emergency meeting and the first 2022 rate rise.
- Wrote my own function, tfidf_score(), that gives the TF-IDF score of any word in any document, and checked it against the hand calculation.

## Key Findings
- The TF-IDF matrix was 243 documents by 5,000 terms and 69.14% zeros. The top terms by average TF-IDF were "messrs" and month names like "july", "january" and "october", so a lot of the strongest signal is about when a meeting happened, not what was said.
- "Inflation" scored 0 in the hand calculation because every set of minutes uses it, even though it showed up 28 times in the December 2008 minutes.
- The mean net sentiment was 0.007020, and the most negative meeting was 2008-12-16 at -0.0192, the meeting that cut rates to near zero.
- Sentiment dropped below zero during the 2008 and 2009 crisis, but uncertainty didn't spike for the 2013 taper or 2020 COVID, and sentiment stayed positive in 2022 during tightening. A word-count dictionary measures words, not policy.
- My tfidf_score() function passed the check and gave 0.01852 for "coronavirus" in the 15 March 2020 minutes. "Tariff" scored 0.01205 in the 2025-05-07 minutes. Neither word is on the sentiment lists, so TF-IDF catches new topics that a fixed word list misses.
