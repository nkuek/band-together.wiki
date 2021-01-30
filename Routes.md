## `GET /login`
- Renders `login.pug` template containing login form
- form action: '/login'
- form method: 'POST'

## `GET /register`
- Renders `register.pug` template containing registration form
- form action: '/users'
- form method: 'POST'

## `POST /users`
- creates a new user
- logs user in
- redirects to '/'

## `GET /users/:id(\\+d)`
- Renders `user-profile.pug`
- Shows user's SongPosts and Notes

## `GET /`
- Renders `index.pug`
- template variables needed: user (current user), songPosts (array of songPosts from followed users)

## `GET /songposts/new`
- Renders `new-post.pug` template containing form to create a new post
- form action: '/songposts'
- form method: 'POST'

## `POST /songposts`
- creates a new SongPost
- redirects to `songposts/songPostId(songPostId is id of newly created songpost)`

## `GET /songposts/:id(\\+d)`
- render `songpost.pug`
- template variables needed: songpost (include songpost comments)

## `GET /songposts/:id(\\+d)/edit`
- renders `edit-songpost.pug`
- template variables needed: songpost
- form action: '/songposts/:id/edit'
- form method: 'POST'

## `POST /songposts/:id(\\+d)/edit`
- updates specific songpost
- redirects to `/songposts/songPostId`

## `POST /api/songposts/:id(\\+d)/notes`
- creates a new comment with songPostId === req.params.id
- route will be hit when a user submits the comment form for songpost

## `PUT /api/songposts/:id(\\+d)/notes/:noteId(\\d+)/edit
- updates specific note

## `GET /api/:filter`
- modifies the order of SongPosts
- will be either genre or most recent