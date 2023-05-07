![placeholderbanner](https://i.gyazo.com/8cddc62f289dbfcde5b01fc123c3ef49.png)
## PlaceHolderAPI
TDRPlaytime also gives you access to the collected data so you can use it with other plugins. So this plugin is an expansion to the PlaceHolderApi. You can use the following data:

| Data type | Explanation |
|-----------|-------------|
| %tdrplaytime_time% | Show full time such as / playtime |
| %tdrplaytime_days_number% | Show your online days as a number |
| %tdrplaytime_hour_number% | Show your online hours as a number |
| %tdrplaytime_minutes_number% | Show your online minutes as a number |
| %tdrplaytime_seconds_number% | Show your seconds as a number online |
| %tdrplaytime_total_hour_number% | Show the total (including days) amount of hours as a number |
| %tdrplaytime_top_names_{1-10}% | Show the name of one of the top 10 to let this work you need to replace the {1-10} with a number from 1 to 10 |
| %tdrplaytime_top_time_{1-10}% | Showing you the time of the top 10 |
| %tdrplaytime_top_time_{1-10}_seconds% | Shows the number of seconds the top player has played |
| %tdrplaytime_top_time_{1-10}_minutes% | Shows the number of minutes the top player has played |
| %tdrplaytime_top_time_{1-10}_hours% | Shows the number of hours the top player has played |
| %tdrplaytime_top_time_{1-10}_days% | Shows the number of days the top player has played |

***

![apibanner](https://i.gyazo.com/4dd5fe6069cdb015e80fcf3400466c2a.png)

## API
This plugin also gives you two events you can listen to. These events can be used in your own plugins.
* PlayTimeCheckEvent is executed every time there is a check.
* PlayTimeUpdatePlayerEvent runs on every player. When the playtime is updated at this event, you can request the old time and the new time of the player.
To use the API I recommend to use [this](https://jitpack.io/#TheDutchRuben/TDRPlaytime/1.9) Maven repo.