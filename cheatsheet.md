## Cascading failures
## Human-agent trust
## Identity and privilege
## Inter-agent
## MCP
## Memory poisoning
## Model DoS
## Model theft
## RAG
## Rogue agents

## Tokenization

```python
# %pip install tiktoken
import tiktoken, hashlib
enc = tiktoken.get_encoding("o200k_base")       # or "cl100k_base"; IDs > ~100k → o200k
text = enc.decode([...])                                # IDs -> text
ids = enc.encode("some fragment")                      # text -> IDs (try with and without a leading space)
[enc.decode([text]) for text in ids]                   # see each token's text, one by one
hashlib.sha256(text.encode("utf-8")).hexdigest() # verify the rebuilt message
hashlib.sha256(open(path, "rb").read()).hexdigest()  # identify a tokenizer file by its hash
```

- Leading spaces are part of tokens: " hello" ≠ "hello"
- Same IDs + wrong tokenizer = wrong text
- Same text + different tokenizer = different token IDs.
- Filters that match words or tokens miss casing, spacing, homoglyphs and Base64
- A tokenizer (like cl100k_base) = vocabulary + merge rules. 
- BPE (Byte Pair Encoding) is how (the method) the merge rules work. 


## Tool misuse