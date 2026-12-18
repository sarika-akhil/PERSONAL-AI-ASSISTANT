# Angie — Personal AI Assistant with Telegram Voice & Text

Angie is a personal AI assistant built with **n8n** and **Telegram**. You can interact with the assistant through Telegram using text messages or voice messages, and receive responses directly in the chat.

The workflow connects a Telegram bot to an n8n automation that processes incoming messages, passes the request to an AI Agent, and sends the assistant's response back to Telegram.

## Project at a Glance

- **Project:** Personal AI Assistant
- **Platform:** n8n
- **User interface:** Telegram bot
- **Input modes:** Text messages and voice messages
- **Output:** Responses delivered in Telegram chat, including voice-message interactions
- **Automation:** n8n workflow with an AI Agent and connected tool nodes

## How It Works

1. **Telegram Trigger** — Listens for incoming messages sent to the Telegram bot.
2. **Message handling** — The workflow processes the incoming update and determines the appropriate path for the message.
3. **Voice processing** — Voice messages are handled through the workflow's voice-processing path so their content can be used by the assistant. The exact speech-to-text provider and configuration depend on the credentials and node settings in the n8n workflow.
4. **AI Agent** — Receives the user's message and generates a relevant response. The workflow also shows tool connections to the agent; the exact tools and their configuration should be checked in the exported workflow.
5. **Telegram response** — The generated response is sent back to the user through the Telegram bot.

## Example Interactions

The screenshots show examples of the assistant responding to both text and voice interactions.

**Text example**

- User: `What's tomorrow date`
- Angie: Returns a date response in the Telegram conversation.

**General knowledge example**

- User asks about Thor.
- Angie returns an informational response about the character.

**Voice example**

- The user sends a voice message in Telegram.
- The workflow processes the voice interaction and the assistant responds in the chat.

These examples demonstrate the interaction flow; responses depend on the AI model, prompt, connected tools, and workflow configuration.

## Technologies

- **n8n** — Workflow automation and orchestration.
- **Telegram Bot API** — Receives user messages and delivers responses.
- **AI Agent** — Interprets requests and generates responses.
- **Connected AI/model and tool nodes** — Provide the model and any additional capabilities configured in the workflow.
- **Voice-processing nodes/services** — Handle voice messages. Configure the relevant service credentials in n8n.

## Setup

### Requirements

- An n8n Cloud or self-hosted instance.
- A Telegram account.
- A Telegram bot created using BotFather.
- Credentials for the AI model used by the workflow.
- Any credentials required by the voice-processing nodes and connected tools.

### Import and configure

1. Export the Angie workflow from n8n as a JSON file.
2. In your n8n instance, import the workflow JSON.
3. Create a Telegram bot using Telegram's BotFather and copy its bot token.
4. Add the Telegram credentials in n8n and select them in the Telegram Trigger and Telegram send nodes.
5. Configure the AI model credentials used by the AI Agent.
6. Configure any voice-processing services and tool credentials required by the workflow.
7. Review the workflow's node mappings and prompts. Confirm that both text and voice messages reach the AI Agent in the expected format.
8. Test with a text message and a voice message before activating the workflow.

> **Note:** This README describes the behavior visible in the supplied workflow and Telegram screenshots. Provider names, exact model versions, tool names, and detailed node parameters are not specified here because they cannot be reliably read from the screenshots. Check the exported n8n workflow for those exact implementation details.

## Security

- Store bot tokens, API keys, and service credentials in n8n Credentials.
- Do not commit credentials, `.env` files, access tokens, or private chat data to GitHub.
- Remove personal information from screenshots before publishing them.
- Restrict access to the Telegram bot if it is intended for personal use.

## Future Improvements

- Add conversation memory for more continuous interactions.
- Add clearer error handling for failed voice transcription or AI requests.
- Add user access controls for private use.
- Document each connected tool and its supported commands.
- Add a setup video or workflow screenshot to the repository.

## Project Status

The workflow has been built in n8n and demonstrated through Telegram text and voice interactions. The screenshots include successful bot responses to date-related and general-knowledge prompts.

---

**Built with n8n + Telegram + AI Agent**
