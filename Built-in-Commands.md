- [Built-in commands](#built-in-commands)
  * [as or runas](#as-or-runas)
    + [Example](#example)
  * [ban or unban](#ban-or-unban)
    + [Example: ban user](#example--ban-user)
    + [Example: unban user](#example--unban-user)
    + [Example: list bans](#example--list-bans)
  * [chat](#chat)
    + [Example: list chats](#example--list-chats)
    + [Example: get chat info](#example--get-chat-info)
  * [confirm](#confirm)
    + [Example: confirm last prompt](#example--confirm-last-prompt)

# Built-in commands

Manebot provides more than **20** built-in commands, most of which are only used for system administration.

This page documents these built-in commands in Manebot.

## as or runas
**Description:** Runs a command as another user.

### Example
Runs "*ping*" as *root*.
```
as root ping
```

## ban or unban
**Description:** Manages user bans.

### Example: ban user
Bans "*baduser*" with the message, "*You've been bad.*".  They could see this message when they run commands.
```
ban baduser You've been bad.
```

Bans "*baduser*" with no message.
```
ban baduser
```

### Example: unban user
Unbans "*baduser*".
```
unban baduser
```

### Example: list bans
Lists all bans.
```
ban list
```

Lists ban for a user.
```
ban list baduser
```

## chat
**Description**: Manages chats. Chats are the network-level representation of text/communication channels. These can be *private*, where a single user speaks to the bot, or *public*, where multiple users speak in a single chat. Chats are provided by their respective *platforms*, such as Discord.

### Example: list chats
Lists all chats for a platform. Note that, for the first command, you must have the Discord plugin installed, and it must also be **enabled**.
```
chat list discord
chat list console
```

### Example: get chat info
Gets chat information for a specific chat. You must specify a *platform*, then *chat ID* on that Platform to get information for a chat.
```
chat info discord 5919033825404
chat info console std
```

## confirm
**Description:** Confirms a pending prompt. Prompts can be broadcast for users when, for example, someone is trying to associate their platform account with a specific username.

### Example: confirm last prompt
Confirms the last prompt, and executes the action associated with it.
```
confirm
```