# StackShop Class API

This class extends JDialog, implements MouseListener and represents the game's combo shop. As is evident from this, it uses java swing. It pulls the race and ability images from the races and abilities in the GameController.stack.abilityStack and GameController.stack.raceStack ArrayLists using its getComboImage method and displays them in a separate window. By clicking on them, the player can assign them to him- or herself. The actual logic that happens when you click something is applied via the MouseListener's innate methods.



## Notable methods
| Method        | Description |
| ------------- |-------------|
| getComboImage(String location)| Fetches an image from "./assets/" + location + ".png", scales it and returns it as an ImageIcon.<br> **Sample invocation:** `ImageIcon a = getComboImage("races/orcs");`| 
| arrayDeterminator() | Since our game currently has a limited amount of races and abilities, this returns the smaller amount of the two. This is then used to limit the shop size, avoiding ArrayOutOfBounds errors. <br> **Sample invocation:** `ShopSize = arrayDeterminator();`|