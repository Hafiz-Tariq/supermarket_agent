# Campus Mart Customer Assistant

Name: Hafiz Tariq
Roll Number: ADD_ROLL_NUMBER
Class: ADD_CLASS

A small customer assistant for Campus Mart supermarket. It answers two kinds of
questions:

- Store rules (returns, refunds, opening hours, delivery, payment, loyalty,
  damaged items) come from `data/store_policy.txt` using a RAG tool
  (`search_policy`).
- Live stock and price questions come from the MCP tool `check_stock`, served by
  `stock_server.py`.
- If neither tool can answer, the agent replies with:
  `I don't know. Please ask at the customer counter.`

## Files

```
data/store_policy.txt   store policy file used by the RAG tool
stock_server.py         FastMCP server exposing check_stock over stdio
agent.py                chunks the policy, builds the agent, runs 5 questions
screenshots/            output screenshots
```

## Requirements

Python 3.10+ and Ollama running locally.

```
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama numpy
ollama pull nomic-embed-text
ollama pull qwen3.5:9b
```

## Run

Run every command from inside this folder:

```
python agent.py
```

The agent starts `stock_server.py` automatically through MCP, then asks the five
test questions. Each answer prints the tools that were used.

To test the stock server by itself:

```
python stock_server.py
```

## How it works

1. The policy text is split into 300-character chunks with 50 characters of
   overlap.
2. The chunks are embedded with `nomic-embed-text` and kept in an in-memory
   vector store.
3. `search_policy` returns the three closest chunks for a query.
4. `check_stock` matches a product name against the `STOCK` dictionary and
   returns size, quantity, availability and price.
5. The agent decides which tool to call (or both), and answers only from what
   the tools return.

## Example output

```
Q: Can I return an opened packet of biscuits?
Tools used: ['search_policy']
A: No, according to the store policy, opened food items cannot be returned for
refund or exchange. Only unopened items can be returned within 7 days with the
original receipt.

Q: Is rice in stock, and what is its price?
Tools used: ['check_stock']
A: Rice is currently out of stock, with no quantity available. However, the
listed price is Rs. 1650 for a 5 kg size.

Q: My order is Rs. 2,500. Is home delivery free?
Tools used: ['search_policy']
A: No, home delivery is not free for your order of Rs. 2,500. A delivery fee of
Rs. 150 applies since the minimum for free delivery is Rs. 3,000.
```
