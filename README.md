# econ3916-lab23-fedspeak
# Reading the Fed: FOMC Minutes as Data

**Objective:** I turned 243 sets of FOMC minutes into data and measured their topics and tone over time.

## Methodology
- Loaded the minutes of 243 FOMC meetings, 2000-02-02 to 2026-07-29, and cleaned the text: lowercase, letters only, stop words removed, words reduced to their dictionary form.
- Built a TF-IDF matrix of 243 documents by 5,000 terms (single words and word pairs, used in at least 5 and at most 85% of the documents).
- Scored each meeting's net sentiment and uncertainty with short word lists in the style of Loughran-McDonald.
- Plotted both scores over time against four events: Lehman, the taper remarks, COVID and the 2022 tightening.
- Wrote a function, tfidf_score(), that computes a word's TF-IDF score in one document from the textbook formula.
- Clustered the documents with K-Means on 50 TruncatedSVD components, and compared sentiment before and after March 2020.

## Key Findings
- The top terms by average TF-IDF were messrs, july, loan and january: eight of the top ten are month names, so the strongest signal is partly when a meeting happened, not what was said.
- Mean net sentiment was 0.007020, and the most negative meeting was 2008-12-16.
- The word lists pick up the 2008-2009 crisis, but show no uncertainty spike for the 2013 taper tantrum or COVID, and they read the 2022 tightening as positive: a word count measures words, not policy.
- My tfidf_score() gives 0.01852 for "coronavirus" in the 15 March 2020 minutes and 0.01205 for "tariff" in the 7 May 2025 minutes, words no fixed list would have caught.
- K-Means with K=3 (silhouette 0.167) split the minutes at about 2008 and put 27 documents, nearly all the first meeting of each year, in their own cluster.
- After March 2020, mean net sentiment fell from 0.008107 to 0.003127, while uncertainty stayed about the same (0.021894 to 0.021087).
