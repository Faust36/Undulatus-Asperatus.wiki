Table: Users 
1. username, not null, unique
2. session token, not null
3. password digest, not null
4. profile thumbnail image url
5. profile banner image url 
6. City
7. Country
8. Bio
9. firstname
10. lastname

Associations: 
1. Tracks(has_many) 
2. Likes(Join Table/Polymorphic)
3. Reposts(Join Table for Users and Tracks)
4. *Albums(has_many) 
5. *Playlists(has_many) 
6. (*Followers, *Following through Follows Join table)
7. *Stations(has_many) 
8. *Comments(Join Table)
9. *Links(has_many) 
---------------------------------------------------------
Table: Tracks
1. Title, not null
2. Music file/content, not null
3. artist_id, foreign key points to user, not null
4. album_artwork_url
5. Genre
6. *Album_id, foreign key points to Album


Associations: 
1. Artist(belongs_to)
2. Likes(Join Table)
3. Reposts(Join Table for Tracks and Users)
4. * Lists(Join table for Tracks and Playlists/Albums)
5. *Comments(Join Table)
-------------------------------------------------------
Table: Reposts (JOIN)
1. reposter_id, foreign key points to user, not null
2. reposted_id, foreign key points to track, not null

Associations:
1. Reposter (belongs_to)
2. Reposted (belongs_to)
------------------------------------------------------------
*Table: Albums/Playlists
*Table: Likes(JOIN)
*Table: Follows(JOIN)
*Table: Lists
*Table: Comments
