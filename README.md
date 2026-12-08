# MCP Chat

MCP Chat is a command-line chat application that connects Anthropic models to documents and tools exposed through the Model Context Protocol (MCP). This repository includes a sample document MCP server and a Python MCP client.

## Prerequisites

- Python 3.10–3.13
- [uv](https://docs.astral.sh/uv/) (recommended) or Python and pip
- Node.js with `npx` available on your `PATH` to run the MCP Inspector
- An Anthropic API key and model name to use the chat application (not needed to explore the MCP server in the Inspector)

## Clone and install

```bash
git clone <repository-url>
cd <repository-directory>
uv sync
```

`uv sync` creates the virtual environment and installs the project dependencies, including the MCP CLI. Alternatively, install `uv` with `pip install uv` if it is not already installed.

To use the chat application, create a `.env` file in the project root:

```dotenv
ANTHROPIC_API_KEY=your-anthropic-api-key
CLAUDE_MODEL=your-anthropic-model-name
```

Then start the chat app:

```bash
uv run main.py
```

The chat app requires both environment variables. MCP Inspector setup and the server checks below do not require an Anthropic key.

## Explore the MCP server

From the project root, start the server in the [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector):

```bash
uv run mcp dev mcp_server.py
```

If you have activated the project's virtual environment, the command can be run as requested:

```bash
mcp dev mcp_server.py
```

The command starts the server and Inspector, then prints or opens a local URL. Open that URL, connect to the server, and use the Inspector to browse and exercise its MCP capabilities. The Inspector needs Node.js and `npx` on your `PATH`.

### What to try in the Inspector

- **Tools:** Run `read_doc_contents` with `doc_id` set to `deposition.md`, then try `edit_document` with a document ID and a text replacement. Read the document again to see the result.
- **Resources:** Read `docs://documents` to list available document IDs, then read `docs://documents/deposition.md` or another `docs://documents/{doc_id}` resource.
- **Prompts:** Open the `format` prompt and provide a document ID to inspect the reusable prompt that asks an AI host to format that document.

The sample documents are held in memory by the server. Edits are temporary and reset when the server restarts. The `format` prompt supplies instructions to a connected AI host; it does not itself call a model from the Inspector.

## Use the chat app

Type a message and press Enter to chat with the model. Include a document using its ID with `@`, for example:

```text
Tell me about @deposition.md
```

Use an MCP prompt as a slash command, for example:

```text
/format deposition.md
```

Commands and document IDs autocomplete with Tab.

## Development

The sample documents and server capabilities are defined in `mcp_server.py`. The client implementation is in `mcp_client.py`. Run the MCP Inspector command above to manually explore the server while developing.
