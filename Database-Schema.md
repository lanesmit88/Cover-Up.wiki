![The Database Schema](https://github.com/lanesmit88/Cover-Up/blob/main/images/drawSQL-export-2020-12-21_16_15.png)

## Users
* Unique index on email.
* Sequelize hasMany Albums association.
* Sequelize belongsToMany Genres through ArtistGenres association.
## Albums
* artistId references Users table.
* Sequelize belongsTo Users association.
* Sequelize hasMany Songs association. 
## Songs 
* albumId references Albums table.
* Sequelize belongsTo Albums association.
## ArtistGenres
* unique index on artistId and genreId
* artistId references Users table.
* genreId references Genres table.
* Sequelize belongsTo Users table association.
* Sequelize belongsTo Genres table association.