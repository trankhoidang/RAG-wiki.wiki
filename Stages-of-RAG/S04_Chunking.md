# Chunking for RAG

:pencil2:️ **Page Contributors**: Khoi Tran Dang

:clock12: **Creation date**: 25/06/2024

:inbox_tray: **Last Update**: 10/07/2024

## What is chunking and why is it important in RAG?

In almost every cases, chunking refers to **text splitting**. Given a big text document, one might want to break the document into smaller text chunks/pieces. These chunks are then embedded into vectors, and these vectors are used for similarity comparison with the user query. The most similar vectors are retrieved and used as the context of the generative LLM.

![chunking](assets/rag/RAG-chunking.png)

> Illustration of simple chunking in RAG

The intuition behind chunking comes in **two-folds**:

- Compared to the hold document, chunks are more subject-targeted and can align better with the query, hence improving retrieval accuracy. Also, providing small, pertinent chunks and removing information that isn't useful can help the LLM generating without confusion.
- Compared to the hold document, chunks are less costly, and are easier to fit in the limited context window of the LLM. Although this is currently a challenge, it is becoming less critical with the development of larger and more advanced LLMs.

## Further reading

- A simple strategy for chunking is to split document into **fixed-size** chunks, which is easy to implement. However, it might not be a good solution depending on the use case. For more information, please check [Different chunking strategies](chunking-strategies)
- Chunking strategies and its effectiveness depends on the dataset and the use case. Thus, choosing the right chunking strategy with its corresponding parameters is an essential subject. For more information, please check [How to select chunking strategy for RAG](How-to-select-chunking-strategy).

[← Previous: S03_Data Cleaning](S03_Data-Cleaning)

[<span dir="">Next: S05_Embedding →</span>](S05_Embedding)