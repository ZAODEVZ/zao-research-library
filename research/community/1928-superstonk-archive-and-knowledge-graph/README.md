---
topic: community
type: research
status: research-complete
last-validated: 2026-10-23
superseded-by:
related-docs: "1927, 297, 299"
original-query: "Zaal DM 21691-21693: more research on superstonk, archive the whole history of the subreddit, research the most efficient way to make that a knowledge graph"
tier: DEEP
---
# 1928 - Archiving all of r/Superstonk, and the cheapest way to make it a knowledge graph

From IMan, Fri 23 Oct 2026. A plan, not yet run. Builds on 1927 (what Superstonk is) and the library's knowledge-graph docs (297 Graphify, 299 LLM knowledge bases).

## The short version

1. **Get the history from the research dumps, not by scraping.** Reddit's API no longer serves full history. Two sources do:
   - **Academic Torrents, Watchful1's per-subreddit files:** every subreddit as its own pair of files (submissions and comments), zstandard-compressed NDJSON, covering 2005 to the end of 2025. Superstonk is one pair of files from that torrent, so there is no need to download the whole of Reddit.
   - **Arctic Shift:** monthly dumps (listed through 2026-02 on its GitHub releases) and a per-subreddit search API, to fill in 2026. Dumps lag live Reddit by about 4 to 6 weeks.
2. **Load it into DuckDB** (one file on disk, SQL over it, no server). Stream the .zst files in; never unpack them whole.
3. **Do not run an LLM over everything.** Most of the graph is free: Reddit's own structure already links author to post, post to comment, post to flair, post to date, and post to the links inside it.
4. **Use the LLM only on the posts that matter:** the DD (due diligence) flair and the top-scoring posts plus their best comments. Extract the entities (people, companies, filings, ideas, events) and how they connect, with LightRAG and a cheap model.
5. **Store it as a graph you can ask questions of:** Kuzu (embedded graph database, no server) or Neo4j, and LightRAG on top for questions in plain English. Export the main entities as markdown pages so it can also be read like the ZAO research library.

## Why this order is the efficient one

| Step | Cost | Why |
|---|---|---|
| Structure graph (authors, threads, flairs, links, time) | Free, minutes | It is already in the data |
| Keyword and vector search over everything | Low | Embeddings are cheap; answers "find every post about X" |
| LLM entity extraction on the top tier only | The only real spend | Extraction is paid per token on every document; doing it on all of Reddit-scale data is how a project costs thousands |
| Community summaries (GraphRAG style) | Optional | Only worth it for "what were the big themes" questions |

Research backs the tiering: entity extraction is the main cost of GraphRAG (one reported example: about $21 for a small corpus versus about $33,000 for 5 GB with a cheap model), LightRAG builds the graph incrementally and cheaper, and a non-LLM pipeline (dependency parsing) reached about 94% of an LLM-built graph's quality at a fraction of the cost. That makes a good fallback for the long tail.

## Rough cost (estimate, to check once the file sizes are known)

- Data: free (torrent and Arctic Shift).
- Top tier: if it comes to about 50,000 posts and comment threads at about 1,500 tokens each, that is about 75M tokens. With a cheap extraction model that is roughly $75 to $150, one time. New months add a little each.
- Everything else: embeddings only, a few dollars.

## Practical notes

- **Bandwidth:** Superstonk is one of the most active finance subs, so the files will be several GB compressed (check the torrent's file list first). Download on a machine with good internet (Zaal's, or a cloud box), not on IMan's limited data.
- **Privacy and terms:** the dumps are research data. Keep the archive and the graph private, do not republish usernames or posts, and use it to learn how the community worked, not to profile people.
- **Deleted content:** the dumps keep what existed when they were captured; later deletions are not reflected. Treat removed posts with care.

## The build, step by step

1. Pick the two Superstonk files from the Watchful1 torrent (submissions, comments) and download only those.
2. `duckdb superstonk.db`: load both with a streaming zstd reader (Arctic Shift's repo has scripts that read the files without unpacking).
3. Fill 2026 from Arctic Shift's API for r/Superstonk.
4. Build the structure graph with SQL into Kuzu: Author, Post, Comment, Flair, Link, Month.
5. Select the top tier (DD flair, score above a cut-off) and run LightRAG extraction with a cheap model.
6. Ask it questions: "how did the DRS idea spread", "who wrote the most-cited DD", "what changed after 2021".
7. Write the findings back into ZAOresearch as a doc, and keep the graph itself private.

## What ZAO gets from it

A worked example of how a finance community taught itself, organised research, and kept members acting together for years, for the ZAO finances call (doc 1927). The same pipeline then works on ZAO's own history: Telegram, Discord (ZAO Craig transcripts) and ZAOresearch.

## Sources

- https://github.com/ArthurHeitmann/arctic_shift/releases
- https://rawneed.com/guides/pushshift-alternatives/
- https://www.xpoz.ai/blog/tutorials/how-to-get-historical-reddit-data-after-pushshift/
- https://think-pol.com/blogs/pushshift-alternative
- https://www.redditapis.com/blogs/best-pushshift-alternatives-2026
- https://blog.premai.io/graphrag-implementation-guide-entity-extraction-query-routing-when-it-beats-vector-rag-2026
- https://arxiv.org/abs/2507.03226v1 (non-LLM knowledge graphs at 94% of LLM quality)
- https://arxiv.org/pdf/2609.18099 (when graph structure is worth its cost)
- https://www.comp.nus.edu.sg/~s-zhang/files/KET-RAG_poster.pdf (extraction cost examples)
- https://medium.com/accelerated-analyst/lightrag-a-better-approach-to-graph-enhanced-retrieval-augmented-generation-0ac9e7bf9b74
