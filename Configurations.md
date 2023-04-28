# Configurations
Here you will be able to read and understand all configuration files.

## Config file
| Name | Description | default | required |
| --- | --- | --- | --- |
| `config.version` | The config file version | 2.0.0 | yes |
| `config.creation` | The config file creation time | ? | yes |
| `hikari.sql.user` | The SQL username | root | yes |
| `hikari.sql.db` | The SQL Databasename | root | yes |
| `hikari.sql.pw` | The SQL password | yourpw | yes |
| `hikari.sql.host` | The SQL Server address | localhost | yes |
| `hikari.sql.port` | The SQL Server port | 3306 | yes |
| `hikari.sql.storage` | The SQL Typ | sqlite | yes |
| `hikari.sql.storageFile` | The SQL storage file | storage/Ree6.db | no |
| `hikari.sql.poolSize` | Hikari SQL pool size | 10 | yes |
| `heartbeat.url` | The URL to the Heartbeat-Server | none | no |
| `heartbeat.interval` | The Interval of the Heartbeat | 60 | no |
| `dagpi.apitoken` | Your Dagpi.xyz API-Token, for tweet image generation! | DAGPI.xyz API-Token | no |
| `amari.apitoken` | Your Amari API-Token, for Amari Level imports! | Amari API-Token | no |
| `sentry.dsn` | Your Sentry DSN, for error reporting!| yourSentryDSNHere | no |
| `spotify.client.id` | Your Spotify Application Client Id | yourspotifyclientid | no |
| `spotify.client.secret` | Your Spotify Application Client Secret | yourspotifyclientsecret | no |
| `twitch.client.id` | Your Twitch Application Client Id | yourtwitchclientid | no |
| `twitch.client.secret` | Your Twitch Application Client Secret | yourtwitchclientsecret | no |
| `twitter.consumer.key` | Your Twitter Application Consumer Key | yourTwitterConsumerKey | no |
| `twitter.consumer.secret` | Your Twitter Application Consumer Secret | yourTwitterConsumerSecret | no |
| `twitter.access.key` | Your Twitter Application Access Key | yourTwitterAccessKey | no |
| `twitter.access.secret` | Your Twitter Application Access Secret | yourTwitterAccessSecret | no |
| `reddit.client.id` | Your Reddit Application Client Id | yourredditclientid | no |
| `reddit.client.secret` | Your Reddit Application Client Secret | yourredditclientsecret | no |
| `instagram.username` | Your Instagram Username | yourInstagramUsername | no |
| `instagram.password` | Your Instagram Password | yourInstagramPassword | no |
| `bot.tokens.release` | Token used when set to release build. | ReleaseTokenhere | yes (downloaded from release page) |
| `bot.tokens.beta` | Token used when set to beta build. | BetaTokenhere| no |
| `bot.tokens.dev` | Token used when set to dev build. | DevTokenhere | yes (downloaded from CI) |

<!--- | `openai.apitoken` | Your OpenAI API-Token, for ChatGPT!| OpenAI API-Token | no | --->