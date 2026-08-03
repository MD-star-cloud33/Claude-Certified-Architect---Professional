# Claude-Certified-Architect---Professional
## Thinking
### How thinking works
<img width="544" height="431" alt="image" src="https://github.com/user-attachments/assets/5f503d9d-4f7a-4d86-a5f1-8fe32c4ebdce" />

Whether Claude thinks on a given request, and how deeply, depends on your thinking configuration and the complexity of the request.
####
Thinking has a cost: the tokens Claude spends reasoning are billed as output tokens, even when the thinking text isn't returned to you, and they count toward  max_tokens alongside the response text.

####
Here is what thinking looks like in a response: one or more thinking content blocks arrive before the text blocks. The thinking block is still generated content, like the text block that follows it, but it is separated from the canonical response. Each thinking block also carries a signature field, an encrypted copy of the full reasoning that you pass back unchanged in multi-turn and tool-use conversations (see Thinking encryption):

{
  "content": [
    {
      "type": "thinking",
      "thinking": "Let me break this down. The question has two parts, so I'll start with the simpler one and use its result to constrain the second...",
      "signature": "WaUjzkypQ2mUEVM36O2Txu...."
    },
    {
      "type": "text",
      "text": "Based on my analysis..."
    }
  ]
}

#### Effort Level 

<img width="563" height="279" alt="image" src="https://github.com/user-attachments/assets/96a4cba1-9cfa-40ab-9daf-061ed42233f0" />


client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Analyze the trade-offs between microservices and monolithic architectures",
        }
    ],
    output_config={"effort": "medium"},
)

for block in response.content:
    if block.type == "text":
        print(block.text)
