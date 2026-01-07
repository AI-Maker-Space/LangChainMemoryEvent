<p align = "center" draggable="false" ><img src="https://github.com/AI-Maker-Space/LLM-Dev-101/assets/37101144/d1343317-fa2f-41e1-8af1-1dbb18399719" 
     width="200px"
     height="auto"/>
</p>

# AI Makerspace - LangChain Memory Event

## What is Agent Memory?

**Agent Memory** refers to the systems that allow AI agents to retain and recall information across interactions. Memory is crucial because it enables agents to remember previous conversations, learn from feedback, and adapt to user preferences over time.

Think of Memory as the cognitive architecture that helps agents:
- Maintain conversation context within sessions
- Remember user preferences across sessions
- Retrieve facts by meaning, not just keywords
- Learn from past successful interactions
- Improve their own instructions over time

## About This Workshop

This hands-on workshop explores the five types of memory in modern AI agents through LangChain and LangGraph. You'll learn to implement memory systems based on the **CoALA (Cognitive Architectures for Language Agents)** framework.

### What You'll Learn

Through practical examples in the `memory_notebook.ipynb`, you'll explore five critical types of agent memory:

1. **Short-Term Memory** - Maintain conversation context within a single thread using checkpointing
2. **Long-Term Memory** - Store user preferences and data across different conversation sessions
3. **Semantic Memory** - Retrieve facts based on meaning using embeddings and vector search
4. **Episodic Memory** - Learn from past experiences through few-shot example prompting
5. **Procedural Memory** - Enable agents to improve their own instructions through reflection

### Why This Matters

As AI agents tackle more complex tasks with numerous user interactions, memory becomes essential for:
- **Personalization** - Remembering user preferences and context
- **Efficiency** - Avoiding repetitive questions and building on prior knowledge
- **Learning** - Improving agent behavior based on feedback
- **User Experience** - Creating coherent, context-aware conversations

Whether you're building chatbots, AI assistants, or autonomous agents, these memory techniques are fundamental for creating intelligent, adaptive systems.

## Setup Instructions

### 1. Install Dependencies

```bash
uv sync
```

### 2. Get Started

Open the `memory_notebook.ipynb` file and follow along with the interactive examples. Each section demonstrates a different type of memory with practical, real-world scenarios.

You'll need an OpenAI API key - the notebook will prompt you to enter it when you run the first cells.

## Workshop Structure

The notebook is organized into focused sections, each building your understanding of agent memory:

- **Setup & Configuration** - API keys and environment preparation
- **Short-Term Memory** - Thread-scoped checkpointing with `MemorySaver`
- **Long-Term Memory** - Cross-thread persistence with `InMemoryStore`
- **Semantic Memory** - Embedding-based retrieval with `store.search()`
- **Episodic Memory** - Few-shot learning from past interactions
- **Procedural Memory** - Self-modifying prompts through reflection
- **Unified Agent** - Combining all five memory types

## Key Takeaways

By completing this workshop, you'll understand how to:
- Implement all five types of agent memory in LangGraph
- Use checkpointers for conversation persistence
- Configure stores with semantic search capabilities
- Build agents that learn and improve from interactions
- Design memory architectures for production AI systems

Start your journey into intelligent agent development by opening the notebook and exploring these essential memory mechanisms!

