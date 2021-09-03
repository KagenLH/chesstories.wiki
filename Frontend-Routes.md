# Frontend Routes

```
/
```
Displays the splash page of the application. Attempting to navigate anywhere else in the application without being logged in will result in a redirect to here.

```
/collections
```
Shows the existing collections in the application layed out in cards containing a preview image and some information about them. Clicking on one of the cards redirects to `/collections/:id`

```
/collections/:id
```
Shows the page of the collection with the ID matching the parameter from the URL. Shows a title, full description, the curator of the collection, how many games it contains, and for the owner of the collection exposes tabs for editing the collection and the games that it contains. Serves as the entry-point for playing through the games in the collection. Clicking on the "Start Collection" button will navigate to `/collections/:collectionId/games/1`

```
/collections/:collectionId/games/:gameNum
```
Presents the game applet for actually playing through the games of a collection. Will load the game from the collection with an ID matching the `collectionId` parameter and game from the list with the order number of `gameNum`.