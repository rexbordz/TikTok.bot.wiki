## Overview

TikTok.bot exposes TikTok LIVE events as custom triggers in Streamer.bot.

Each trigger includes a set of arguments (`args`) that can be used in actions, conditions, and overlays.

## How Triggers Work

When a TikTok LIVE event occurs (e.g., chat, gift, follow), TikTok.bot sends data to the custom triggers in Streamer.bot.

Each trigger:
- Includes event-specific arguments (`args`) 
- Has a unique name (e.g., `TikTokChat`) which can be found in the args list as well

You can then use these args to make Streamer.bot do some actions upon certain events.

### Common Arguments

These arguments are shared across multiple TikTok events.

| Argument            | Type   | Description |
|--------------------|--------|------------|
| uniqueId           | string | TikTok username (without `@`) |
| nickname           | string | Display name of the user |
| userId             | string | Unique TikTok user ID |
| profilePictureUrl  | string | URL of the user's profile picture |
| createTime         | string | Timestamp of the event (Unix milliseconds) |
| msgId              | string | Unique identifier for the message/event |
| eventType          | string | Original TikTok event type (e.g., WebcastChatMessage) |

## Trigger List

### Chat

Triggered when a user sends a message in the chat.

**Event Name:** `TikTokChat`


| Argument                     | Type    | Description |
|-----------------------------|---------|-------------|
| comment                     | string  | The chat message text |
| isFollower                  | boolean | Whether the user follows the streamer |
| isGiftGiver                 | boolean | Whether the user has gifted the streamer |
| isSubscriber                | boolean | Whether the user is a subscriber |
| isModerator                 | boolean | Whether the user is a moderator |
| isMutualFollowingWithAnchor | boolean | Whether the user and the streamer follow each other |
| isAnchor                    | boolean | Whether the user is the streamer/anchor |
| topViewerRank               | number  | The user's top viewer rank, if present in badges |
| gifterLevel                 | number  | The user's gifter level, if present in badges |
| clubMemberLevel             | number  | The user's club member level, if present in badges |
| badges                      | array   | Array list of the user's TikTok badges |
| emotes                      | array   | Array list of emotes included in the chat message |
---

### Gift

Triggered when a user sends a gift during the stream.

There are two types of gift event triggers in the gift category:

* Gift received (Any) - triggered for any gift event received

  **Event Name:** `TikTokGift`

* Specific gift (e.g. `Rose (1)`) - triggered only for that specific gift event

  **Event Name:** `TikTokGift_{giftId}` (e.g., `TikTokGift_5655`)

> [!NOTE]
> TikTok sends multiple updates for repeatable (combo) gifts. This handler only fires when the gift is considered **final** (e.g., combo finished), so you won’t receive intermediate spam events.  

| Argument        | Type    | Description |
|-----------------|---------|-------------|
| defaultPattern  | string  | Default formatted message pattern from TikTok display text |
| repeatEnd       | number  | Indicates whether the gift combo has ended (`0` = false, `1` = true) |
| repeatCount     | number  | Number of times the gift has been repeated |
| comboCount      | number  | Current combo count for the gift |
| giftImageUrl    | string  | URL of the gift image |
| describe        | string  | Description text of the gift (`Sent {giftName}`) |
| giftId          | number  | Unique identifier of the gift |
| giftType        | number  | Type of gift (e.g., 1 = repeatable/combo gift) |
| diamondCount    | number  | Diamond/coin value of the gift |
| giftName        | string  | Name of the gift |
| isFollower      | boolean | Whether the user follows the streamer |
| isGiftGiver     | boolean | Whether the user has gifted the streamer |
| isSubscriber    | boolean | Whether the user is a subscriber |
| isModerator     | boolean | Whether the user is a moderator |
| isMutualFollowingWithAnchor | boolean | Whether the user and the streamer follow each other |
| isAnchor        | boolean | Whether the user is the streamer/anchor |
| topViewerRank   | number  | The user's top viewer rank, if present in badges |
| gifterLevel     | number  | The user's gifter level, if present in badges |
| clubMemberLevel | number  | The user's club member level, if present in badges |
| badges          | array   | Array list of the user's TikTok badges |
---

### Follow

Triggered when a user follows the stream.

**Event Name:** `TikTokFollow`

| Argument       | Type    | Description |
|----------------|---------|-------------|
| defaultPattern | string  | Default formatted message pattern from TikTok display text |
| topViewerRank  | number  | The user's top viewer rank, if present in badges |
| gifterLevel    | number  | The user's gifter level, if present in badges |
| clubMemberLevel| number  | The user's club member level, if present in badges |
| badges         | array   | Array list of the user's TikTok badges |

---

### Like

Triggered when a user sends likes to the stream.

**Event Name:** `TikTokLike`

| Argument        | Type    | Description |
|-----------------|---------|-------------|
| defaultPattern  | string  | Default formatted message pattern from TikTok display text |
| likeCount       | number  | Number of likes in this event |
| totalLikeCount  | number  | Total accumulated likes on the stream |
| topViewerRank   | number  | The user's top viewer rank, if present in badges |
| gifterLevel     | number  | The user's gifter level, if present in badges |
| clubMemberLevel | number  | The user's club member level, if present in badges |
| badges          | array   | Array list of the user's TikTok badges |

---

### Share

Triggered when a user shares the stream.

**Event Name:** `TikTokShare`

| Argument        | Type    | Description |
|-----------------|---------|-------------|
| defaultPattern  | string  | Default formatted message pattern from TikTok display text |
| shareCount      | number  | Number of shares in this event |
| topViewerRank   | number  | The user's top viewer rank, if present in badges |
| gifterLevel     | number  | The user's gifter level, if present in badges |
| clubMemberLevel | number  | The user's club member level, if present in badges |
| badges          | array   | Array list of the user's TikTok badges |

---

### Join

Triggered when a user joins the stream.

**Event Name:** `TikTokJoin`

| Argument        | Type    | Description |
|-----------------|---------|-------------|
| defaultPattern  | string  | Default formatted message pattern from TikTok display text |
| memberCount     | number  | Total number of members/viewers after the join event |
| topViewerRank   | number  | The user's top viewer rank, if present in badges |
| gifterLevel     | number  | The user's gifter level, if present in badges |
| clubMemberLevel | number  | The user's club member level, if present in badges |
| badges          | array   | Array list of the user's TikTok badges |

---

### Viewer Count (Room User)

Triggered every 2 seconds with stream statistics updates.

**Event Name:** `TikTokRoomUser`

| Argument      | Type    | Description |
|---------------|---------|-------------|
| viewerCount   | number  | Current number of viewers in the stream |
| ranksList     | array   | List of ranked users with coin counts and profile info |
| popularity    | number  | Popularity metric of the stream |
| totalUser     | number  | Total number of users in the room |
| anonymous     | number  | Number of viewers that are not logged in |

---

### Pinned Message

Triggered when a message is pinned in the stream.

**Event Name:** `TikTokRoomPin`

| Argument                     | Type    | Description |
|-----------------------------|---------|-------------|
| comment                     | string  | The pinned message text (from chat or gift event) |
| method                      | string  | Underlying TikTok method type (e.g., WebcastChatMessage or WebcastGiftMessage) |
| pinTime                     | number  | Timestamp indicating when the message was pinned |
| pinId                       | string  | Unique identifier for the pinned message |
| displayDuration             | number  | Duration (in seconds) the pin is displayed |
| isFollower                  | boolean | Whether the user follows the streamer |
| isGiftGiver                 | boolean | Whether the user has gifted the streamer |
| isSubscriber                | boolean | Whether the user is a subscriber |
| isModerator                 | boolean | Whether the user is a moderator |
| isMutualFollowingWithAnchor | boolean | Whether the user and the streamer follow each other |
| isAnchor                    | boolean | Whether the user is the streamer |
| topViewerRank               | number  | The user's top viewer rank, if present in badges |
| gifterLevel                 | number  | The user's gifter level, if present in badges |
| clubMemberLevel             | number  | The user's club member level, if present in badges |
| badges                      | array   | Array list of the user's TikTok badges |
| emotes                      | array   | Array list of emotes included in the pinned message |

---

### Super Fan

Triggered when a user is recognized as a Super Fan.

**Event Name:** `TikTokSuperFan`

| Argument        | Type    | Description |
|-----------------|---------|-------------|
| defaultPattern  | string  | Default formatted message pattern from TikTok barrage content |
| subType         | number  | Subtype of the super fan event |
| topViewerRank   | number  | The user's top viewer rank, if present in badges |
| gifterLevel     | number  | The user's gifter level, if present in badges |
| clubMemberLevel | number  | The user's club member level, if present in badges |
| badges          | array   | Array list of the user's TikTok badges |

---

### Super Fan Box

Triggered when a super fan box received.

**Event Name:** `TikTokSuperFanBox`

| Argument           | Type    | Description |
|--------------------|---------|-------------|
| envelopeEventType  | string  | Type of envelope event (always `"superFanBox"` for this trigger) |
| defaultPattern     | string  | Default formatted message pattern from TikTok display text |
| display            | boolean | Whether the envelope is currently displayed |
| peopleCount        | number  | Number of users participating in the super fan box |
| topViewerRank      | number  | The user's top viewer rank, if present in badges |
| gifterLevel        | number  | The user's gifter level, if present in badges |
| clubMemberLevel    | number  | The user's club member level, if present in badges |
| badges             | array   | Array list of the user's TikTok badges |

---

## Next Step

Want to build custom overlays or widgets? Check out the [WebSocket Integration](https://github.com/rexbordz/TikTok.bot/wiki/IV.-WebSocket-Integration) page.