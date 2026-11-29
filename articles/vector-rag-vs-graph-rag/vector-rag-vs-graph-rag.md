---
title: "Vector RAG vs Graph RAG: Where Each One Wins, Measured in the Browser"
published: false
description: "Vector RAG vs Graph RAG (GraphRAG), tested in the browser. Flat top-k retrieval found part of the answer 92% of the time but the whole answer far less often. Here is where a knowledge graph fixes multi-hop questions, where it makes things worse, and the hybrid pattern I use now."
tags: rag, graphrag, ai, llm
cover_image: https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/vector-rag-vs-graph-rag-hero.png
canonical_url:
---

Retrieval-augmented generation (RAG) gives a language model the right pieces of your documents before it answers. How you find those pieces is the retrieval step, and today there are two main ways to do it: **Vector RAG** and **Graph RAG**.

![Vector RAG vs Graph RAG: the same question about flash photography on the dome floor. Vector RAG finds the camera rule but misses the definition. Graph RAG follows the cross-reference and gets both facts](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/vector-rag-vs-graph-rag-hero.png)

## What is Vector RAG?

Vector RAG splits documents into chunks, turns each chunk into an embedding, and at question time returns the top-k chunks closest to the question. It's simple, fast, cheap to build, and it's the default in almost every RAG tutorial.

Its weakness: each chunk is ranked on its own. It has no idea that one chunk defines a term another chunk uses.

## What is Graph RAG?

Graph RAG (often written GraphRAG) adds structure. Chunks, entities or documents become nodes. Relationships become edges: "cites", "defines", "same author", "shared in the same thread". Retrieval doesn't stop at "what looks similar to the question?". It asks "what is *connected* to the things that look similar?"

That one extra step is the whole difference. It matters most when the answer lives in two places that don't look alike, and it costs more to build and maintain.

## What I tested

To see where each one actually wins, I put flat vector-style retrieval and graph retrieval side by side, on the same questions, in two projects I've built that run entirely in a browser tab.

Short version: flat retrieval found *part* of the answer 92% of the time, but the *whole* answer far less often. **Graph RAG fixed multi-hop questions, and made things worse when its edges were weak.**

## The question that breaks vector RAG

Here's a real example from my test document, a fictional observatory handbook:

> *"Is flash photography allowed on the dome floor?"*

To answer it you need two facts:

1. **§4.3**: flash photography is banned everywhere in the red-light zone.
2. **§1.3**: the red-light zone *covers the dome floor*.

Fact 1 looks a lot like the question. It mentions flash and photography. It ranks first.

Fact 2 is a definition. It doesn't mention cameras or flash at all. It ranks third, and by then the context budget is full, so a shorter chunk about the telescope takes its spot.

The LLM gets half the evidence. It will still answer, confidently. That's the most common way RAG systems go wrong in production: **nothing errors, the answer is just built on a partial context.**

## How I measured it: complete-evidence recall

Most RAG dashboards report hit rate: "was at least one relevant chunk in the top 5?" That number flatters you. In the example above, hit rate says success.

The metric that catches the problem is **complete-evidence recall**: did *every* fact the answer needs make it into the context?

I built a [Chunking Lab](https://vishalmysore.github.io/advancedRagDemo/chunking.html) into my browser-only [Advanced Local RAG demo](https://vishalmysore.github.io/advancedRagDemo/) to measure exactly this. It has two retrieval modes on the same chunks:

- **Flat top-k.** Score every chunk against the question, take the best ones until the budget is full. This is the shape of standard vector RAG. (The lab scores with BM25 so there's no model download, but the failure is the same: chunks are ranked one by one, with no idea how they relate.)
- **Chunk graph** (a small version of SpectRAG, [arXiv 2610.36991](https://arxiv.org/abs/2610.36991)). Build a weighted graph over chunks with four kinds of edges: neighbouring chunks, same provision, resolved cross-references ("see §1.3") and shared vocabulary. Seed it with the flat top-k, run personalised PageRank, and fill the budget from the blended score.

Everything runs in the tab. No server, no API key.

## Results: where Graph RAG helps and where it hurts

![Flat top-k vs chunk graph complete-evidence recall table: structure-aware chunks rise from 62% to 69% with the graph, sentence windows fall from 23% to 15%](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/flat-vs-graph-recall-table.png)

A note on scale before the numbers: the test set has 13 multi-fact questions, so each step here is one question. Treat these as directional, not as a benchmark.

Three things jump out.

**1. Flat retrieval finds *something* almost always and *everything* rarely.** Partial recall is 69–92% across chunkers. Complete recall with the default windowed chunkers is 23%. Three out of four multi-fact answers were built on incomplete evidence, and a hit-rate dashboard would show green.

**2. The graph fixed the multi-hop case.** With structure-aware chunks, graph mode moved complete recall from **62% to 69%**. The flash-photography question is one of the wins. The §1.3 definition is a *hub*: two other provisions cross-reference it, so PageRank mass flows into it from the seeds, and it beats the useless telescope chunk for the last slot.

![Chunk graph for the structure-aware index. Gold arcs are resolved cross-references](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/05-chunk-graph.png)

![Question inspector in chunk-graph mode for "Is flash photography allowed on the dome floor?": both evidence spans now reach the context](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/09-inspector-graph.png)

**3. The graph made sentence windows *worse*: 23% down to 15%.** This is the part GraphRAG pitches leave out. Lexical edges between big, mixed-topic windows mostly connect a chunk to its look-alikes. PageRank then lifts those neighbours above a correct pick, and they take its place in the budget.

Then I switched off one thing: cross-reference resolution. Structure-aware graph mode dropped from 69% straight back to 62%, the same as flat. **The entire graph gain came from the cross-reference edges.** The similarity edges added nothing.

![Chunking Lab scoreboard in graph retrieval mode](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/06-scoreboard-graph.png)

That matches what the bigger benchmarks are finding this year. GraphRAG-Bench (ICLR 2026) found plain chunk retrieval and graph retrieval basically tied on simple fact lookup, with the graph pulling clearly ahead on complex reasoning and summarisation ([VentureBeat's write-up](https://venturebeat.com/ai/stop-graphing-everything-when-graphrag-actually-beats-vector-rag)). A graph is overhead a single-hop question doesn't need.

## Graph RAG on real data: asking a graph of 540 YouTube videos

The handbook is small and tidy. I wanted to see the same idea on messy, real data, so I built [OpenTube Graph](https://vishalmysore.github.io/OpenTube/), an open rebuild of Andrej Karpathy's HackerTube idea: the YouTube videos people recommend in Hacker News comments.

The **Ask the graph** page is Graph RAG in its most practical form, and it all runs in your browser:

1. Your question is embedded with all-MiniLM-L6-v2. **That's the vector RAG part:** the closest videos become *seeds*.
2. The graph expands from those seeds along three kinds of edges: **shared HN thread**, **shared commenter**, and **similar recommendation text**. This follows SAGE-style seed-and-expand retrieval, which I first built in Java in [sagejava](https://github.com/vishalmysore/sagejava).
3. A small LLM in the browser (WebLLM) can write a cited answer from that context.

Here's a real run for *"documentaries about the history of computing"*:

![OpenTube Ask the graph: 4 seed videos found by vector similarity, 6 more pulled in through the graph, and the retrieved subgraph with topic, thread and commenter nodes](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/opentube-ask-graph.png)

Vector search found 4 seeds: *The Mother of All Demos*, *The Secret History of Silicon Valley*, *The Century of the Self* and Steve Yegge's OSCON talk. The graph then pulled in 6 more videos the question never mentioned, like *The Extreme Physics Pushing Moore's Law to the Next Level*, because the same people recommended them in the same conversations. The full graph has 540 videos and 6,254 edges, and the page shows you the exact subgraph it used.

That last part is underrated. Vector RAG can only tell you "these chunks scored highest." Graph RAG can show you **why** each piece of context is there. For debugging a RAG system, that's worth a lot.

## So which one should you use?

![Vector RAG vs Graph RAG cheat sheet: what each retrieves by, what it's great at, when it fails, build cost, explainability, and the hybrid default](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/vector-rag-vs-graph-rag/images/vector-vs-graph-cheatsheet.png)

After building both, this is where I've landed:

**Start with vector RAG.** It's hours to build, not weeks. For "what does the doc say about X?" it's as good as a graph, and it's faster.

**Measure complete-evidence recall, not hit rate.** Write 20 questions that need two or more facts, mark the evidence, and track how often *all* of it reaches the context. If that number is low while your hit rate looks fine, you have a multi-hop problem, and that's your signal to add a graph.

**Use vectors as seeds, the graph as expansion.** You don't have to choose. Both of my projects do vector search first and graph traversal second. Most of the 2026 writing on GraphRAG has converged on the same thing: hybrid is the default, not a compromise.

**Only add edges you trust.** Cross-references, citations, section hierarchy, "same thread", "same author": these are real relationships. Pure similarity edges between large chunks mostly re-find what vector search already found, and in my lab they made things worse.

**Keep the graph honest about time.** A knowledge graph that remembers facts but not when they changed will happily connect your question to last quarter's answer. This is why so much of the current agent memory work is about temporal graphs, and it's the same problem I ran into building memory that knows when to forget.

## The takeaway

Graph RAG earns its place on questions whose answer is spread across pieces that don't look alike. On the dome-floor question the graph found the missing definition, and the answer went from a confident guess to two cited facts.

But **a graph is only as good as its edges.** Bad edges spread relevance to the wrong neighbours, and you end up worse than plain vector RAG.

Try both yourself, nothing to install:

- ✂️ **Chunking Lab (flat vs chunk graph):** https://vishalmysore.github.io/advancedRagDemo/chunking.html (try `?mode=graph&q=7` for the flash-photography case)
- 🔎 **Advanced Local RAG (vector, BM25 and hybrid in the browser):** https://vishalmysore.github.io/advancedRagDemo/
- 🕸️ **OpenTube Ask the graph:** https://vishalmysore.github.io/OpenTube/ask.html
- 💻 **Code:** [advancedRagDemo](https://github.com/vishalmysore/advancedRagDemo) · [OpenTube](https://github.com/vishalmysore/OpenTube) · [sagejava](https://github.com/vishalmysore/sagejava)

## More of my work on Graph RAG, ontologies and retrieval

This post builds on a lot of earlier projects. If you want to go deeper, all of these are open source:

**Graph RAG and knowledge graphs**
- [graphrag](https://github.com/vishalmysore/graphrag): GraphRAG with Neo4j and Qdrant, built in Java on Protégé
- [graphraggovernance](https://github.com/vishalmysore/graphraggovernance): GraphRAG vs traditional RAG for regulatory compliance
- [agenticknowledgegraph](https://github.com/vishalmysore/agenticknowledgegraph): an agentic knowledge graph on the embeddable Kuzu graph database
- [graphbaby](https://github.com/vishalmysore/graphbaby): turn ideas into knowledge graphs with AI
- [gamWebLLM](https://github.com/vishalmysore/gamWebLLM): hierarchical graph-based agentic memory for LLM agents, in the browser

**Protégé plugins**
- [lucene-protege-plugin](https://github.com/vishalmysore/lucene-protege-plugin): RAG inside Protégé with OWL-aware chunking
- [neo4j-protege-plugin](https://github.com/vishalmysore/neo4j-protege-plugin): import and export ontologies between Neo4j and Protégé, with natural-language queries
- [vidyaastra-protege-plugin](https://github.com/vishalmysore/vidyaastra-protege-plugin): an AI plugin to view, create and modify graphs in Protégé

**Ontologies in the browser**
- [OntoLive](https://vishalmysore.github.io/ontolive/): an OWL/Turtle viewer and ontology builder that needs only a browser tab
- [OntoCompute](https://vishalmysore.github.io/ontoCompute/): an LLM reading English rules vs a reasoner running OWL axioms, side by side

**Retrieval, chunking and evaluation**
- [chunkking](https://github.com/vishalmysore/chunkking): traditional chunking vs late chunking
- [agenticmemory](https://github.com/vishalmysore/agenticmemory): a local agentic memory RAG system on Lucene and a vector DB, in Java
- [ragevalinjava](https://github.com/vishalmysore/ragevalinjava): RAG evaluation metrics in Java
- [ragCompressionDemo](https://github.com/vishalmysore/ragCompressionDemo): how RAG context compression works, compared
- [layaAsRagJudge](https://github.com/vishalmysore/layaAsRagJudge): a small model as a judge of whether retrieved evidence supports a claim

Is your RAG pipeline still flat top-k, or have you added a graph? And did it actually help? Tell me in the comments.

## 🎄 Happy holidays

One more thing, for the season: I made a 60-second carol about all this, **Jingle RAG**, to the tune of Jingle Bells.

> *Vector RAG, Vector RAG, vector all the way...*
> *till you need a multi-hop and context slips away!*

{% youtube 4_04JNhzbD8 %}

*(If the embed doesn't load: [watch the short on YouTube](https://www.youtube.com/shorts/4_04JNhzbD8).)*

Happy holidays, and may all your evidence make it into the context.

---

*Numbers come from the evaluation pages in each repo, on the test sets shipped there. The handbook corpus is fictional so the model can't answer from memory. "Jingle Bells" melody by James Lord Pierpont (1857), public domain; the parody lyrics are original.*
