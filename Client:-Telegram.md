### Brief

_(Todo)_

### Supported Posts

_(Todo)_

### Configuration

To connect to [Telegram](https://telegram.org), this configuration must be placed under `.Clients` in `config.json` _(see [Configuring](https://github.com/electricduck/booski/wiki/Configuring) for more details)_.

```
"Telegram": {
    "Channel": "<channel>",
    "Token": "<token>"
}
```

> Placeholders (e.g. `<item>`) are referenced below as values you should change.

### Authorizing

_(Todo)_

#### Creating a Bot

_(Todo)_

#### Creating a Channel

_(Todo)_

### Testing

To test a connection to Telegram works, run:

```bash
booski start \
    --no-daemon \
    --no-connect-mastodon \
    --no-connect-x \
    --exit-connect
```

A **successful** connection to Telegram will output `✅ Connected to Telegram: @<your-telegram-bot-username> (<your-telegram-bot-id>)`. An **unsuccessful** connection to Telegram will output `⚠️ Unable to connect to Telegram` — this may just be a fluke ([downtime?](https://downforeveryoneorjustme.com/telegram)), but if the problem persists, see <a href="#Troubleshooting">Troubleshooting</a>.

### Troubleshooting

_(Todo)_