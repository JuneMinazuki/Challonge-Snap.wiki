## Commands
The bot uses **Slash Commands**. Ensure the bot has `Use Application Commands` permission in your server.

| Command    | Usage                      | Description                                                   |
| :---       | :---                       | :---                                                          |
| `/bracket` | `/bracket <tournament_id>` | Fetches the Challonge bracket and posts the rendered bracket. |
| `/info`    | `/info`                    | Get current active tournament ID.                             |
| `/update`  | `/update`                  | Forces an immediate refresh of the currently active bracket.  |
| `/clear`   | `/clear`                   | Clear all data and stop tracking any bracket.                 |

## Supported Formats

The rendering engine currently supports the following tournament structures:
- Single Elimination
- Double Elimination
- Swiss Stage
- Round Robin

**Notes** For `/bracket`, use the ID found in your tournament URL. For example, if your URL is `challonge.com/my_summer_slam`, your ID is `my_summer_slam`.