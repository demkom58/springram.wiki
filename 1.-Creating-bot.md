# 1. Bot creation

Open [@BotFather](https://t.me/BotFather) bot in telegram and create new bot, or get token of existing bot.

Creating process displayed on image:

![Bot creating process](https://i.ibb.co/pZ4X9hF/image-2022-01-12-23-21-08.png)

# 2. Simple way of creation bot in Springram
The simple way is to specify the values 'bot.token' and 'bot.username' in your application.yml/properties.

```yaml
bot:
  token: 'specify here bot token, that your get on step 1'
  username: 'specify here bot username'
```

You can find example [here](https://github.com/demkom58/SparkBot/blob/master/src/main/resources/application.yml).

# 3. Creating bot with own implementation

To create your own bot implementation, all you need to do is extend TelegramLongPollingBot and annotate the class with the @Component annotation.

An example is shown below.

```java
@Component
public class TelegramLongPollingBotOwnImpl extends TelegramLongPollingBot {
    private final String token = "token here";
    private final String username = "bot username here";
    private final TelegramCommandDispatcher commandDispatcher;

    @Autowired
    public TelegramLongPollingBotOwnImpl(TelegramCommandDispatcher commandDispatcher) {
        this.commandDispatcher = commandDispatcher;
    }

    @Override
    public String getBotUsername() {
        return token;
    }

    @Override
    public String getBotToken() {
        return username;
    }

    @Override
    public void onUpdateReceived(Update update) {
        try {
            commandDispatcher.dispatch(update, this);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```