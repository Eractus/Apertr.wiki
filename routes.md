<h1>Routes</h1>

<h2>HTML</h2>
<ul>
  <li>GET / StaticPagesController#root</li>
</ul>

<h2>API Endpoints</h2>
<h3>users</h3>
<ul>
  <li>POST /api/users - sign up</li>
</ul>
<h3>session</h3>
<ul>
  <li>POST /api/session - log in</li>
  <li>DELETE /api/session - log out</li>
</ul>
<h3>photos</h3>
<ul>
  <li>GET /api/photos - returns relevant photos (based on data/params)</li>
  <li>GET /api/photos/:id - returns a photo</li>
  <li>POST /api/photos - creates a photo</li>
  <li>PATCH /api/photos/:id - update a photo</li>
  <li>DELETE /api/photos/:id - remove a photo</li>
</ul>
<h3>albums</h3>
<ul>
  <li>GET /api/albums/:id - returns an album</li>
  <li>POST /api/albums - create an album</li>
  <li>PATCH /api/albums/:id - update an album</li>
  <li>DELETE /api/albums/:id - remove an album</li>
</ul>
<h3>comments</h3>
<ul>
  <li>POST /api/photos/:photo_id/comments - add a comment</li>
  <li>DELETE /api/comments/:id - remove a comment</li>
</ul>
<h3>tags</h3>
<ul>
  <li>POST /api/tags - create a tag</li>
  <li>DELETE /api/tags/:id - remove a tag</li>
</ul>

<h3>photo_tags</h3>
<ul>
  <li>POST /api/photos/:photo_id/tags - add a tag to a photo</li>
  <li>DELETE /api/photos/:photo_id/tags/:id - remove a tag from a photo</li>
</ul>

<hr>

<h2>Frontend Routes</h2>
<ul>
  <li>/ - splash page</li>
  <li>/login</li>
  <li>/signup</li>
  <li>/explore - recent photos</li>
  <li>/users/:userId - user profile</li>
  <li>/photos/new - upload new photo</li>
  <li>/photos/:photoId - photo show</li>
  <li>/photos/:photoId/edit - update a photo</li>
  <li>/albums/new - create new album</li>
  <li>/albums/:albumId/ - album show</li>
  <li>/albums/:albumId/edit - update an album</li>
</ul>