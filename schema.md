<h1>Database Schema</h1>

<h2>users</h2>
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>first_name</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>last_name</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>profile_pic_url</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>session token</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

<h2>photos</h2>
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>album_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>img_url</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

<h2>albums</h2>
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>owner_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

<h2>comments</h2>
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>photo_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

<h2>tags</h2>
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>word</td>
    <td>string</td>
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

<h2>photo tags</h2>
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>photo_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>tag_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>