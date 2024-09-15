### Brief

_(Todo)_

### Supported Posts

_(Todo)_

### Configuration

To connect to [X](https://x.com), this configuration must be placed under `.Clients` in `config.json` _(see [Configuring](https://github.com/electricduck/booski/wiki/Configuring) for more details)_.

```
"X": {
    "AccessSecret": "<access-secret>",
    "AccessToken": "<access-token>,
    "ApiKey": "<api-key>",
    "ApiSecret": "<api-secret>"
}
```

> Placeholders (e.g. `<item>`) are referenced below as values you should change.

### Authorizing

1. Navigate to [developers.x.com](https://developers.x.com) to access **X Developer Platform**<br />![image](https://github.com/user-attachments/assets/4af92ed6-b5f8-4c9b-8b7f-c38827d0d0a6)
2. Select **Developer Portal** from the navigation bar<br />If you've never setup a "Use Case" before:
    1. Select **Sign up for Free Account** (hint: scroll down to see this; its sneakily hidden away)
    2. On the **Describe all of your use cases of Twitter's data and API** text area enter at least 300 characters of nonsense; agree all the terms; ~~sign your soul away to Elon Musk himself;~~ select **Submit**<br />_If you're struggling, [ask an AI](https://duckduckgo.com/?q=DuckDuckGo+AI+Chat&ia=chat&duckai=1) to generate this for you. Fight fire with fire._
3. On entering the **X Developer Portal**, select **Projects & Apps** and choose an app to use.<br />_If you've just created your X Developer Portal account, there will be one pre-defined project and app created for you (named something similar to `Default project-1234567890123456789` and `1234567890123456789<your-x-username>` respectively. Do not use an app already being utilized by something else._
4. Scroll to **User authentication settings** and select **Set up**. Set:
    1. **App permissions** to **Read and write**
    2. **Type of App** to **Web App, Automated App or Bot**
    3. **App info** to:
        1. **Callback URI / Redirect URL** to `https://example.com`
        2. **Website URL** to `https://example.com`<br />_As Booski doesn't run any sort of web server, neither of these values matter. You may choose a different one for **Website URL** if you wish._
5. Select **Save** (and any extra confirmation dialogues/pages)<br />_Ignore the **Client ID** and **Client Secret** values for now; we can fetch them after this._
6. On returning to your app settings, select **Keys and tokens**
   1. Select **Regenerate** on **API Key and Secret** (and any extra confirmation dialogues)<br />_Regenerating these keys will disable any previous keys._
       1. Use **API Key** for `<api-key>`
       2. Use **API Key Secret** for `<api-secret>`
   2. Select **Regenerate** on **Access Token and Secret** (and any extra confirmation dialogues)<br />_Regenerating these keys will disable any previous keys._
       1. Use **Access Token** for `<access-token>`<br />_Pay attention the configuration being in alphabetical order, and make sure you don't place this in `<access-secret>` by accident._
       2. Use **Access Token Secret** for `<access-secret>`

### Testing

To test a connection to X works, run:

```bash
booski start \
    --no-daemon \
    --no-connect-mastodon \
    --no-connect-telegram \
    --exit-connect
```

A **successful** connection to X will output `✅ Connected to X: @<your-x-username>`. An **unsuccessful** connection to X will output `⚠️ Unable to connect to X` — this may just be a fluke ([downtime?](https://downforeveryoneorjustme.com/twitter)), but if the problem persists, see <a href="#Troubleshooting">Troubleshooting</a>.

### Troubleshooting

_(Todo)_