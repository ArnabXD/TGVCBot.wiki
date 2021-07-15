| Name        | Description                                                                            | Required |
|-------------|----------------------------------------------------------------------------------------|----------|
| API_ID      | Your telegram app's API_ID. Get it from https://my.telegram.org/apps                   | True     |
| API_HASH    | Your telegram app's API_HASH. Get it from https://my.telegram.org/apps                 | True     |
| BOT_TOKEN   | Bot Token from @BotFather                                                              | True     |
| LOG_CHANNEL | Chat ID of Channel/Group to keep logs. (Make sure to add VC User and Bot to the group) | True     |
| SESSION     | GramJS/Telethon session string of the VC User                                          | True     |
| OWNER_Id    | Your telegram user ID                                                                  | True     |
| CODEC       | Custom codec support. Default Value : `-c copy`                                        | False    |