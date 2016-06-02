>The bot can be run with very minimal graphics by commenting out original_redraw() from the loop and turning off visual debugging. Although nothing will draw in the browser now other than overlay the bot plays fine.

To test the bot, simply run it for a long time. Scores will be collected in the `bot.scores` variable, which can be viewed with the browser's developer console.

You can conserve resources (and therefore run more bots in parallel!) by commenting out `original_redraw()` in the `oefTimer` function. This prevents the game graphics from rendering, but the bot operates as normal.

In Chrome, to get full CPU usage, a tab must be in the foreground. To run many bots simultaneously, launch separate Chrome windows each with one slither.io tab in the foreground.