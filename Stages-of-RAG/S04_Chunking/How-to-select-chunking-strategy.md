# How to select chunking strategies?

✏️ **Page Contributors**: Khoi Tran Dang

🕛 **Creation date**: 25/06/2024

📥 **Last Update**: 25/06/2024


## Goal of chunking 

As Gred Kamradt said [here](https://www.youtube.com/watch?v=8OJC21T2SL4), the goal of chunking is to _**prepare your data for anticipated tasks**_, and the right question to ask is _**"What is the optimal way for me to pass data my language model needs for its tasks?"**_.

## Initial insights 

Chunking strategies and its effectiveness depends on the dataset and the use case. Thus, _for some initial insights_, it might be important to consider:
- What is the data you work on? 
    - long documents like articles, short messages, uniform structure or not?
- What is your use case?
    -  Fact checking? Question Answering? Summarization? ...
- What is the average length and complexity of the queries?
    - the length of chunk for better alignment with the query (and then better retrieval)

- What is your embedding model (and its token capacity)? 
    - what chunk size is best suitable for that embedding model?
- What is the length of the LLM Context window? 
    - what are the number of retrieved chunks to pass into the LLM, which limits the chunk size?


- (Extra) Do you want to tailor different chunking strategy for different document structure? Do you have the budget for its implementation and also its maintenance?

## Example of insights based on document structure
Depending on the use case, document may have consistent and uniform structure or not. Below shown **an example of a guideline** to determine the chunking strategy based on the document structure degree. 

> A discusson on chunking approach by document structure is given here: [Developing a RAG solution - Chunking phase - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase). To note that this is not true for all case, but just an example of insight from which we may want to start.

## Important notes 

- There is no optimal way for all cases and you can combine different chunking methods if you have multiple downstream tasks.
- It is important to compare quantitatively different strategies with different parameters tuning if possible. 
- In contrast, depending on your budget, it might not be the first thing you want to optimize within the RAG workflow. 

## (Extra) Evaluate chunking effectiveness and parameters tuning

Each strategy has parameters that can affect the effectiveness of chunking. 

The most common parameter to adjust is the chunk size. Typically, you measure both retrieval and generation performance in relation to your chunking strategy and its parameters. The evaluation metrics may vary depending on your specific objectives. 

Examples of such workflows:

- [Evaluating the Ideal Chunk Size for a RAG System using LlamaIndex — LlamaIndex, Data Framework for LLM Applications](https://www.llamaindex.ai/blog/evaluating-the-ideal-chunk-size-for-a-rag-system-using-llamaindex-6207e5d3fec5)

- [Optimizing RAG with Advanced Chunking Techniques (antematter.io)](https://antematter.io/blogs/optimizing-rag-advanced-chunking-techniques-study)
- [Mastering RAG: Advanced Chunking Techniques for LLM Applications - Galileo (rungalileo.io)](https://www.rungalileo.io/blog/mastering-rag-advanced-chunking-techniques-for-llm-applications)

<p style="text-align:left;">

[&#8592; Previous: S4_Chunking](chunking-strategies)

<span style="float:right;">

[Next: S5_Embedding &#8594;](S05_Embedding)

</span>
</p>



