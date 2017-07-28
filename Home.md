### Welcome to the Snake wiki!

Here you can find corrections for the book 

## Chapter 3 - Making That Snake Slick

**page 47 :** wrong screenshot for the message "This Snake Game is AWESOME!"

**page 48 :** Code must be :

```Java
if (state == STATE.GAME_OVER) {
	layout.setText(bitmapFont, GAME_OVER_TEXT);
	bitmapFont.draw(batch, GAME_OVER_TEXT, Gdx.graphics.getWidth() / 2 - layout.width / 2, Gdx.graphics.getHeight() / 2 - layout.height / 2);
}
```

instead of:

```Java
if (state == STATE.GAME_OVER) {
	layout.setText(bitmapFont, GAME_OVER_TEXT);
	bitmapFont.draw(batch, GAME_OVER_TEXT, (viewport.getWorldWidth() - layout.width) / 2, (viewport.getWorldHeight() - layout.height) / 2);
}
```

as we didn't implemented viewport yet.

**page 51 :** for the drawScore method the code you can use:

```Java
String scoreAsString=Integer.toString(score);
bitmapFont.draw(batch, scoreAsString, viewport.getWorldWidth() / 2 - layout.width / 2,
 viewport.getWorldHeight() / 2 - layout.height / 2);
```

instead of: 

```Java
private void drawScore() {
	if (state == STATE.PLAYING) {
		String scoreAsString = Integer.toString(score);
		BitmapFont.TextBounds scoreBounds = bitmapFont.getBounds(scoreAsString);
		bitmapFont.draw(batch, scoreAsString, (Gdx.graphics.getWidth() - scoreBounds.width) / 2, (4 * Gdx.graphics.getHeight() / 5) - scoreBounds.height / 2);
	}
}
```


**page 53 :** However, also consider what would would happen if the screen size was half that 
size; in that case, the grid would also be half the size.