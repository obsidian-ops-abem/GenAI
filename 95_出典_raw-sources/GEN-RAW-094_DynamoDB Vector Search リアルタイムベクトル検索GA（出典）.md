---
doc_id: GEN-RAW-094
title: DynamoDB Vector Search リアルタイムベクトル検索GA（出典）
aliases:
- GEN-RAW-094
- 94_DynamoDB Vector Search リアルタイムベクトル検索GA（出典）
domain: LLM
doc_type: raw-source
status: active
rev: '1.0'
summary_ids:
- '[[GEN-LLM-022_DynamoDB Vector Search リアルタイムベクトル検索GA|GEN-LLM-022]]'
source: https://aws.amazon.com/jp/about-aws/whats-new/2026/08/amazon-dynamodb-vector-search/
author: Amazon Web Services
published: 2026-08-06
created: 2026-08-06
tags:
- raw-source
---

# 出典メタデータ

- URL: https://aws.amazon.com/jp/about-aws/whats-new/2026/08/amazon-dynamodb-vector-search/
- 著者: Amazon Web Services
- 公開: 2026年8月6日
- 形態: AWS What's New アナウンス
- タイトル: **Amazon DynamoDB now supports real-time vector search**

要約は [[GEN-LLM-022_DynamoDB Vector Search リアルタイムベクトル検索GA|DynamoDB Vector Search リアルタイムベクトル検索GA]] を参照。

---

# 原文（AWS What's New 全文）

Today, AWS announces the general availability of vector search for Amazon DynamoDB, a new feature to index and search vectors in real time. As vector datasets grow into the billions or trillions, vector search at scale traditionally trades off search speed, scale, and accuracy: latency climbs with vector count unless you accept lower recall or throughput. DynamoDB now supports native vector search with single-digit millisecond latency at 99%+ recall and is designed for any scale, even trillions of vectors.

With DynamoDB vector search, you store vector embeddings alongside your other attributes and generate them using a model of your choice, including models available on Amazon Bedrock. You create a vector index and run approximate nearest neighbor searches, pick the vector index partition key to scale, and filter on attributes to scope results. You get the same serverless benefits you rely on today: zero infrastructure management, zero downtime, zero maintenance windows, and pay for only what you use. You can already use DynamoDB to store memory for AI agents, and with vector search you can now add semantic retrieval over that memory for agentic grounding, along with product similarity search, personalized advertising, retrieval augmented generation, and recommendation systems, with predictable performance.

To learn more, visit the [AWS News blog](https://aws.amazon.com/blogs/aws/amazon-dynamodb-now-supports-real-time-vector-search-at-any-scale), [Amazon DynamoDB product page](https://aws.amazon.com/dynamodb/), and [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/VectorSearch.html).

DynamoDB vector search is available in all commercial AWS Regions and AWS GovCloud (US) Regions.
