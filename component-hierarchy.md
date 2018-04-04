<h1>Apertr Component Hierarchy with Wireframes</h1>

<h2>Functional Component Hierarchy</h2>
<ul>
  <li>Root</li>
    <ul>
      <li>App</li>
        <ul>
          <li>NavBar (includes SessionButtonsContainer and SessionButtons components for the Session state)</li>
          <li>MainPage (components other than those of the Session state are rendered here</li>
          <li>Footer</li>
        </ul>
    </ul>
</ul>

<h2>NavBar</h2>
<ul>
  <li>Navbar</li>
    <ul>
      <li>Components</li>
        <ul>
          <li>TagsSearch (Search bar)</li>
            <ul>
              <li>Route: /#/
              <li>State: ui</li>
            </ul>
          <li>SessionButtonContainer & SessionButton</li>
            <ul>
              <li>State: session</li>
            </ul>
        </ul>
    </ul>
</ul>

![alt text](https://imgur.com/CSCOyyo.png)

<h2>Session</h2>
<ul>
  <li>SessionFormContainer and SessionForm</li>
  <ul>
    <li>Route: /#/login and /#/signup</li>
    <li>State: errors.login</li>
  </ul>
</ul>

![alt text](https://imgur.com/cG5P1G9.png)

<h2>User (logged in home/splash page)</h2>

<ul>
  <li>ProfileIndexContainer and PhotoIndex</li>
  <ul>
    <li>Route: /#/users/:userId</li>
    <li>State: photos, users</li>
    <li>Components:</li>
    <ul>
      <li>PhotoIndexItem</li>
      <ul>
        <li>State: photos[:id], users[:id]</li>
      </ul>
    </ul>
  </ul>
</ul>

![alt text](https://imgur.com/CZK99QJ.png)

<h2>Photos and Tags</h2>
<ul>
  <li>PhotoIndexContainer and PhotoIndex </li>
  <ul>
    <li>Route: /#/photos</li>
    <li>State: photos</li>
    <li>Components:</li>
    <ul>
      <li>PhotoIndexItem</li>
        <ul>
          <li>State: photo[:id]</li>
        </ul>
    </ul>
  </ul>
</ul>

![alt text](https://imgur.com/xywCx1C.png)

<ul>
  <li>PhotoShowContainer, PhotoShow, CommentsIndex, and TagIndex </li>
  <ul>
    <li>Route: /#/photos/:photoId</li>
    <li>State: photos[:id], users[:id], comments, tags</li>
    <li>Components:</li>
    <ul>
      <li>CommentIndexItem</li>
        <ul>
          <li>State: comments[:id], users[:id]</li>
        </ul>
      <li>TagIndexItem</li>
        <ul>
          <li>State: tags[:id]</li>
        </ul>
    </ul>
  </ul>
</ul>

![alt text](https://imgur.com/BwGU2TE.png)

<h2>Album</h2>
<ul>
  <li>AlbumShowContainer, UserShow, and PhotoIndex </li>
  <ul>
    <li>Route: /#/albums/:albumId</li>
    <li>State: albums[:id], users[:id], photos</li>
    <li>Components:</li>
    <ul>
      <li>PhotoIndexItem</li>
        <ul>
          <li>State: photos[:id]</li>
        </ul>
    </ul>
  </ul>
</ul>

![alt text](https://imgur.com/EjKwp9x.png)
