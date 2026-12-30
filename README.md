# Open in ChatGPT

A macOS Finder Quick Action that opens a folder as the workspace for a new Codex chat in the ChatGPT desktop app.

## Install

Requires the [ChatGPT desktop app](https://chatgpt.com/download/) in `/Applications`.

1. [Download Open-in-ChatGPT.zip](https://github.com/makeithappenmatt/open-in-chatgpt/releases/latest/download/Open-in-ChatGPT.zip) and unzip it.
2. Double-click **Open in ChatGPT.workflow**, then click **Install** in the macOS prompt.

If the workflow opens in the Automator editor, right-click the workflow in Finder and choose **Open With → Automator Installer**. You can also move the workflow into `~/Library/Services` directly. Create the `Services` folder if needed.

## Use

Right-click a single folder in Finder and choose **Services → Open in ChatGPT**. The action is also available from **Finder → Services** with a folder selected. If the item is missing, look for **Open in ChatGPT** under **System Settings → Keyboard → Keyboard Shortcuts → Services** and enable it.

The workflow passes the selected folder path to the [ChatGPT desktop deep link](https://learn.chatgpt.com/docs/app/commands#deep-links). It opens the chat composer without sending a prompt.

## Remove

Move **Open in ChatGPT.workflow** from `~/Library/Services` to the Bin.

## Build from source

The tracked `Open in ChatGPT.workflow` bundle is the source. To build the same ZIP as the release, run this from a clone with the release tag available:

```sh
git archive --format=zip --output=Open-in-ChatGPT.zip v1.0.1 'Open in ChatGPT.workflow'
```
