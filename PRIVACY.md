# Privacy Policy

Effective December 29, 2026

Vision AI is a desktop app and command line tool made by Garvit Nagpal ("I", "me"). This policy says what information leaves your computer, where it goes, and what you can do about it.

## In short

- Your files, messages and keys stay on your computer unless a feature you use needs to send something.
- I do not sell your information, show ads, or use analytics or tracking.
- The app has no crash reporting. I only learn about a problem if you tell me.
- Settings, Privacy has a log of every request the app makes, and a local mode that stops them.

## What stays on your computer

Tasks, messages, attachments, screenshots, settings, memories, schedules, playbooks, teams, knowledge bases, snapshots of project folders and logs are stored in the app's data folder. The folder is shown in Settings, Data and about. API keys and your session are stored in your system's credential store, such as macOS Keychain or Windows Credential Manager. Your microphone is only on while you record. Speech is turned into text on your computer, and the sound is not saved.

## What your account stores

An account is needed to use the app. It is stored with Supabase, a hosting company that processes this information for me.

| Information | Why |
| --- | --- |
| Email address, name, and a protected form of your password | To sign you in and send account emails |
| Project names and instructions, the last part of each folder's name, task titles, and times | To keep your list of work with your account |
| Short descriptions of what the agent did, such as "Read notes.txt", and whether you allowed it | So that you have a record. These can contain file names and web addresses |
| Message text and tool output | Only if you turn on "Sync message text". It is off at first |
| Your plan and when it ends | To know which features you can use |
| Preferences, memories, playbooks, agents and schedules | Only if you turn on encrypted sync. They are encrypted on your computer, and I cannot read them |

A new task's title can be the first words of your message, so do not start a message with something secret.

Supabase also handles technical information that comes with every connection, such as your IP address, to run and protect its service.

## What goes to other services

**The AI provider you choose.** When you send a message to a cloud model, the app sends that message, the conversation, and whatever the agent reads for the task to that provider. This can include file contents, command output, web pages and pictures of your screen. In a team, each agent sends its own part to the model you chose for it, including passages it finds in a knowledge base. If you turn on search by meaning, the texts of that knowledge base go to the embedding model you choose. It goes directly from your computer to the provider with your own key, and not through me. The provider's own terms and privacy policy apply. With a model that runs on your computer, such as one from Ollama or LM Studio, this information stays on your computer.

**Services you connect.** Web search, GitHub, connectors, and pages the agent opens receive what is needed for the request.

**Requests that the app makes by itself.** It gets a public list of model prices from OpenRouter, checks GitHub for a new version, and asks your Vision AI account which plan you have and which versions still work. Downloading a speech model contacts Hugging Face. These requests contain nothing about your work, but the service can see your IP address. You can turn off the check for updates in Settings. Local mode stops all of them, but after 30 days without a plan check some features pause until the app has connected once.

Commands and programs that the agent runs on your computer can make their own requests. The app cannot list or limit those unless you turn on the sandbox.

## Why I am allowed to use this information

Where the law asks for a legal reason: account information is used to provide the app under the Terms of Use. Optional features are used because you turn them on. Security records are kept because I have a legitimate interest in keeping accounts safe.

## How long it is kept

Information in your account is kept until you delete it. Deleting a task removes it from your account. Settings, Account, Delete account removes your account and everything stored with it, and can also remove the data on your computer. Copies in the hosting company's backups disappear on its normal schedule.

## Your choices and rights

In the app you can see and export your data, change your name, turn sync off, and delete your account. Depending on where you live, you may also have the right to ask for a copy, a correction, a deletion or a limit, to object, and to complain to your data protection authority. I do not treat you differently for using these rights. I do not sell or share personal information for advertising.

## Children

Vision AI is not for children under 13, or under the age at which people in your country can agree to this themselves. If you believe a child has made an account, contact me and I will delete it.

## Where information is processed

Supabase and the services you connect may process information in countries other than yours, whose laws may differ.

## Security

Connections to these services are encrypted, and each account can only read its own rows. No system is perfectly safe. If something happens that affects your information, I will tell you as the law requires.

## Changes

If this policy changes in an important way, the app asks you to read it again before you continue.

## Contact

Open an issue at [github.com/GarvitDeveloper/vision-releases](https://github.com/GarvitDeveloper/vision-releases/issues). Issues are public, so do not include personal information. Ask for a private way to reach me instead.
