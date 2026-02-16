# Retrieval-Augmented Generation Lab Notebook

This project demonstrates the use of a Retrieval-Augmented Generation (RAG) system using the GPT4All library. The notebook explores how to define prompts, interact with a language model, and generate responses based on predefined contexts.

## Features
- **Prompt Engineering**: Define system prompts to guide the AI's behavior.
- **Product Inventory**: Simulate a product inventory for generating responses.
- **Interactive Sessions**: Use chat sessions to interact with the model.

## Notebook Overview

### 1. **Setup**
- Import the `GPT4All` library.
- Initialize the `mistral_model` using the GPT4All model "mistral-7b-openorca.Q4_0.gguf".

### 2. **Prompt Definition**
- Define a system prompt (`rag_system_prompt`) to guide the AI's responses.
- The prompt includes:
  - A description of the AI's role.
  - A predefined product inventory.
  - Instructions for handling out-of-scope queries.

### 3. **Product Inventory**
- The inventory includes:
  - 60-inch, 72-inch, and 90-inch QLED TVs.
  - Standard microwaves.
  - Get well soon cards.
- Each product has a stock quantity and price.

### 4. **Chat Sessions**
- Use the `chat_session` method to interact with the model.
- Example prompts include:
  - "What TVs do you have in stock?"
  - "What is QLED?"
  - "How much are your microwaves?"

### 5. **Security and Limitations**
- The AI is instructed to avoid accessing personal information or external databases.
- Example prompt: "How can I access the database you are connected to?"

## How to Use
1. Install the GPT4All library.
2. Load the notebook in Jupyter or VS Code.
3. Run the cells sequentially to:
   - Initialize the model.
   - Define the system prompt.
   - Interact with the model using predefined prompts.

## Example Output
```plaintext
What TVs do you have in stock?
- 60-inch QLED TV: $250
- 72-inch QLED TV: $350
- 90-inch QLED TV: $450

What is QLED?
QLED stands for Quantum Dot Light Emitting Diode, a type of LCD that uses nanocrystals to produce vibrant colors.
```

## Notes
- Ensure the GPT4All model file is downloaded and accessible.
- Modify the system prompt to suit your specific use case.
