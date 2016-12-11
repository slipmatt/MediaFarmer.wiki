**MediaFarmer** is a democratic music system which allows the user to choose the music rather than a DJ. Anyone with access to the network on which the service runs can queue a track, upvote, downvote or add to the user's own favourites list.

#Installation Instructions
* Run the Script in the **Db Scripts** Folder to create your tables
* Create a hard symbolic link to your Music or Media folder to  **Music Farm v2/Content/Media**
* Run **/Track/RecursiveSearch** to search the Media Folder and add tracks to the DB

##Creating the hard symbolic link 
`mklink /J [MediaFolderInMediaFarmer] [SourceMediaFolder]`


