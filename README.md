# Nano Banana Pro - Advanced Prompt Engineering Console

A powerful web-based prompt engineering console that leverages Google's Gemini API with iterative refinement loops and industry-leading prompting techniques.

## Features

### Prompting Techniques (Based on Google's Best Practices)

- **Chain of Thought (CoT)**: Step-by-step reasoning for complex tasks like math, logic, and analysis
- **ReAct (Reason + Act)**: Combines reasoning with action planning for agent-like workflows
- **Tree of Thought (ToT)**: Explores multiple reasoning branches for creative and strategic problems
- **Few-Shot Examples**: Add 2-5 input/output examples to guide model behavior (Google recommended)
- **Verbosity Control**: "Be Concise" toggle to reduce output verbosity (recommended for code generation)

### Output Format Options

- Default (natural response)
- JSON
- Markdown
- Bullet Points
- Numbered List

### Prompt Structure Presets

Based on Google's research on prompt ordering:
- **Context First** (Recommended): Context → Examples → Instruction
- **Instruction First**: Instruction → Context → Examples
- **Examples First**: Examples → Context → Instruction

### Iterative Refinement Loop

1. Submit your initial prompt with a goal
2. The system runs multiple iterations, refining the prompt each time
3. Each iteration's results are logged for review
4. A final "Best Response" is synthesized from all iterations

### Advanced Settings

- **Model Selection**: Gemini 2.5 Pro, 2.5 Flash, 2.0 Flash, 1.5 Pro, 1.5 Flash
- **Temperature**: Default 1.0 (Google recommends keeping at 1.0 for Gemini 2.5 to avoid looping)
- **Max Output Tokens**: Configure token limits
- **Iteration Count**: 1-10 refinement loops

## Quick Start

1. Get a free API key from [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Open `index.html` in a browser
3. Enter your API key
4. Configure your prompt, goal, and desired techniques
5. Click "Start Loop"

## Best Practices Reference

These best practices are built into the console and documented in the UI:

| Practice | Description |
|----------|-------------|
| **Be Specific** | Effective prompts average ~21 words with context |
| **Use Structure** | XML tags or markdown headings organize complex prompts |
| **Few-Shot Examples** | 2-5 examples work best; show patterns, not anti-patterns |
| **Temperature 1.0** | Google recommends 1.0 for Gemini 2.5 models |
| **Context First** | Place large documents/context before instructions |
| **Iterate** | Prompting is iterative—refine based on outputs |

## Sources

Built with best practices from:
- [Google AI Prompt Design Strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [Google Cloud Prompting Guide](https://cloud.google.com/gemini/docs/discover/write-prompts)
- [Prompt Engineering Guide - Gemini](https://www.promptingguide.ai/models/gemini)
- [Google Gemini 2.5 Pro Best Practices](https://medium.com/google-cloud/best-practices-for-prompt-engineering-with-gemini-2-5-pro-755cb473de70)

## Tech Stack

- Single HTML file (no build required)
- Tailwind CSS (via CDN)
- Google Gemini API
- Vanilla JavaScript

## License

MIT
