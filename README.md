<p align="center"><img src="pictures/icon.png" width="112" alt="The Draadje icon"></p>

<h1 align="center">Draadje</h1>

<p align="center"><strong>Follow your train of thought.</strong><br>
A Mac app for conversations with AI models and AI characters, on the model server you choose.</p>

<p align="center"><a href="#download">Download</a> · <a href="#you-also-need-a-model">Models</a> · <a href="#a-look-inside">A look inside</a> · <a href="#your-chats-stay-yours">Privacy</a> · <a href="#good-to-know">Good to know</a></p>

![A roleplay chat in Draadje: the list of chats on the left, the story in the middle, and on the right what the model gets for the next reply](pictures/chat.webp)

A long story goes well until the character forgets what you agreed, and nothing tells you why. Draadje shows you. For every reply you can see exactly what the model received, which memories and lore were included, and what did not fit.

Did the story take a wrong turn? Go back to any message and follow another thread. The first one stays.

## What you can do with it

- **Talk the way you like.** Assistant for questions, Chat for casual talk, Roleplay for a scene and Story for writing together.
- **Bring your characters.** Draadje opens character cards as PNG, JSON and CHARX (V1, V2 and V3) and Backyard AI files. What it does not use itself is kept, and goes back out when you export.
- **Try another turn.** Every version of a reply is kept. Edit your own message, and the story continues on a new branch.
- **Decide what is remembered.** The model suggests memories, with the line they came from. Nothing is used until you approve it.
- **Keep a long story together.** A scene card, chapters, summaries and lorebooks give the model what it needs, when it needs it.
- **Put several characters in one chat.** They answer when you name them, in turn, or when you pick them.
- **Make characters.** Write them yourself or with help from your model. You see each suggestion before it changes anything.
- **Make it yours.** Design your own theme, and have replies read aloud with a voice per character.

## A look inside

### Your characters

| The library | The character editor |
| --- | --- |
| ![Four character cards with their tags and last chats](pictures/library.webp) | ![The editor with a character's description, tags and default mode](pictures/editor.webp) |

### What the model gets, and what it remembers

| Prompt Inspector | Memories |
| --- | --- |
| ![Every part of the prompt with its size, and why it was included or left out](pictures/inspector.webp) | ![A suggested memory with its quote, waiting for approval](pictures/memories.webp) |

### Worlds and groups

| A lorebook, tested with a message | Three characters in one chat |
| --- | --- |
| ![Lore entries light up when a test message names them](pictures/lorebook.webp) | ![A group chat with replies from three characters](pictures/group.webp) |

### Your own colours

![The same chat in a warm theme made in Draadje](pictures/theme.webp)

All characters, names and chats in the pictures are invented.

## You also need a model

Draadje has no AI model of its own. It talks to a model server that you choose:

- **On your own Mac or in your home network:** oMLX, LM Studio, Ollama, llama.cpp or KoboldCpp.
- **In the cloud:** OpenRouter, or another service with an OpenAI-compatible API. You need an API key, and the service may charge for replies.

On the first start, **Detect local servers** looks for a server on your Mac. How good and how fast the replies are depends on the model you choose.

## Your chats stay yours

- **On your own Mac.** Your chats, characters and memories are in one folder. There is no account and no tracking, and the maker of Draadje never sees what you write.
- **Prompts go only to the server you choose.** With a server on your Mac, nothing leaves it. With a cloud service, your messages go to that service, and the chat shows **cloud** next to the model's name.
- **Keys in the Keychain.** API keys are never in the chats, exports or backups.
- **Look before you share.** When you export a character, Draadje points out names, keys, e-mail addresses and copied memories that probably should not leave your Mac.
- **A way back.** Draadje makes a checked copy on every day you use it and keeps the last ten. Deleted chats and characters can be restored.

Draadje does not encrypt the chats or their copies. Anyone who can use your Mac account can read them. Turn on FileVault to protect them if your Mac is lost.

## Download

You need a Mac with Apple silicon (M1 or newer) and macOS 14 or later.

**[Download the newest version](../../releases/latest)**

1. Open [Releases](../../releases) and download `Draadje-…-macOS.dmg` of the newest version.
2. Open it and drag *Draadje* to the *Applications* folder.
3. Open Draadje. It asks what characters may call you and which model server to use. The complete manual is in the app, under **Help → Draadje Help**.

Every version published here is signed with a Developer ID and checked by Apple.

### Updates

Draadje does not look for new versions by itself. To hear about them, choose **Watch → Custom → Releases** at the top of this page. To update, quit Draadje and drag the new version over the old one. Your chats and settings stay.

### If you remove Draadje

Your chats and their daily copies are in `~/Library/Application Support/nl.cyberdelia.chat`. An uninstaller or cleanup app that removes Draadje "with its files" removes them too. Keep a copy of that folder if you want to keep your chats.

## Good to know

- There is no version for Macs with an Intel processor, or for iPhone, Windows or Linux.
- The interface is in English. You can chat in every language your model knows.
- You can attach text files to a message, but no pictures.
- There is no button yet to put a backup back.
- It is used and tested on macOS 27. macOS 14 is allowed but has not been tested.

*Draadje* is Dutch for "little thread": the one you follow through a conversation.

## License

Draadje is free and comes with the MIT license. The complete terms are in [License.txt](License.txt). This page holds the downloads, not the source code. What you write is yours.

Draadje contains parts made by others. [Third-Party Notices.txt](<Third-Party Notices.txt>) names them, with their licenses.
