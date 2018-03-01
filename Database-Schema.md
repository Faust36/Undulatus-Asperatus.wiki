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
2. Comments(has_many), CommentedTracks(through comments)
3. *Reposts(Join Table for Users and Tracks)
4. *Albums(has_many) 
5. *Playlists(has_many) 
6. (*Followers, *Following through Follows Join table)
7. *Stations(has_many) 
8. *Likes(Join Table/Polymorphic)
9. *Links(has_many) 
---------------------------------------------------------
Table: Tracks
1. Title, not null
2. Music file/content, not null
3. artist_id, foreign key points to user, not null
4. album_artwork_url
5. Genre
6. *album_id, foreign key points to album


Associations: 
1. Artist(belongs_to)
2. Comments(has_many), Commenters(through comments)
3. *Likes(Join Table)
4. *Reposts(Join Table for Tracks and Users)
5. *Lists(Join table for Tracks and Playlists/Albums)

-------------------------------------------------------
Table: Comments
1. body
2. author_id, foreign key points to user
3. track_id, foreign key points to track
4. *track_timestamp

Associations: 
1. Author(belongs_to)
2. Track(belongs_to)
----------------------------------------------------------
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

