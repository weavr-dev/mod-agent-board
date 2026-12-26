# Agent board

Every coding agent of all your workspaces as a card, with who needs you at the top. A mod for the [Weavr](https://weavr.dev) app.

![The Weavr window with the agent board on the right: two agents wait, two have finished, two work](pictures/overview.png)

The pictures show a made-up shop. “Demo Agent” stands for the coding agent you use.

## What you get

A panel on the right side of the window. The agents of all workspaces are in it, in groups:

| Group | Who is in it |
| --- | --- |
| **Waiting for you** | The agent asked something and does not go on without you |
| **Finished** | The agent has finished, and you have not looked at its terminal yet |
| **Working** | The agent works, or something it started still runs |

![The panel from close: the groups Waiting for you, Finished and Working, with a card for each agent](pictures/panel.png)

A card shows the sign of the state, the name of the terminal, the agent, the workspace, and for how long it has been so. If you wrote down what a terminal is for, that is there too. In each group the one that has been so for the longest comes first. The card of the terminal in front has another colour.

By itself the panel only follows what your agents do. It opens no terminal, answers nothing and writes nothing. It speaks English and Turkish, as the app does.

The panel takes the colours of the app, dark or light, or those of a theme:

![The same panel in the light colours of the app](pictures/overview-light.png)

## How to use it

1. **Press a card.** Its terminal comes to the front, also from another workspace.
2. **Press `F1`, write `waits` and press Enter.** That is the command **Go to who waits longest**. It works while the panel is closed too, and does nothing when nobody waits.

   ![The command list with the command Go to who waits longest](pictures/command.png)

3. **Make room.** Pull the edge of the panel to change its width. The cross at its top closes it, and **Show Agent board** in the command list (`F1`) brings it back.

## Settings

Press the sign with the two sliders at the top of the panel. It leads to the settings of this mod.

![The settings of the mod: what it may do, the switch Show terminals where nothing happens, and Where it stands](pictures/settings.png)

| Setting | At first | What it does |
| --- | --- | --- |
| Show terminals where nothing happens | off | Adds the group **Quiet**: agents that have nothing to do, and terminals without an agent |
| Where it stands | Right | Left, right, top, bottom, or in a window over the terminals |

With that setting on:

![The panel with the group Quiet, which has two terminals in it](pictures/quiet.png)

## What it may do

| Permission | Why |
| --- | --- |
| `terminals` | The names of your terminals and workspaces, which agent runs there and what it is doing: that is what is on the cards |

It cannot see what is written in a terminal, and it talks to nobody.

## Good to know

- The time on a card begins when Weavr sees a change. What was already so when you opened the app has no time until it changes.
- An agent leaves **Finished** as soon as you look at its terminal.

## Install

1. In the Weavr app open **Settings → Mods and themes → Browse** and choose **Agent board**.
2. Press **Install**. It is copied to your computer, and nothing changes yet.
3. A window names what it may do. Read it and press **Turn on**.

Without the list it works too: enter `weavr-dev/mod-agent-board` at the end of **Installed**.

To take it away, choose **Details** beside it under **Installed**, then **Remove**.

## Change it

Fork this repository and enter the address of your fork in the app. Or change the copy on your computer: **Open the folder** on the same page leads there, and the panel follows what you save. Installing this mod again replaces your changes; the app asks before it does. What a mod can do is in the [guide for authors](https://github.com/weavr-dev/weavr-app/blob/main/docs/mods.md).

## Licence

[Apache-2.0](LICENSE). Copyright 2026 The Weavr authors.
