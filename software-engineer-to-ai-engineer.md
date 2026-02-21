# Software Engineering to AI Engineering

Reference: https://www.youtube.com/watch?v=-Qt279gpemQ



## Good Understanding of Software Fundamentals:

- Building and deploying APIs
- Handling asynchronous programming
- Working with Docker
- Understanding cloud infrastructure 
- Writing unit & integration tests
- Designing systems that don't fail easily

### Need to understand:

- Distributed systems & model latency
- Token limits
- Costs that unexpectedly increase
- Unpredictible outputs
- Retries
- Caching
- Handle failures
- Debug production issues



## Building Mental model of How LLM Behave:

### Need to understand:

- What tokens are?
- Why models think in tokens instead of words?
- Why prompt length matter?
- What happens when you hit context limits?
- Why same prompts often generate different results?
- How *temperature* affects randomness?
  - *Temperature* controls the randomness, creativity, and predictability of generated text
- What every model is good at?  When models break?



### Building intuition:

1. Pick an LLM model and try the same ambiguous prompt 20 times. Each time try with different temperature.
2. See what output you get each time.  Push the context window until it break
3. Track the token usage and latency

The purpose of this exercise is to train yourself to foresee different kinds of issues that can come up in production.



## Calling Models from Code:

- Treat model APIs like unreliable external services

### Think through:

- adding retries with exponential backoffs
- set proper timeouts
- handle errors gracefully
- log inputs and outputs so you can debug issues later
- think about fallback
  - What happens if the primary model is unavailable?

### Project

- Build a API endpoint, using FastApi or Flask that call a model
- The endpoint validates the input, returns structured responses, handles failures, and handle responses when the model call fails.
- *Fireworks* is great for open-source models

### Prompting

- Prompting is building an interface between your app and a probablistic system
- The interface needs to be predictable, testable, and robust.
- Use structured outputs. Make the model return valid json each time.
- Explicity define:
  - What the model should do when it is uncertain?
  - When input is invalid?
  - When the task cannot be completed?
- If the model breaks when the prompt changes slightly, the model is not production ready. If the model only works for prompts that have been tested, the model will fail in prod.
- Treat prompts like piece of code.  Put them in codebase, version control them, and write tests for those prompts.
  - This ensures that when prompts change, we can verify that the model still works



## Retrieval Augmented Generation (RAG):

- Why are RAGs necessary for most of the LLMs?
  - They typically have knowledge cutoffs and don't have access to internal data. This is where RAGs can retrieve relavant data from an internal dataset so that the model has complete data and does not hallucinate.

### What to learn:

- **Chunking**
  - How to split documents matters - too large and you waste the context; too small and you're losing the meaning
  - Different data types need different *chunking* strategies 
- **Retrieval Methods**
  - *Embeddings-based search* vs *keyword search*
  - When to use those?  When to use hybrid approaches?
  - *Embeddings* are great for semantic similarity
  - *Keyword search* are great for exact terms, ids, and names
- **Latency**
  - Retrieval + Generation = Latency
  - Pick one *embedding* model and learn it well
  - Learn *vector database* such as Qdrant, weaviate, and Pinecone
  - Use *LangChain* or *LlamaIndex* if needed. Do not rely on the m blindly
  - You should be able to explain why a specific chunk was retrieved

### Project

- Take a set of documents
- Chunk, embed, and store them
- Retrieve relevant context
- Compare outputs with and without *retrieval*



## Tool Calling & Agents

### Tool Calling means:

- Model can call APIs, run functions, query databases, or trigger workflows
- This is where things break most often
- Understand:
  - Tool Schemas
  - Argument validation
  - Failure handling
  - Guardrails

#### Project

- Build an agent that can call at least two tools
- Validate everything before execution
- Handle failures gracefully
- Make it reliable
- Next, move with the multi-step workflows

#### What to learn:

- State machines
- Planning vs execution
- Memory management
- Observability
  - *AI Agents often do the wrong thing confidently*
  - Build observability early on
- Use frameworks like *LangChain*, *CrewAI*, or *AutogenAI*. However, focus on patterns and not just tools.



## Evaluation, Deployment, & Cost Control

### Things to do:

- Build evaluation datasets
- Run regression tests on prompts
- Track latency, cost, and error rates
- Setup alerts
- Optimize costs
- Cache aggressively
- Batch requests
- Use smaller models where possible

If you can save a company 30% on inference costs without hurting quality, you become a very valuable AI engineer.



## Fine-Tuning

- Only do this when you have a very clear reason to



## Additional Notes

- Build a solid project that shows measurable improvements.
- Ensure that your portfolio projects should have at least 2 - 3 production grade projects.
- Things to add:
  - Architecture diagrams
  - Discuss tradeoffs
  - Talk about what broke?
  - How you fixed it?

