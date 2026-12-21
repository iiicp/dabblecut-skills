# DabbleCut for Codex

Edit 360° and standard video in Codex with DabbleCut. Turn footage into editable highlights, promos, and product demos using natural language. Review the first cut beside your conversation, then refine framing, titles, transitions and sound in your own language.

## Install

To install **v1.6.0**, run these commands in a terminal with the Codex CLI.

```sh
codex plugin marketplace add iiicp/dabblecut-skills --ref v1.6.0
codex plugin add dabblecut@dabblecut-marketplace
```

Alternatively, download **Source code (zip)** from the GitHub Release and extract it. In the folder containing this README and the hidden `.agents` directory, run the following commands.

```sh
codex plugin marketplace add .
codex plugin add dabblecut@dabblecut-marketplace
```

Use Codex with a side browser that supports WebMCP. Sign in only on [DabbleCut Studio](https://www.dabblecut.com/app?workspace=codex). This distribution contains one Skill, no executable scripts, no hooks and no local MCP server.

This package targets Codex. Other assistants may read the Skill. Editing also requires a compatible browser connection to Studio and support for its authorization flow. Other hosts have not been verified.

## Try it

> Use DabbleCut to preview a 10-second highlight reel from my footage. Keep the original audio. Do not save or export.

> From this workshop recording, preview a 20-second cut showing the material before, the key step and the finished piece. Keep the tool sounds and let the last one fade naturally.

> Review the current cut. Tell me where the action or sound jumps and give me the timecodes. Leave the edit unchanged.

> Move closer to the subject in shot four. Keep the other shots and music unchanged.

> Use DabbleCut to preview a 20-second promo for my app. Show the result first, demonstrate one feature with my recording and close with the supplied logo. Flag any missing evidence.

For layered demos, start with an approved timeline. A first-cut preview can show the sequence, titles and transitions. Ask for finishing on the saved cut to add coordinated overlays.

## Privacy

Import only the files you want to edit. Codex can see project metadata, captions, selected frames and screen contents. Keep private material in separate projects. Use a dedicated draft folder. Everyone with access to it can read the files. Preview requires no automatic delivery permission. Manage saving and exporting under Account → Codex automation. Cloud captions and music generation can send audio or prompts to a provider. Never paste sign-in codes or payment details into chat.

[Help](https://www.dabblecut.com/help/en.html) · [Privacy](https://www.dabblecut.com/privacy/) · [Terms](https://www.dabblecut.com/terms/)

## License

The MIT license covers the files in this Skill repository. DabbleCut Studio, its services and third-party media are separate.
