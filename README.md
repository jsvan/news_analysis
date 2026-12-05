# jsvnews: Entity-Level Sentiment Tracking Across News Outlets

A daily pipeline that crawls international news outlets, finds the people, organizations and countries each article mentions, and scores how the article portrays each one (negative / neutral / positive). Scores are aggregated per outlet per day, so you can compare how different outlets cover the same entity over time.

**Status:** archived research prototype (2021). It ran as a daily cron job on a single machine. Paths and credentials are configured for that machine, so expect setup work to run it elsewhere. A rebuilt version is live at [news_bias_analyzer_v2](https://jsvan.github.io/news_bias_analyzer_v2/#/entities).

![Net sentiment toward Trump over time, by outlet](./jsvnews/src/viz_biz/images/trump_overtime.png)

## How it works

### Daily scoring pipeline (`jsvnews/run.py`)

1. **Crawl.** Pull new articles from the RSS feeds in [`src/rssfeeds.txt`](jsvnews/src/rssfeeds.txt), which span US, European, Russian and Chinese outlets across the political spectrum.
2. **Clean.** Strip HTML with `readability-lxml`, normalize punctuation, and drop junk lines such as ads, captions and boilerplate.
3. **Detect entities.** Run spaCy (`en_core_web_sm`) named-entity recognition.
4. **Resolve entities.** Merge mentions within an article ("Trump" → "Donald Trump"), then map each one to a canonical name using a local cache, with a Wikipedia lookup on a cache miss ([`src/tools/resolve_NE.py`](jsvnews/src/tools/resolve_NE.py)).
5. **Store.** Save articles with metadata and resolved entities to SQLite ([`database/`](jsvnews/database)).
6. **Mask.** Split articles into sentences and replace every entity with BERT's `[MASK]` token, so the model judges how a sentence frames an entity rather than any prior attached to the name.
7. **Score.** A fine-tuned [BERT-E2E-ABSA](https://github.com/lixin4ever/BERT-E2E-ABSA) sequence-tagging model labels each `[MASK]` as negative, neutral or positive.
8. **Aggregate.** Write a sparse matrix per outlet per day of entity → [neg, neu, pos] counts ([`src/results2matrix.py`](jsvnews/src/results2matrix.py), [`src/tools/sparse_matrix.py`](jsvnews/src/tools/sparse_matrix.py)).

### Weekly retraining loop

Annotations come from [CommonSents](https://github.com/jsvan/CommonSents), a browser extension for labeling entity sentiment directly on news pages. Labeled examples arrive by email. Once a week the pipeline fetches them, builds train/dev/test splits with entities masked the same way as at inference ([`src/emailscripts/`](jsvnews/src/emailscripts)), and retrains the model.

## Data and model

- ~3,000 hand-labeled entity mentions from news articles across countries and outlets (39% negative, 28% neutral, 33% positive)
- The trained model was used to pseudo-label further articles, with errors corrected by hand
- A model trained only on pseudo-labeled data reached 70% accuracy on the held-out gold set (majority-class baseline: 39%). Most errors were on genuinely ambiguous cases.

The labeled dataset isn't included in this repo.

## Analysis

- **Sentiment over time** for any entity, by outlet ([`src/viz_biz/sentchart_topic.py`](jsvnews/src/viz_biz/sentchart_topic.py), with time-series helpers in [`src/data_getter.py`](jsvnews/src/data_getter.py))
- **Outlet clustering** of the aggregated matrices with PCA, t-SNE, k-means and self-organizing maps ([`src/viz_biz/`](jsvnews/src/viz_biz))
- **Single-article mode:** [`run_one_article.py`](jsvnews/run_one_article.py) runs the full pipeline on one URL

![Outlet clustering](./jsvnews/src/viz_biz/images/newspaper_cluster.png)

## Usage

```bash
python -m pip install -e .
python -m spacy download en_core_web_sm
python jsvnews/run.py          # full pipeline; see jsvnews/cron/runcron.sh for the daily job
```

Then, to plot sentiment toward an entity:

```python
import jsvnews.src.viz_biz.sentchart_topic as sct
sct.run("Trump")
```

## Limitations and next steps

- Sentiment is one-dimensional. A planned extension separates two dimensions: whether things are going well or badly for the entity, and whether the text invites sympathy or scorn toward it. ("Germany invades France" is good fortune but scorn for Germany, bad fortune but sympathy for France.)
- Outlet differences mix tone with coverage volume. These aren't separated yet.
- Statistical tests for detecting narrative shifts are sketched in [`src/statistical_tests/`](jsvnews/src/statistical_tests) but not implemented.

## Credits

Sentiment model: [BERT-E2E-ABSA](https://github.com/lixin4ever/BERT-E2E-ABSA) (Li et al., 2019, "Exploiting BERT for End-to-End Aspect-based Sentiment Analysis"), included under `jsvnews/lib/ABSA_BERT_MODEL` with its original license.
