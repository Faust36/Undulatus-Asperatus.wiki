API Endpoints:

Users:
GET /api/users/:id   profile page/link to users who upload track or compiled playlist (:show)
POST /api/users -Create a new user account (:create)
DELETE /api/users/:id -Delete user account (:destroy)
PATCH /api/users/:id -Change user account information (:update)
*GET /api/users -Search for other users (:index)

Tracks:
GET /api/tracks -search tracks/ create lists (:index)
GET /api/tracks/:id -track page (:show)
POST /api/tracks -Create new track
PATCH /api/tracks/:id -edit track details
DELETE /api/tracks/:id -remove track

Comments: 
POST /api/comments -create comment
PATCH /api/comments/:id -edit comment
DELETE /api/comments/:id -remove comment

*Follows or Likes


FRONTEND:
/login
/signup
/tracks -all tracks
*/tracks/discover -lists of tracks grouped by artist/genre/creation time 
*/tracks/chart  -list of tracks ordered by number of plays
/tracks/new -create track
/tracks/:trackId -track show page
/tracks/:trackId/edit
/users/:userId -user profile
*/users/:userId/stream  -list of recently listened to tracks for a user
*/users/:userId/tracks  -list of tracks created by user


