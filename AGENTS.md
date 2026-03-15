# AI Agent Context

This project was generated from an n8n workflow called "Untitled Workflow".

## Project Structure

- `workflow.py` — Main workflow with `@step` decorated functions
- `config.py` — All configurable parameters (URLs, API keys, etc.)
- `requirements.txt` — Python dependencies
- `n8ntocode.json` — Metadata for visual workflow rendering

## SDK Conventions

- Each step is a function decorated with `@step("Name", depends_on=previous_step)`
- Steps receive `data` from their dependency and return data for the next step
- Use `http.get()`, `http.post()`, etc. for HTTP calls
- Configure everything via `config.py`, not hardcoded values
- The workflow runs steps in dependency order via `workflow.run()`

## How to Add a New Step

1. Define a new function with the `@step` decorator:
   ```python
   @step("My New Step", depends_on=previous_step)
   def my_new_step(data):
       # Your logic here
       return result
   ```
2. Set `depends_on` to the step function it should follow
3. Add any new config values to `config.py`
4. Add any new dependencies to `requirements.txt`

## Workflow Steps

- `google_drive_trigger` — Google Drive Trigger (google_drive_trigger)
- `http_request` — HTTP Request (http_request)
- `extract_text` — Extract text (mistral_ai)
- `ai_agent` — AI Agent (ai_agent)
- `openai_chat_model` — OpenAI Chat Model (openai)
- `structured_output_parser` — Structured Output Parser (output_parser_structured)
- `append_row_in_sheet` — Append row in sheet (google_sheets)
