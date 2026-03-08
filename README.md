# Research Assistant

A Spring Boot backend that uses the **Google Gemini API** to help users summarize text and discover related research topics.

## Features

- **Summarize** — Generate a concise summary of any text
- **Suggest** — Get related topics and further reading recommendations based on content

## Tech Stack

- Java 17
- Spring Boot 3.4.3
- Spring Web (MVC)
- WebClient (for Gemini API calls)
- Lombok
- Spring Boot Actuator

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

### Setup

1. **Clone the repo:**
   ```bash
   git clone <your-repo-url>
   cd research-assistant-project
   ```

2. **Set your API key as an environment variable:**
   ```bash
   export GEMINI_API_KEY=your_api_key_here
   ```
   To make it permanent, add the line above to your `~/.zshrc` and run `source ~/.zshrc`.

3. **Run the application:**
   ```bash
   cd research-assistant
   mvn spring-boot:run
   ```

   The server starts at `http://localhost:8080`.

## API Usage

### `POST /api/research/process`

**Request body:**
```json
{
  "content": "Your text here...",
  "operation": "summarize"
}
```

| Field | Type | Values |
|---|---|---|
| `content` | `String` | The text to process |
| `operation` | `String` | `"summarize"` or `"suggest"` |

**Response:** Plain text string with the Gemini-generated result.

### Example

```bash
curl -X POST http://localhost:8080/api/research/process \
  -H "Content-Type: application/json" \
  -d '{"content": "Quantum computing uses qubits...", "operation": "summarize"}'
```

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Your Google Gemini API key (required) |

> ⚠️ Never hardcode your API key in `application.properties` or commit it to Git.

## Project Structure

```
src/main/java/com/research/research_assistant/
├── ResearchAssistantApplication.java  # Entry point
├── ResearchController.java            # REST controller
├── ResearchService.java               # Gemini API logic
├── ResearchRequest.java               # Request model
├── GeminiResponse.java                # Response model
└── WebConfig.java                     # CORS configuration
```
