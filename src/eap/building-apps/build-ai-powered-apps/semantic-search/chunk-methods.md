---
summary: Chunk methods in ODC set which passages a semantic search returns. Learn how to choose a method and how chunk size and overlap affect results.
tags:
  - AI
  - Best Practices
  - Optimization
guid: fdfda10e-c4af-49f4-a8ad-1b7fab45a6ac
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
isautopublish: true
outsystems-tools:
  - odc studio
  - odc portal
audience:
  - Architect
  - Developer
  - Tech lead
coverage-type:
  - remember
  - understand
  - evaluate
content-type:
  - conceptual
topic:
  - choose-chunking-strategy
---

# Chunk methods in ODC

A semantic search returns chunks of your content, so the way the platform splits the content sets which passages an agent or app receives. A chunk method defines how the platform splits content into chunks before it generates embeddings. You set a chunk method for each searchable attribute in ODC Studio, where the setting is labeled **Chunking Method**, and for each knowledge base in the ODC Portal.

## Choose a chunk method

Match the chunk method to the structure of your content and to the questions that users ask. For text attributes and File attributes, you can change the method later, and the platform reindexes every existing record. For a knowledge base, you set the method when you create the knowledge base and can't change it afterward, so choose it before you create the knowledge base.

The following table shows the content that each method fits and how it splits content.

| Method | Fits | How it splits content |
| --- | --- | --- |
| **Smart** | Documents with mixed or inconsistent structure | For text attributes, uses recursive chunking with default separators. For files, follows the structure of the document, such as headings and tables. |
| **Fixed-size** | Large, uniform documents where a chunk can end mid-sentence | Splits at a fixed number of characters, with an overlap between adjacent chunks. |
| **Recursive** | Large documents where chunks end at separators, such as paragraph breaks | Splits at a prioritized list of separators until each chunk fits the chunk size, with an overlap between adjacent chunks. |
| **Sentence-based** | Text where individual sentences carry a complete meaning | Groups a set number of sentences into each chunk, within a maximum number of characters and an overlap. |
| **By page** | Documents where each page stands alone, such as slide decks | Creates one chunk for each page. |
| **By paragraph** | Documents where each paragraph carries a complete idea | Creates one chunk for each paragraph or other content item, such as a table. |
| **By section-header** | Documents with a clear heading structure | Creates one chunk for each section, from one section header to the next. |
| **None** | Documents shorter than the maximum chunk length | Keeps the text as a single chunk, up to 8192 characters. The platform discards the text beyond that maximum. |

## Chunk method availability

Text attributes, File attributes, and knowledge bases each offer a different set of chunk methods. The following table shows which methods each one offers.

| Method | Text attributes | File attributes | Knowledge bases |
| --- | --- | --- | --- |
| **Smart** | Yes, default | Yes, default | Yes |
| **Fixed-size** | Yes | Yes | Yes |
| **Recursive** | Yes | Yes | Yes |
| **Sentence-based** | Yes | No | No |
| **By page** | No | Yes | Yes |
| **By paragraph** | No | Yes | Yes |
| **By section-header** | No | Yes | Yes |
| **None** | Yes | Yes | Yes |

## Chunk method parameters

The parameters of a chunk method set the number of sentences in each chunk, the size of each chunk, the overlap between adjacent chunks, and the separators where chunks split. In ODC Studio, you set them in the **Select searchable attributes** dialog after you choose the method. The Smart and None methods have no parameters. The following table shows each parameter, the methods that use it, its default value, and its rules.

| Parameter | Methods | Default | Rules |
| --- | --- | --- | --- |
| **Sentences per Chunk** | Sentence-based | 1 | Groups this number of sentences into each chunk, within the chunk size. |
| **Chunk Size** | Fixed-size, Recursive, Sentence-based, By page, By paragraph, By section-header | 1000 characters | For By page, By paragraph, and By section-header, sets the maximum length of a chunk. |
| **Chunk Overlap** | Fixed-size, Recursive, Sentence-based | 200 characters | Must be smaller than the chunk size. |
| **Separators** | Recursive | `"\n\n", "\n", " ", ""` | A comma-separated list of quoted strings, in priority order. The default list holds a blank line, a line break, a space, and an empty string. |

## Chunk size and overlap

The chunk size and the overlap set how much text each search result carries, and they affect the relevance of the results in the following ways:

* **Chunks that are too large** return broadly relevant content that includes noise, which makes it harder for an AI model to identify the precise answer.
* **Chunks that are too small** return precise content that can lack the context needed for a coherent answer.
* **Overlap** between adjacent chunks keeps content at chunk boundaries from being lost.

Size the chunks to hold the passage that answers a typical question about your content. Keep the default values for a first test with your own content and queries, then adjust them based on the results:

* If results contain the answer together with unrelated text, reduce the chunk size.
* If results cut off an answer or miss the context around it, increase the chunk size or the overlap.

The By page, By paragraph, and By section-header methods split content at the structure of the document. The platform splits a page, paragraph, or section that's longer than the chunk size into several chunks, without overlap. To keep each section in one result, set the chunk size above the length of your typical section. In a file format without pages, such as plain text, By page treats the whole document as one page, so the chunk size alone sets where the chunks split.
