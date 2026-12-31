# ⚔️ Claim Your Hero

> 🇧🇷 **Leia este README em Português:** [versão traduzida (pt-BR)](docs/README-ptbr.md)

At the start of a game, your players see the heroes you prepared on a full screen. They read about each one, see who else is looking at the same hero and claim the one they want. The module makes it their character, with Owner permission, so you set nothing by hand.

![The hero selection screen — a full-screen gallery of hero cards with a detail panel on the right](docs/pick-hero.webp)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Donate-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/mestredigital) [![More Modules](https://img.shields.io/badge/Foundry%20VTT-More%20Modules-red?style=for-the-badge&logo=gamepad)](https://mestredigital.online/pages/projetos-en)

## Video

[![Claim Your Hero — overview video](https://img.youtube.com/vi/5CCyTKubE1A/maxresdefault.jpg)](https://youtu.be/5CCyTKubE1A)

## What the players do

The screen fills the browser window. Each card shows a portrait, a name and the icons of the roles that hero can fill. Hover an icon to read what the role does.

1. Click a card. A side panel opens with the large artwork and the description.
2. Click **Claim this Hero**. A GM has to be connected to confirm it.

The player becomes Owner of that Actor, it is set as their assigned character, and nobody else can claim it.

Several players can browse at the same time. When two of them are looking at the same hero, the card shows who is interested, and the first to confirm gets it.

A player who already has a hero sees it marked as **Your Hero** when the screen opens again, for example after you click **Show Players**. The **Release Hero** button in its panel returns the hero to the others, and the player can pick another.

With **Allow Viewing Character Sheets** on, unclaimed heroes also have a **View Character Sheet** button. The player who clicks it gets Observer permission for that hero only. Several players can look at the same sheet at once.

## Setting up the roster

Open **Game Settings → Configure Settings → Claim Your Hero** and click **Configure Roster**. Players are on the left, with a green dot for those connected and their current character. Heroes are on the right.

![The GM Roster panel — players and their assigned characters on the left, available heroes on the right](docs/config-screen.webp)

Drag an Actor from the sidebar or from a compendium onto the **Available Heroes** area. You can also drop an Actor folder to add everything in it, subfolders included. Actors from a compendium are imported into the world for you.

The pencil button on a hero opens its presentation editor.

![The per-hero presentation editor — card and detail images, a rich-text description, and role checkboxes](docs/config-actor.webp)

| Field | Where it appears |
|---|---|
| **Card Image** | The square thumbnail in the gallery. Empty means the Actor portrait. |
| **Detail Image** | The large artwork in the side panel. Empty means the card image. |
| **Description** | The text players read in the side panel. |
| **Description Source** | Where that text comes from (see [Descriptions from the Actor sheet](#descriptions-from-the-actor-sheet)). |
| **Roles** | The roles this hero can fill. |

The rest of what you can do in this panel:

- Hide a hero from the players without removing it from the roster, which is useful for a character who shows up in the middle of a campaign.
- Drag a hero onto a player to assign it directly, without the selection screen. You are asked to confirm.
- Unassign a player's character. Their ownership is removed and the hero is available again.
- Click **Show Players** to open the screen for every connected player, or use the button on a player's row to open it for that player only.
- Click **Preview** to see the screen yourself before your players do.

### Sheet permissions

Claiming a hero does not remove the views that player opened on other heroes. Each hero shows an eye with the number of players who can view it, and hovering it lists their names. **Clean Permissions** removes these views in one click. While there are views pending, the Actors directory also has a button that takes you to this panel.

The pending views are also removed when you turn **Allow Viewing Character Sheets** off and when the world loads. The permission goes back to the Actor's default. A player's claimed hero is not affected.

## Roles and party composition

Roles are optional. They help a group that wants a balanced party.

![The Team Roles editor — the role catalog on the left and the recommended composition on the right](docs/config-roles.webp)

Click **Configure Roles** in the module settings, or **Roles** in the Roster panel. The module starts with eight roles: Tank, Healer, Melee DPS, Ranged DPS, Support, Controller, Scout and Face. You can change the name, description and icon of each one, add your own with **Add Role**, delete the ones you do not use, or go back to the original set with **Reset to Defaults**. A deleted role disappears from the heroes and from the recommendation.

Next to the list, tick the roles your party should cover. The selection screen then shows a bar with those roles and marks each one as covered or missing as heroes are claimed.

## Descriptions from the Actor sheet

Players normally read the text you write in the presentation editor. The module can also read it from the Actor sheet, so you keep it in one place only. Click **Description** in the Roster panel:

- **Read Description from Actor Sheet** is the default for heroes set to inherit. When the field on the sheet is empty, your custom text is shown.
- **Actor Description Field** is the path of the field to read, for example `system.details.biography.value`. It is filled in for dnd5e and Daggerheart. In other systems you type it, and the panel has a link to ask for built-in support. **Reset Field to Default** brings the original path back.

GM secrets in the Actor's description are not shown to players.

Each hero can override the global choice with **Description Source**:

| Mode | What it shows |
|---|---|
| **Inherit from global setting** | Follows the setting above |
| **From Actor sheet (custom as fallback)** | The sheet, or your text when the sheet is empty |
| **Custom text only** | Your text |

## Sounds and background

**Configure Sounds** sets the sound played when the cursor is over a card, when a hero is selected and when a claim is confirmed, plus one volume for all three. Any audio file in your Foundry data works.

**Configure Background** puts an image or a looping video behind the gallery. Videos play without sound. A dark overlay with adjustable opacity keeps the cards readable. The same panel changes the title at the top of the screen. Changes show up on the players' screens right away.

## Settings

All of them are in **Game Settings → Configure Settings → Claim Your Hero**.

| Button | What it opens |
|---|---|
| **Configure Roster** | Players, heroes and assignments |
| **Configure Roles** | The roles and the recommended composition |
| **Configure Sounds** | The three sounds and the volume |
| **Configure Background** | The background and the screen title |

| Setting | Default | What it does |
|---|---|---|
| **Open Selection Automatically** | On | Opens the screen for players who connect without a character, when the roster has at least one hero |
| **Allow Viewing Character Sheets** | On | Lets players open a hero's sheet from the selection screen |

## Installation

Claim Your Hero needs Foundry VTT v14. Install it from the module browser, or use this manifest link:

```
https://github.com/brunocalado/claim-your-hero/releases/latest/download/module.json
```

Then:

1. Enable the module in your world.
2. Open the roster and drag your Actors into it.
3. Set images, descriptions and roles if you want them.
4. Check the result with **Preview**.
5. When your players connect, the screen opens for those without a character.

## Bug reports and feature requests

https://github.com/brunocalado/claim-your-hero/issues

## Credits & license

Released under the [LICENSE](LICENSE).

**Sound effects:**

- Hover sound — [Pixabay](https://pixabay.com/sound-effects/film-special-effects-minimalist-button-hover-sound-effect-399749/)
- Select sound — [Pixabay](https://pixabay.com/sound-effects/technology-bell1-445873/)
- Confirm sound — [Pixabay](https://pixabay.com/sound-effects/musical-winbrass-39632/)
