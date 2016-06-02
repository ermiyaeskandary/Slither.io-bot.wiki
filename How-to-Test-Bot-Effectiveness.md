To test the bot, simply run it for a long time. Scores will be collected in the `bot.scores` variable, which can be viewed with the browser's developer console.

You can conserve resources (and therefore run more bots in parallel!) by commenting out `original_redraw()` in the `oefTimer` function. This prevents the game graphics from rendering, but the bot operates as normal.

In Chrome, to get full CPU usage, a tab must be in the foreground. To run many bots simultaneously, launch separate Chrome windows each with one slither.io tab in the foreground.

![screenshot of 12 bots running](http://i.imgur.com/9QaS5LD.png)