# Advanced RAG

✏️ **Page Contributors**: Khoi Tran Dang

🕛 **Creation date**: 26/06/2024

📥 **Last Update**: 01/07/2024


RAG is continuously evolving, and many new methods are born from both the development communities and the research communities. Naive RAG refers to the initial and most basic methodology of RAG, that we discussed in [Introduction to RAG](./Introducing-RAG). As a reminder, Naive RAG follows core processes of indexing, retrieval and generation. In literature, it can also be called Retrieve-Read framework. 

## Naive RAG limitations 

Challenges in **Retrieval** - _The retrieval process is not good enough?_: 
- Low precision: bad retrieval can lead to hallucinations or « mid-air drop».
- Low recall: fail to retrieve all relevant chunks, leading to not comprehensive responses.

Challenges in **Augmentation & Generation** - _Once retrieved, how to combine query+context for better generation?_:
- Bad integration of context to prompt can lead to <ins>lack-coherence</ins> output
- <ins>Redundancy and repetition</ins> of retrieved context 
- <ins>What weight</ins> given to each retrieved passages
- Effect of <ins>different writing styles/tones</ins> on the output consistency
- <ins>Overly mimicking</ins> and not summarizing retrieved context
- Answer not relevant to retrieved context 
- Potential toxicity and bias


## How to improve Naive RAG - Advanced RAG? 

Advanced RAG addresses Naive RAG limitations by introducing pre-retrieval, retrieval, and post-retrieval optimizations, as well as advanced augmentation and generation methods. 

> A comprehensive survey comparing techniques in Naive RAG and Advanced RAG: [Retrieval-Augmented Generation for Large Language Models: A Survey | 2023 | Gao et al. ](https://arxiv.org/abs/2005.11401)

## Overview of different advanced RAG techniques 

There are plenty amazing blogs writing about these techniques with great illustrations: 
- [How to improve RAG results in your LLM apps: from basics to advanced | by Guodong (Troy) Zhao | Bootcamp (uxdesign.cc)](https://bootcamp.uxdesign.cc/how-to-improve-rag-results-in-your-llm-apps-from-basics-to-advanced-822818014144)  
- [Advanced RAG Techniques: an Illustrated Overview | by IVAN ILIN | Towards AI](https://pub.towardsai.net/advanced-rag-techniques-an-illustrated-overview-04d193d8fec6)

A summary of these methods and concepts is presented in the following tables.

| **Stage**            | **Method Family**             | **Objective**                                              | **Methods**                                                                                                                            |
|----------------------|-------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Pre-Retrieval**    | **Data Preparation**          | Enhancing data granularity                                 | Data Parsing <br> Data Cleaning/Transformation <br> Data Loading <br> Knowledge Graph [NebulaGraph](https://www.nebula-graph.io/posts/graph-RAG) [Edge et al., 2024](https://arxiv.org/abs/2404.16130)                                        |
|                      | **Chunking Optimization**     | Breaking data into optimal chunks for downstream tasks     | Five Levels of Chunking [YouTube Video](https://www.youtube.com/watch?v=8OJC21T2SL4) <br> Other Chunking Strategies <br> Adjusting Chunk/Overlap Size [Theja, 2024](https://www.llamaindex.ai/blog/evaluating-the-ideal-chunk-size-for-a-rag-system-using-llamaindex-6207e5d3fec5) <br> Metadata Attachment            |
|                      | **Embedding Optimization**    | Better data representation and alignment                   | Choosing Embedding Models [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) <br> Fine-tuning Embedding Models                                                                       |
|                      | **Indexing Structure**        | Creating efficient structures for data indexing and retrieval | Choosing Type of Indexing [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/module_guides/indexing/index_guide/) <br> Choosing Vector Database [Chroma](https://github.com/chroma-core/chroma) [Weaviate](https://github.com/weaviate/weaviate) [Milvus](https://github.com/milvus-io/milvus) [PgVector](https://github.com/pgvector/pgvector)                                                          |
|                      | **Query Transformation**      | Modifying queries for improved retrieval performance       | Rephrasing <br> Hyde [Gao et al., 2022](https://arxiv.org/abs/2212.10496) <br> Query2doc [Wang et al., 2023](https://arxiv.org/abs/2303.07678) <br> StepBack Prompting [Zheng et al., 2023](https://arxiv.org/abs/2310.06117) <br> RQ-RAG [Chan et al., 2024](https://arxiv.org/abs/2404.00610)                                       |
|                      | **Query Expansion**           | Expanding queries for better query understanding           | Subqueries [Zhou et al., 2022](https://arxiv.org/abs/2205.10625) <br> Multi-queries [Raudaschl, 2023](https://towardsdatascience.com/forget-rag-the-future-is-rag-fusion-1147298d8ad1) <br> CoVe [Dhuliawala et al., 2023](https://arxiv.org/abs/2309.11495)                                                                              |
|                      | **Query Routing**             | Routing to different data sources/pipelines based on the query intent | Logical routers <br> Natural language routers                                                                                        |
| **Retrieval**        | **Advanced Retrieval Strategies** | Implementing sophisticated methods to improve retrieval  | Hybrid Search [Advanced RAG Illustration](https://pub.towardsai.net/advanced-rag-techniques-an-illustrated-overview-04d193d8fec6) <br> Sentence Window [Advanced RAG Illustration](https://pub.towardsai.net/advanced-rag-techniques-an-illustrated-overview-04d193d8fec6) <br> Auto Merging [Advanced RAG Illustration](https://pub.towardsai.net/advanced-rag-techniques-an-illustrated-overview-04d193d8fec6) <br> Hierarchical Index [Advanced RAG Illustration](https://pub.towardsai.net/advanced-rag-techniques-an-illustrated-overview-04d193d8fec6) <br> Document summaries lookup [Document Summary Index](https://docs.llamaindex.ai/en/stable/examples/index_structs/doc_summary/DocSummary/) |
|                      | **Metadata Filtering**        | Filtering data based on metadata to enhance relevance      | Metadata Filtering                                                                                                                     |
|                      | **FT Retriever**              | Utilizing fine-tuned models for specific retrieval tasks   | FT Retriever                                                                                                                           |
| **Post-Retrieval**   | **Reranking**                 | Reordering retrieved items to prioritize relevance         | Rule-based Reranking <br> Cross Encoders [Reranking Types](https://www.rungalileo.io/blog/mastering-rag-how-to-select-a-reranking-model) <br> Multi-vector [Santhanam et al., 2021](https://arxiv.org/abs/2112.01488) [Reranking Types](https://www.rungalileo.io/blog/mastering-rag-how-to-select-a-reranking-model) <br> LLMRerank [Reranking Types](https://www.rungalileo.io/blog/mastering-rag-how-to-select-a-reranking-model)                                      |
|                      | **Reordering**                | Adjusting the order of retrieved items within the context for better generation | Reverse <br> LongContext Reordering [Liu et al., 2024](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00692/120236/Lost-in-the-Middle-How-Language-Models-Use-Long)                                                                                    |
|                      | **Information Compression**   | Summarizing information for efficiency and eliminating redundancies | LLM Lingua [Jiang et al., 2023](https://arxiv.org/abs/2310.05736) <br> Selective Context [Li, 2023](https://arxiv.org/abs/2304.12102) <br> Recomp [Xu et al., 2023](https://arxiv.org/abs/2310.04408) <br> LLM Critique                                                       |

> Advanced RAG methods: pre-retrieval, retrieval, post-retrieval


| **Stage**            | **Method Family**             | **Objective**                                              | **Methods**                                                                                                                            |
|----------------------|-------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Augmentation**     | **Direct Concatenation**      | Concatenating retrieved chunks as the context              | Concatenation                                                                                                                          |
|                      | **Iterative Retrieval**       | Continuously retrieve-generate N-times for refinement      | ITER-RETGEN [Shao et al., 2023](https://arxiv.org/abs/2305.15294)                                                                      |
|                      | **Adaptive Retrieval**        | Dynamically determine when to retrieve and when to return the response | Flare [Jiang et al., 2023](https://arxiv.org/abs/2305.06983) <br> Self RAG [Asai et al., 2023](https://arxiv.org/abs/2310.11511) <br> Corrective RAG [Yan et al., 2024](https://arxiv.org/abs/2401.15884) |
|                      | **Recursive Retrieval**       | Employing recursive techniques to deepen the retrieval process | ToC [Kim et al., 2023](https://arxiv.org/abs/2310.14696) <br> IRCoT [Trivedi et al., 2022](https://arxiv.org/abs/2212.10509)                                                 |
| **Generation**       | **Prompting**                 | Guiding the language model to produce desired outputs      | Standard Prompting <br> Few Shot Prompting <br> XoT Prompt [Ding et al., 2023](https://arxiv.org/abs/2311.04254)                                                              |
|                      | **Response Synthesis**        | Combining retrieved information into coherent responses    | Compact [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/module_guides/querying/response_synthesizers/) <br> Refine [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/module_guides/querying/response_synthesizers/) <br> Tree-Summarize [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/module_guides/querying/response_synthesizers/) |
|                      | **Fine-Tuning LLM**           | Improving model performance through targeted adjustments   | Supervised FT <br> Reinforcement Learning <br> Dual FT                                                                                  |

> Advanced RAG methods: Augmentation and Generation

It is worth noting that some methods in Tables [Pre-Retrieval, Retrieval, Post-Retrieval](#table:pre_retrieval_retrieval_post_retrieval) and [Augmentation and Generation](#table:augmentation_generation) can span multiple stages but are placed in specific categories according to their primary objectives.

Additionally, there are techniques not included in the tables that provide overarching safety, performance, and reliability features. These techniques involve complex multi-stage processes or are broad frameworks rather than discrete methods:

- **Agentic RAG**: Uses LLM-powered knowledge workers, or agents, to manage and refine the retrieval-augmented generation process. These agents perform tasks such as retrieving relevant information, optimizing retrieval strategies, and interacting with external APIs. They dynamically ingest, process, and modify data, using reasoning loops to decide the sequence and parameters for tool usage, ensuring better overall performance and adaptability.
- **Guardrails (e.g., NeMo-Guardrails [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails), Llama Guard [Llama Guard](https://arxiv.org/abs/2312.06674))**: Implement safety measures to prevent harmful or unintended outputs, enhancing the reliability and safety of AI systems. These guardrails control the output of language models by avoiding sensitive topics, maintaining specific dialogue styles, categorizing and filtering content based on predefined criteria, and ensuring compliance with safety regulations.
- **Citations**: Various citation methods (inline, per sentence, per response, etc.) to indicate the source of supported claims within the generated text.
- **Conversational memory**: Various strategies to help the chatbot retain context from previous conversations, despite limitations in the context window or the LLM's capacity to handle large volumes of text. This can involve using short or deep memories, storing entire conversations or summarized versions, and extracting key entities.
- **Interactive Retrieval**: Implementing user feedback loops where the system iteratively refines its search based on user interactions.
- **Monitoring**: Continuously evaluating the system's performance, including the factual accuracy of answers, to ensure reliability and trustworthiness.

## Further read

- [Eibich, Matouš, Shivay Nagpal, and Alexander Fred-Ojala. "ARAGOG: Advanced RAG Output Grading." arXiv preprint arXiv:2404.01037 (2024).](https://arxiv.org/abs/2404.01037)

<p style="text-align:left;">

[&#8592; Previous: Introduction to RAG](Introducing-RAG)

<span style="float:right;">

[Next:  &#8594;](Multimodal-RAG)

</span>
</p>