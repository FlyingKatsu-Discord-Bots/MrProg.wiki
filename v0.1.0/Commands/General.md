# Commands for General Users

NOTE: *This page is for Mr.Prog Version v0.1.x*

## Table of Contents
1. @Mr.Prog: [Talk to Mr.Prog](#talk-to-mr-prog)
2. ?>info: [List Character Presets](#list-character-presets)
3. ?>info: [Examine Character Preset](#examine-character-presets)
4. ?>info: [Examine Character Preset-Variant Pair](#examine-character-preset-variant-pair)
5. ?>help: [List Permitted Commands by Channel](#list-permitted-commands-by-channel)
6. ?>help: [Examine Command Details](#examine-command-details)

---

## Talk to Mr.Prog
**Usage**: `@Mr.Prog`

**Enabled Channels**: main, battle, shop, oc, debug, DM, any channel that gives Mr.Prog read/write permissions

**Description**: The type of response depends on the channel and user.  In main|oc|DM, Mr.Prog will ask you to say hi to your partner, or to create one if you don't have a partner. In shop|battle, Mr.Prog gives a WIP message about the channel (later a more detailed message will be sent by a more appropriate NPC). In all other channels, Mr.Prog just talks nonsense randomly selected from a list of dialogue lines.

**Response**: NPC will respond via the same channel.

---

## List Character Presets
**Usage**: `?>info preset(s)`

**Enabled Channels**: main, oc, debug, DM

**Description**: Get a list of all available preset categories for creating a partner character.

**Response**: NPC will respond via the same channel.

---

## Examine Character Preset
**Usage**: `?>info preset(s) [preset]`

**Enabled Channels**: main, oc, debug, DM

**Description**: Get a summary of the specified preset, including all available variants.

**Response**: NPC will respond via the same channel.

---

## Examine Character Preset-Variant Pair
**Usage**: `?>info variant(s) [preset] [variant]`

**Enabled Channels**: main, oc, debug, DM

**Description**: Get details about a specific variant from the specified preset, such as default name, avatar, and personality.

**Response**: NPC will respond via the same channel.

---

## List Permitted Commands by Channel
**Usage**: `?>help channel ( main | shop | battle | oc | debug )`

**Alternative Usage**: `?>help` to get a list for the current channel

**Enabled Channels**: main, battle, shop, oc, debug, DM

**Description**: Get a list of all commands you are allowed to use in the specified (or current) channel.

**Response**: NPC will respond via DM.

---

## Examine Command Details
**Usage**: `?>help command [command]`

**Enabled Channels**: main, battle, shop, oc, debug, DM

**Description**: Get details about a specified command, such as usage, description, and restrictions.

**Response**: NPC will respond via DM.

---
