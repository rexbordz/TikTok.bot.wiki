## Overview

TikTok.bot is configured using the `config.json` file located inside the TikTok.bot folder. This file controls your TikTok connection and how the app communicates with Streamer.bot.

## Example config.json

```
{
  "tiktok": {
    "uniqueId": "rexbordz"
  },
  "streamerbot": {
    "host": "127.0.0.1",
    "port": 8080,
    "endpoint": "/",
    "password": ""
  },
  "app": {
    "verbose": false,
    "logToConsole": false
  }
}
```

## Changing TikTok Username (Hot Swap)

You can change the `uniqueId` within Streamer.bot if the TikTok username is all you need to configure

1. Find the `TikTok.bot • [0] Set Username` action
2. Double click the following sub-action

   <img width="676" height="187" alt="image" src="https://github.com/user-attachments/assets/1dd862f8-6ec6-4301-ac77-625e54bfcf65" />
3. Enter your username in the `Values` field, then click `Ok`

   <img width="600" height="278" alt="image" src="https://github.com/user-attachments/assets/dfbb29ff-16bb-49f6-abe0-af9fceb2656c" />
4. Go to triggers > right click `Connect` > `Test Trigger` to connect
5. A toast notification will pop up to verify that it is attempting to connect to the new username

   <img width="367" height="135" alt="image" src="https://github.com/user-attachments/assets/b99b5eee-f7d1-46d4-8c3d-4129424d0293" />

## Configuration Fields (`config.json`)

### uniqueId
- Your TikTok username (without `@`)
- Example: `rexbordz`

### host
- Streamer.bot WebSocket host
- Default: `127.0.0.1`

### port
- Streamer.bot WebSocket port
- Default: `8080`

### endpoint
- Streamer.bot WebSocket endpoint
- Default: `/`

### password
- Streamer.bot WebSocket password
- Only required when WebSocket `Authentication` and `Enforce` are both turned on which is rarely the case. You can keep it blank if you never touched that option.

  <img width="1003" height="704" alt="image" src="https://github.com/user-attachments/assets/35d7a1d6-bf5d-4c93-beb6-f0d0427eccc3" />

### verbose
- Whether to add debug-level stuff to the log files. Leave untouched if you don't know what it does.
- Default: `false`

### logToConsole
- Whether to log to console app. You don't need this as this is mostly just for my own's sake.
- Default: `false`

## Editing the Configuration
1. Open `config.json` in a text editor (e.g., Notepad)
2. Update the values as needed

   > **DO NOT** erase the quotation marks if there are any in the field `" "`. Just replace the text values inside it. Some fields don't have it so just be cautious.
3. Save the file

## Common Issues

- Using `@username` instead of `username`
- Incorrect port configuration
- Accidentally removing any important `"` or `,` characters

## Resetting Configuration

If something goes wrong, you can restore the default settings using `config-example.json`. Just Copy and paste its contents into `config.json` and edit from there.

## Next Step

Now that TikTok.bot is configured, proceed to the [Triggers](https://github.com/rexbordz/TikTok.bot/wiki/III.-Triggers) page to learn how events are exposed and how to use them in Streamer.bot.






