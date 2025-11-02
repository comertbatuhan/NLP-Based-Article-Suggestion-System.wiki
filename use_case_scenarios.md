# Use Case: Searching Research Papers by Keywords and Abstracts
Use Case Name: Search and Retrieve Articles

Primary Actor: Researcher / Student / User

Secondary Actors: OpenAlex API, NLP Module

### Goal:
To enable the user to search for relevant academic papers by entering multiple keywords and abstracts, view results in three formats (raw, NLP-based, API-based), and analyze differences between retrieval methods.

### Preconditions:
- The user has access to the web application.
- The OpenAlex API and NLP modules are connected and functioning.

## Main Flow:

1- The user opens the Article Suggestion System interface.

2- The user enters one or more keywords (e.g., “transformer models”, “text similarity”).

3- The user pastes one or more abstracts for reference.

4- The user optionally selects a date range.

5- The user clicks Search.

6- The system sends a query to OpenAlex API using the entered keywords.

7- The system retrieves the top 20 results from OpenAlex.

8- The system displays three tabs in the results modal:

OpenAlex: raw API results (title, authors, abstract, link)

OpenAI (API-based): re-ranked results based on semantic similarity using GPT embeddings OR via chat interface

NLP-based: re-ranked results using a traditional NLP technique (e.g., TF-IDF cosine similarity or BERT embeddings)

9- The user reviews and compares results across tabs.

## Alternative Flows:

A1: The user clicks Reset, clearing all input fields.

A2: The OpenAlex API request fails — the system shows an error message (“Unable to retrieve articles. Please try again later.”).

A3: If fewer than 20 results are found, only available results are displayed.