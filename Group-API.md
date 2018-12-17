<h3>Get Groups <i>GET</i></h3>
<pre>movie.scorewinner.ch/api/group</pre>
<h4>Params</h4>
<p><b>sessionId</b> String required</p>
<h4>Response</h4>
<p>Group List</p>
<pre>
[
  {
    "id": 1,
    "name": "teeeee"
  },
  {
    "id": 2,
    "name": "testsaase"
  }
]
</pre>
<hr>
<h3>Get Group Users<i>GET</i></h3>
<pre>movie.scorewinner.ch/api/group/{groupId}</pre>
<h4>Params</h4>
<p><b>sessionId</b> String required</p>
<h4>Response</h4>
<p>User List</p>
<pre>
{
  "id": 1,
  "name": "teeeee",
  "users": [
    {
      "id": 1,
      "name": "PrimaryUser",
      "group": {
        "id": 1,
        "name": "teeeee"
      },
      "role": 2,
      "admin": true
    },
    {
      "id": 3,
      "name": "bluuuube",
      "group": {
        "id": 1,
        "name": "teeeee"
      },
      "role": 1,
      "admin": false
    }
  ]
}
</pre>