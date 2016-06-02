To test the bot, which is **required for new commits or pull requests** , simply run it for a long time - 30 games  is the minimum but more is appreciated. Scores will be collected in the `bot.scores` variable, which can be viewed with the browser's developer console.

You can conserve resources (and therefore run more bots in parallel!) by commenting out `original_redraw()` in the `oefTimer` function. This prevents the game graphics from rendering, but the bot operates as normal.

**NOTE** : In Chrome, to get full CPU usage, a tab must be in the **foreground**. To run many bots simultaneously, launch separate Chrome windows each with one slither.io tab in the foreground.

Example:
![screenshot of 12 bots running](http://i.imgur.com/9QaS5LD.png)