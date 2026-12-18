# Partner Broadcast

## Project Description

A lightweight plugin for Minecraft Java servers running BungeeCord that allows partners, YouTubers and streamers to promote their links. Players can use the `/divulgar` command followed by the link they want to share. The plugin then broadcasts a message in the chat announcing the link.

## Features

- **Broadcast command:** Players can use `/divulgar` to share links in the server chat.
- **Broadcast messages:** When a player uses the command, a message announces the link they are sharing. For example: "Rodriaum is sharing a link! Visit: www.youtube.com/rodriaum".
- **Customisation:** Broadcast messages can be customised in the plugin configuration file.

## Usage

1. Download the plugin and place it in your BungeeCord server's plugins directory.
2. Restart the server.
3. Players with the required permission can use the command: `/divulgar <link>`.

## Plugin Configuration

The following example uses English messages. The command and permission identifiers remain unchanged.

```yaml
permissions:
  broadcast-partner: 'permission.divulgar'

messages:
  usage-correct: '&cCorrect usage: /divulgar <link>'
  broadcast-partner: '&b&lSERVER &7» &a%player% is sharing a link! &eVisit: &b%link%'
  without-permission: '&cYou do not have sufficient permissions.'
  is-console: '&cThis command can only be executed by players.'
```
