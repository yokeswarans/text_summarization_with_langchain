# Text Summarization with LangChain

Three ways to summarize a document with an LLM, compared on the same 7-page PDF: **Stuff**, **Map Reduce** and **Refine**. Built with LangChain and Groq (`openai/gpt-oss-120b`).

![Comparison of LLM calls for the three chains](linkedin_carousel/slide_1.png)

## The three chains

| Chain | How it works | LLM calls for this PDF | Best for |
|---|---|---|---|
| **Stuff** | Puts every page into one prompt | 1 | Short documents |
| **Map Reduce** | Summarizes each chunk, then combines the summaries | 14 or more | Long documents, when speed matters |
| **Refine** | Updates one summary, chunk by chunk | 13 | Long documents, when order matters |

Map Reduce and Refine split the PDF into 13 chunks of up to 2,000 characters each.

| Stuff | Map Reduce | Refine |
|---|---|---|
| ![Stuff chain](linkedin_carousel/slide_2.png) | ![Map Reduce chain](linkedin_carousel/slide_3.png) | ![Refine chain](linkedin_carousel/slide_4.png) |

## What's in the notebook

`textsummarizer.ipynb` covers:

1. Basic summarization with chat messages
2. A prompt template that summarizes a speech and translates it into another language (Tamil in the example)
3. The Stuff, Map Reduce and Refine chains, each with a flow diagram

## Setup

You need Python 3.11 and a [Groq API key](https://console.groq.com/keys).

1. Clone the repository:

   ```bash
   git clone https://github.com/yokeswarans/text_summarization_with_langchain.git
   cd text_summarization_with_langchain
   ```

2. Install the packages:

   ```bash
   pip install langchain-classic langchain-community langchain-core langchain-groq langchain-text-splitters pypdf python-dotenv transformers notebook
   ```

3. Create a `.env` file in the project folder:

   ```text
   GROQ_API_KEY=your_key_here
   ```

   `.env` is listed in `.gitignore`, so your key stays out of Git.

4. Open the notebook and run the cells from top to bottom:

   ```bash
   jupyter notebook textsummarizer.ipynb
   ```

The Refine chain can take a couple of minutes, because each call waits for the previous one.

## Project files

| File | Description |
|---|---|
| `textsummarizer.ipynb` | The notebook with all the code |
| `apjspeech.pdf` | Sample document: Dr. A. P. J. Abdul Kalam's departing speech |
| `linkedin_carousel/` | Slides comparing the three chains (PDF and PNG) |
