Collections is a json file that is hosted from some source wether it would be github or another server.
the _json_ consists of a few values for each entry that aim to localize your game into a "Game Card"

an example can consist of
{
  "name": "Official Collection",
  "apps": [
    {
      "name": "Example HTML Game",
      "author": "Developer",
      "filename": "Link to game",
      "banner": "DataURI or Link",
      "description": "This is a game!",
      "version": "1.0.0",
      "color": "#FF0000"
    }
  ]
}

## Name
As the name implies this is the name of your collection. this is what will seperate and group your games in case someone uses a large library

## Apps
This entry takes an array of all of your collection's games

Inside of apps consists of:
***
### Name (again)
This is the game's name on the library this does not consitute the name displayed in areas such as window title and Discord RPC as they use the project's actual title and icon

### Author
This displays who made the game on the card, This can be whatever you feel like wether it's a game studio or one person put your representation as needed

### filename
The link to the game. This is locally downloaded onto the system as an HTML file

### Banner
This is the main image that shows on a game card. 
The size can be anything as long as in 16:9
**This recommends for a link to an image or a Data URI.**

### Description
This is your game's main description to describe what your game is.

### Version
This is the current version number of the game.

### Color
This is the color of the card. This will use a hexadecimal (#FF0000)

***