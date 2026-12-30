# Open in ChatGPT

A macOS Finder Quick Action that opens a folder as the workspace for a new Codex chat in the ChatGPT desktop app.

## Install

1. Install the [ChatGPT desktop app](https://chatgpt.com/download/) in `/Applications` and sign in.
2. Download **Open-in-ChatGPT.zip** from the [latest release](https://github.com/makeithappenmatt/open-in-chatgpt/releases/latest) and unzip it.
3. In Finder, press **⌘⇧G**, enter `~/Library/Services`, and press Return. If the folder is missing, create a folder named `Services` inside `~/Library`.
4. Move **Open in ChatGPT.workflow** into **Services**.

If Finder hasn't picked up the action yet, run `/System/Library/CoreServices/pbs -update` in Terminal.

## Use

Right-click a single folder in Finder and choose **Services → Open in ChatGPT**. The action is also available from **Finder → Services** with a folder selected. If the item is missing, look for **Open in ChatGPT** under **System Settings → Keyboard → Keyboard Shortcuts → Services** and enable it.

The workflow passes the selected folder path to the [ChatGPT desktop deep link](https://learn.chatgpt.com/docs/app/commands#deep-links). It opens the chat composer without sending a prompt.

## Remove

Move **Open in ChatGPT.workflow** from `~/Library/Services` to the Bin.
