API Endpoints:

Users:
1. GET /api/users/:id   profile page/link to users who upload track or compiled playlist (:show)
2. POST /api/users -Create a new user account (:create)
3. DELETE /api/users/:id -Delete user account (:destroy)
4. PATCH /api/users/:id -Change user account information (:update)
5. *GET /api/users -Search for other users (:index)

Tracks:
1. GET /api/tracks -search tracks/ create lists (:index)
2. GET /api/tracks/:id -track page (:show)
3. POST /api/tracks -Create new track
4. PATCH /api/tracks/:id -edit track details
5. DELETE /api/tracks/:id -remove track

Comments: 
1. POST /api/comments -create comment
2. PATCH /api/comments/:id -edit comment
3. DELETE /api/comments/:id -remove comment

Follows or Likes

FRONTEND:
1. /login *removed in favor of a modal
2. /signup *removed in favor of a modal
3. /tracks -all tracks
4. */tracks/discover -lists of tracks grouped by artist/genre/creation time 
5. */tracks/chart  -list of tracks ordered by number of plays
6. /tracks/new -create track
7. /tracks/:trackId -track show page
8. /tracks/:trackId/edit
9. /users/:userId -user profile
10. */users/:userId/stream  -list of recently listened to tracks for a user
11. */users/:userId/tracks  -list of tracks created by user


