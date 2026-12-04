---
title: "A Mechanism-Driven Memory Estimation Model for Redis Vector Indexes"
collection: publications
category: manuscripts
permalink: /publication/redis-memory-modeling
excerpt: "A Mechanism-Driven Memory Estimation Model for Redis Vector Indexes"
date: 2026-12-03
venue: "Preprint"
paperurl: "https://username.github.io/files/Redis_Memory_Estimation_20261203.pdf"
citation: 'Jiangbo Qiu (2026). A Mechanism-Driven Memory Estimation Model for Redis Vector Indexes. Preprint.'
---

## Abstract

Vector similarity search is widely used in modern
artificial intelligence applications, including semantic search and
retrieval-augmented generation (RAG). Redis supports vector
similarity search through FLAT and Hierarchical Navigable
Small World (HNSW) indexes. However, accurately estimating
their memory consumption remains challenging due to internal
data structures, memory allocation mechanisms, and indexing
overhead. This paper presents a mechanism-driven analytical
model for estimating the memory consumption of Redis vector
indexes. The proposed model examines three major components:
Redis Hash storage, VecSim indexing structures, and RediSearch
document management. By incorporating jemalloc size-class
rounding, block-based vector allocation, bidirectional mappings,
and HNSW graph structures, the model provides mathematical
estimates of memory consumption for both FLAT and HNSW
indexes. We design a series of experiments across different
dataset sizes, vector dimensions, and indexing configurations
to validate the analytical predictions against measured Redis
memory consumption. We further examine the assumptions and
limitations of the proposed model, including implementation-
dependent allocation behavior and memory overhead not ex-
plicitly captured by the analytical formulation. This study aims
to provide an interpretable and reproducible framework for
understanding and predicting the memory requirements of Redis
vector indexing.

## Resources

- [Redis Index Memory Estimation V1.0)](/files/Redis_Memory_Estimation_20261203.pdf)
- [Redis Index Memory Estimation V1.1)](/files/Redis_Memory_Estimation_20261204.pdf)

## Publication Status

Preprint — Version 1.0

This manuscript has not yet undergone formal peer review.
