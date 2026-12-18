# AI services

Recording, captions and transcripts work without any AI service. You need one only for three things: **Polish**, **Minutes** (the Summary pane) and **Live chat** (the Chat pane). LingTing uses your own account and key with the service you choose; it has no AI service of its own.

## Setting one up

**Settings > AI** has three pages: **Providers**, **Use for** and **Usage**.

1. **Providers**: **+** adds a provider. The kinds are OpenAI, OpenAI-compatible (any server with OpenAI's API, at a base URL you give), Anthropic, Google Gemini, Amazon Bedrock and Google Vertex AI. You can add more than one of a kind.
2. Enter the API key and choose a model. **Test** sends a few invented words and shows **Ready**, or the reason it failed with the server's message.
3. **Use for**: pick a tested provider and model for each of Polish, Minutes and Live chat. Each is None until you pick one.

Keys are saved in LingTing's own encrypted file, which only your user account on this Mac can read. A key is shown by its last 4 characters, with Change and Remove.

### Amazon Bedrock and Google Vertex AI

- **Amazon Bedrock**: an API key and its region. The direct download can also use an AWS profile from `~/.aws`; the App Store version takes a key only.
- **Google Vertex AI**: an express-mode API key. The direct download can also use Google's application default credentials with a project and region; the App Store version takes a key only.

## What is sent

Only text: the transcript's text with its speaker labels (or the part a request needs), your vocabulary and the recording's title; for Chat also your questions and its earlier answers. Never audio, and never your notes. Before a feature sends to a server, LingTing shows the provider, the server and what will be sent, and asks. **Don't ask again for <server>** keeps that answer for that provider, server and key; otherwise it asks each time.

Long recordings are sent in several requests. Before a Polish or Minutes job that needs more than 60, LingTing tells you the estimate and asks.

## Usage

**Settings > AI > Usage** shows a month of requests by provider and model, with input and output tokens and an estimated cost from standard list prices. Your provider's bill is the record. **Export CSV…** saves the table.

See also [Privacy](privacy.md).
