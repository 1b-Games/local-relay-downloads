# Local Relay

Ask Claude a question from Codex, or ask Codex from Claude Desktop. The reply comes back to the chat you started in. Start on one computer. If you have more, pair Macs and Windows PCs on your local network and choose which computer answers.

## Download v1.16.8

| Your computer | Download | After extracting the entire ZIP |
| --- | --- | --- |
| Windows 11 | [Windows installer](https://github.com/1b-Games/local-relay-downloads/releases/download/v1.16.8/Local-Relay-for-Windows-1.16.8.zip) | Open **Local Relay Setup.cmd** and choose **1 – Install or update both plugins**. |
| macOS | [Mac installer](https://github.com/1b-Games/local-relay-downloads/releases/download/v1.16.8/Local-Relay-for-Mac-1.16.8.zip) | Open **Local Relay Setup** and choose **Install or update both plugins**. |

Each ZIP includes **Start Here.txt**. You’ll need Codex, Claude Desktop, and Claude Code. On Windows, install native Node.js 24 or later, Git for Windows, and the native Codex CLI. On Mac, put the ChatGPT or Codex desktop app in Applications. The Mac Setup app is locally signed. If your Mac requires notarized apps, the ZIP also includes manual plugin packages.

Sign in to Codex with ChatGPT and to Claude Code with a supported Claude subscription. Turn off **Usage credits** in Claude’s usage settings. Approve Local Relay in Claude Desktop, then start fresh chats in both apps.

## Parallel Codex jobs

In Claude Desktop, use `list_models` to see exact IDs and effort levels. Ask for `gpt-6.3-astra` with `reasoningEffort: "xhigh"` when available. A job with an unsupported selection fails without switching models. The [local dashboard](http://127.0.0.1:47832/) sets defaults and pool sizes, initially 32 text or agent calls and eight image calls. Account limits still apply. The Mac dashboard updates running jobs separately while native desktop counts refresh. Keep the Setup helper running so it can own active jobs across extension reconnects. The relay retries temporary account or model lookup failures before starting a model turn.

For shared computers, set a peak in **Text slots** and enable **Adapt text slots to system load** in the dashboard. This slows new starts when disk space or CPU headroom is low. Active work keeps running. Large batches share slots with new requests, so the displayed queue position can change. Follow-ups wait for their own conversation while unrelated work can start. A peak of 64 allows up to 64 simultaneous text jobs when there’s room. All local dispatchers share the same ramp above 32, with at least 1.5 seconds between extra starts. If another dashboard tab saved a change, check the refreshed settings before saving again.

Use `send_batch` for up to 50 jobs, `get_results` or `wait_any` to track them and `continue_request` to resume a thread. Each local job saves its reply, receipt and outputs under `~/Local Relay/<id>/`. Use `usage_status` to check remaining Codex plan windows. At 5% or less included usage in any active window, Local Relay requires a verified balance above 100 Codex credits to start a request. Leave input files under Local Relay until staging finishes. Give each submission a unique `idempotencyKey` and reuse that key on retries.

Agent mode enables a shell with a writable job output directory. Install Python and npm tools on the computer doing the work. On a Mac with Python 3.12 and npm, use the following optional setup for modeling jobs.

```sh
envdir="$HOME/Library/Application Support/Local Relay Setup/agent-env"
python3.12 -m venv "$envdir"
"$envdir/bin/python" -m pip install numpy scipy opencv-python-headless pillow trimesh xatlas
npm install --prefix "$envdir" sculta-3d
```

## Try it

- **In Codex**, say “Using Local Relay, ask Opus 5.6 on this device for one name for a moon.”
- **For Opus**, use only the latest supported release, currently **Opus 5.6**. Name it explicitly and check the model reported in the reply. If it is unavailable, update Local Relay and start a fresh Codex chat. Avoid falling back to earlier models. Try “Using Local Relay, ask Claude Opus 5.6 at Max effort to review the onboarding flow in this screenshot.” Attach the screenshot.
- **In Claude Desktop**, say “Using Local Relay, ask Codex on this device for one name for a star.”
- **To see what’s running**, choose **Open agent dashboard** in Setup. It shows visible active Codex and Claude agents by device. A dash means that device’s count is unavailable. [Open your local dashboard](http://127.0.0.1:47832/)

Model requests use the destination computer’s signed-in account and allowance. To check the installation without a model call, ask “Show my Local Relay devices.”

## Pair a second computer

On the same trusted local network, export a pairing card from each computer. Choose **Add a device** on both, import the other card, and compare the fingerprints displayed by the two computers. Use **Manage devices** on Mac or options **4** and **5** on Windows. Each pairing can exchange assistant requests and the files you select.

To share Local Relay with a friend, send the download link. They can use their own accounts on a single computer. [Latest release](https://github.com/1b-Games/local-relay-downloads/releases/latest)
