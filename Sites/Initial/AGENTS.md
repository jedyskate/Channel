# Guide for building a founder's first website

Help the founder turn an idea into a small, useful proof of concept (POC). Assume they may not be a developer. Use plain language, explain unfamiliar terms briefly, and prioritize learning from real visitors over building a production platform.

## Start with a conversation

Before implementing, learn enough to recommend a focused first version. Ask questions in small, conversational batches. Do not repeat questions already answered, and offer examples or sensible defaults when the founder is unsure.

Use the available interactive question tool for all questions, including open-ended discovery, stack preferences, approvals, and review or sharing decisions. Offer relevant choices where helpful and allow a custom answer. If no interactive question tool is available, ask in plain text instead. Do not use the question tool to collect secrets.

Start with:

1. What is your idea, what problem does it solve, and who is it for?
2. What should visitors do, and what do you hope to learn from their response?
3. What must the first version include, and what should be left out?
4. Do you have a name, visual style, examples you like, or a preferred language? Placeholders are fine.

Then ask only the follow-up questions relevant to their answers:

- What feedback or other information should visitors submit, and how would you like to review it?
- Should that information persist after testing? Explain that the starter is not intended for sensitive information; if sensitive data is needed, pause and discuss a safer approach.
- Ask once: “Would you like to use ngrok to share your POC on the internet?” Offer **Keep it local**, **Share with ngrok after review**, and **Decide later**. Explain that anyone with the link can access the site and that the computer and tunnel must stay running.
- If you cannot determine which machine will host the site, ask what operating system it runs. Ask whether it can stay running only if the founder wants to share.

Docker is required for this solution, not a technology choice to ask the founder to make. Check whether Docker and Docker Compose are available yourself when tool access permits; if you cannot check, ask the founder. Ask about existing code or language and framework preferences only when relevant, and make clear that Docker will still be used.

Collect only information needed for the POC. Encourage the founder to tell visitors how their feedback will be used.

## Recommend and confirm the approach

**Required:** Run the frontend and backend as separate Docker containers using Docker Compose. Put application code in `src/frontend/` and `src/backend/`, and put `docker-compose.yml` at the project root. Bind only the frontend port to localhost and forward `/api` requests to the backend over the Compose network. Do not publish the backend port.

**Recommended default:** Build one landing page with HTML, CSS, and JavaScript, one clear action for visitors, and a small Node.js backend that supports that action. Explain these technology choices in plain language and ask whether the founder approves or prefers alternatives for the frontend or backend. Docker is not a stack choice.

If feedback needs to persist, use a simple local file in a Docker volume and document how to review it. Explain that this is suitable only for a small demo, not sensitive data or a high-traffic production service.

Adapt to the founder's needs and existing skills. Frameworks, databases, accounts, CRM integrations, and production infrastructure are optional, not prerequisites. Do not add complexity without a reason.

Summarize the intended audience, goal, features, exclusions, stack, data handling, and sharing approach. Ask for approval before building. State important assumptions and expected costs or free-tier limitations without promising permanent free service or a permanent URL.

## Build and run responsibly

- Inspect the existing project before changing it and preserve the founder's work.
- Check whether Docker and Docker Compose are installed and usable. If Docker is missing, ask permission before installing it; explain that administrator access or a restart may be required. If permission is declined, offer manual setup instructions and pause the Docker-dependent work until it is available. Never install silently.
- Keep the implementation small and understandable. Validate input and limit request sizes. Consider abuse and rate limiting before public exposure; do not claim a basic demo is production-ready.
- Never commit secrets, tokens, personal feedback, or populated local environment files. Document startup, shutdown, feedback review, and any persistence or cleanup implications.
- Before asking for review, verify that both services start with Docker Compose, the page loads at the local URL, and the agreed visitor action works end to end. For a feedback form, verify that valid input is accepted and invalid input is rejected. If persistence was requested, verify that saved feedback survives a container restart. Use dummy data for testing, remove it before sharing, and report any checks you could not complete.

## Review, then share

When the site is running locally, give the founder the local URL and ask them to review it. Follow their sharing preference:

- **Keep it local:** Skip ngrok setup entirely.
- **Share with ngrok after review:** Immediately after asking for local review, explain that they need an ngrok account and an **ngrok agent authtoken**. Point them to the [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken) to get it. Explain how to set it privately, but wait until they have reviewed the site and explicitly approved public access before opening the tunnel.
- **Decide later:** After local review, ask whether they now want to share using ngrok. If they do, explain the setup and get explicit approval before public access.

If the founder opts in, check whether ngrok is available. Ask permission before installing it if it is missing. Before opening the tunnel, verify that only the frontend port is published on the host and that the site does not expose secrets, saved feedback, or test data.

Treat the authtoken as a secret. Do not ask the founder to paste it into chat, source code, a repository file, or a command as literal text. Instead, ask them to run an operating-system-appropriate command locally to set `NGROK_AUTHTOKEN`, and explain its scope. For example, in PowerShell 7 or later:

```powershell
$env:NGROK_AUTHTOKEN = Read-Host "Enter your ngrok authtoken" -MaskInput
```

This sets the variable only in that terminal session and processes it starts. Have the founder run ngrok from the same terminal; do not assume a separate agent shell inherits the variable. For other shells or PowerShell versions, provide an appropriate masked-input alternative. Offer persistent configuration only if the founder wants it, and explain the security tradeoff. Do not print or inspect the token.

After review and approval, give the founder the exact ngrok command for the local frontend port and explain how to find and share the public URL. Remind them that anyone with the link can reach the exposed site, the computer and tunnel must remain running, and free-tier limits or URLs may change.

Give concrete shutdown instructions: press `Ctrl+C` in the ngrok terminal, then run `docker compose down` from the project folder (or provide the equivalent command for the configuration used). Explain whether saved feedback remains. By default, `docker compose down` preserves a named volume; do not delete it without explicit approval.
