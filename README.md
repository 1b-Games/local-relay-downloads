# Local Relay

Ask Claude a question from Codex, or ask Codex from Claude Desktop. The reply comes back to the chat you started in. Start on one computer. If you have more, pair Macs and Windows PCs on your local network and choose which computer answers.

## Download v1.15.0

| Your computer | Download | After extracting the entire ZIP |
| --- | --- | --- |
| Windows 11 | [Windows installer](https://github.com/1b-Games/local-relay-downloads/releases/download/v1.15.0/Local-Relay-for-Windows-1.15.0.zip) | Open **Local Relay Setup.cmd** and choose **1 – Install or update both plugins**. |
| macOS | [Mac installer](https://github.com/1b-Games/local-relay-downloads/releases/download/v1.15.0/Local-Relay-for-Mac-1.15.0.zip) | Open **Local Relay Setup** and choose **Install or update both plugins**. |

Each ZIP includes **Start Here.txt**. You’ll need Codex, Claude Desktop, and Claude Code. On Windows, install native Node.js 24 or later, Git for Windows, and the native Codex CLI. On Mac, put the ChatGPT or Codex desktop app in Applications. The Mac Setup app is locally signed. If your Mac requires notarized apps, the ZIP also includes manual plugin packages.

Sign in to Codex with ChatGPT and to Claude Code with a supported Claude subscription. Turn off **Usage credits** in Claude’s usage settings. Approve Local Relay in Claude Desktop, then start fresh chats in both apps.

## Try it

- **In Codex**, say “Using Local Relay, ask Opus 5.6 on this device for one name for a moon.”
- **For Opus**, use only the latest supported release, currently **Opus 5.6**. Name it explicitly and check the model reported in the reply. If it is unavailable, update Local Relay and start a fresh Codex chat. Avoid falling back to earlier models. Try “Using Local Relay, ask Claude Opus 5.6 at Max effort to review the onboarding flow in this screenshot.” Attach the screenshot.
- **In Claude Desktop**, say “Using Local Relay, ask Codex on this device for one name for a star.”
- **To see what’s running**, choose **Open agent dashboard** in Setup. It shows visible active Codex and Claude agents by device. A dash means that device’s count is unavailable. [Open your local dashboard](http://127.0.0.1:47832/)

Model requests use the destination computer’s signed-in account and allowance. To check the installation without a model call, ask “Show my Local Relay devices.”

## Pair a second computer

On the same trusted local network, export a pairing card from each computer. Choose **Add a device** on both, import the other card, and compare the fingerprints displayed by the two computers. Use **Manage devices** on Mac or options **4** and **5** on Windows. Each pairing can exchange assistant requests and the files you select.

To share Local Relay with a friend, send the download link. They can use their own accounts on a single computer. [Latest release](https://github.com/1b-Games/local-relay-downloads/releases/latest)
