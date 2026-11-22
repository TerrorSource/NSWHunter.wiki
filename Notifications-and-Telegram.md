NSWHunter can tell you what it did through Telegram, Discord and Apprise, and can put a choice to you in Telegram
with buttons.

- [Adding a connection](#adding-a-connection)
- [Notification triggers](#notification-triggers)
- [Choosing in Telegram](#choosing-in-telegram)

![Settings > Connect](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/connect.png)

## Adding a connection

**Settings > Connect**, then **+** under Connections:

| Type | What to fill in |
|---|---|
| **Telegram** | The token of a bot (from @BotFather) and the chat ID: a number, with a minus in front for a group, or `@channelname` |
| **Discord** | The webhook of a channel (**Edit Channel > Integrations > Webhooks**) |
| **Apprise** | One or more [Apprise](https://github.com/caronc/apprise/wiki) addresses, separated by commas, for ntfy, Pushover, e-mail, Gotify and many more. For example `ntfy://ntfy.sh/my-secret-topic` |

You can add several, each with its own triggers: errors to one place and arrivals to another, for example. **Test**
sends a test message.

## Notification triggers

Each connection is only told what is ticked.

| Trigger | When |
|---|---|
| **On Grab** | A release was sent automatically |
| **On Arrival** | What was sent is in your library, or a game of the wishlist is |
| **On Download Failure** | A download failed, did not arrive, or was downloaded but never seen in the library |
| **On Manual Interaction Required** | Releases await your choice; and once per game, releases were found for a game of the wishlist |
| **On Health Issue** | A round did not finish |

A release you send yourself gives no **On Grab**: you were there.

## Choosing in Telegram

**Choose in Telegram** is a setting of a Telegram connection and is off until you switch it on. It also needs the
trigger **On Manual Interaction Required**. With it on, you get one message for every release that awaits your choice,
with the buttons **Download** and **Reject**. A press does the same as the button in the panel, and the message then
says what was done.

- At most 10 questions per round, the highest scores first; the rest follow in the next rounds. Every release is
  asked about once.
- Only the chat that is set as Chat ID can press the buttons. A press from anywhere else is ignored.
- Switched off, you get one message that says how many releases await your choice.

> [!WARNING]
> Switch it on only for a bot that NSWHunter has to itself. To see the presses, NSWHunter reads what the bot receives,
> and two programs cannot read one bot: the other one would miss its messages, or NSWHunter its presses. NSWHunter
> only listens to Telegram while a question is open.
