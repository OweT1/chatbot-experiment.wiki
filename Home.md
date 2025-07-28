# Background / Motivations

Started this project at the start of December 2024 / January 2025 to create a RAG pipeline using Shopee's refund policy as a document.
Later on in May/June 2025, I was motivated to create a working interface so that people could use the application. Wanted to not just be a Chatbot for shopee policies, but also to include other profiles, such as general, etc.

# Project State
Currently still in development, though not in active development.
Finished up 3 out of the 4 intended profiles, remaining one is Research, which I plan to complete in the future. It will be something like a Research Agent tailored for a specific use case (to be determined in the future)

# Evaluations
No fixed Evaluations metrics currently, but some of the metrics considered were based on how the response would fit the previous query / the entire conversation history, or perhaps whether the chunks of information received were actually relevant to the user query. These may work as some metrics, but ultimately whether the response is good or not can be rather subjective. Hence, another way to evaluate could be through the use of human feedback, where the user can feedback to us whether the response provided by the LLM was good and answers the query. These feedback could then perhaps be used to fine-tune our model (via RLHF), so that our model will be fine-tuned and better able to answer user queries in the future.

# Others / Remarks
NA