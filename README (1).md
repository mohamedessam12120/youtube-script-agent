# YouTube Script Agent

A LangGraph workflow that turns a short request into a full YouTube video script.

You give it a topic. It suggests 3 to 5 video ideas, picks the most relevant one, and writes a script for it in markdown.

## How it works

```mermaid
graph TD
    START([Start]) --> A[ideas_generator]
    A --> B[ideas_filter]
    B --> C[script_generator]
    C --> END([End])
```

| Node | Reads | Writes |
|---|---|---|
| `ideas_generator` | `user_request` | `video_ideas` |
| `ideas_filter` | `user_request`, `video_ideas` | `filtered_idea` |
| `script_generator` | `user_request`, `filtered_idea` | `final_video_script` |

The nodes share one typed state. The first two use Pydantic models for structured output, so the next node gets clean data instead of free text.

## Built with

- Python
- LangGraph and LangChain
- Groq (`openai/gpt-oss-20b`)
- Pydantic

## Run it

1. Clone the repo and open the folder in VS Code with the Python and Jupyter extensions installed.

   ```bash
   git clone https://github.com/mohamedessam12120/youtube-script-agent.git
   ```

2. Create a key at [console.groq.com/keys](https://console.groq.com/keys) and put it in a `.env` file next to the notebook:

   ```
   GROQ_API_KEY=your-key-here
   ```

3. Open `YouTubeHelperAgent.ipynb` and run the cells from top to bottom.

## Example

```python
result = graph.invoke(
    {"user_request": "I want to create a YouTube video about the benefits of meditation."}
)
print(result["final_video_script"])
```

Selected idea from one run:

> The Science Behind Meditation: How It Boosts Brain Power and Improves Sleep

## Limitations

The scripts are written by a language model with no web search, so check any facts, studies or quotes before you use them.
