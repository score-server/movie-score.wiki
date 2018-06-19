<table>
    <tr>
        <td>API Documentation</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Class</td>
        <td>Method</td>
        <td>Path</td>
        <td>Path Variable</td>
        <td>Parameter</td>
        <td>Method</td>
        <td>Response OK</td>
        <td>Response NOK</td>
        <td>Description</td>
    </tr>
    <tr>
        <td>Login</td>
        <td>login(String, String, HttpServletResponse)</td>
        <td>/login</td>
        <td></td>
        <td>name, password</td>
        <td>POST</td>
        <td>103</td>
        <td>201</td>
        <td>Login to application with username and password, saves a sessionid to the cookies</td>
    </tr>
    <tr>
        <td>Register</td>
        <td>register(String, String)</td>
        <td>/register</td>
        <td></td>
        <td>name, password</td>
        <td>POST</td>
        <td>101</td>
        <td>203, 205</td>
        <td>Adds a new user to the database with the default role "1"</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>User</td>
        <td>getUsers()</td>
        <td>/user</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"name":"losman","role":2},{"id":2,"name":"Testmann","role":1}]</td>
        <td></td>
        <td>Returns a json list of all users</td>
    </tr>
    <tr>
        <td>User</td>
        <td>getOneUser(String)</td>
        <td>/user/{userId}</td>
        <td>userId</td>
        <td></td>
        <td>GET</td>
        <td>{"id":2,"name":"Testmann","role":1}</td>
        <td></td>
        <td>Returns a json class of the requested user</td>
    </tr>
    <tr>
        <td>User</td>
        <td>searchUsers(String)</td>
        <td>/user/search/{searchParam}</td>
        <td>searchParam</td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"name":"losman","role":2},{"id":2,"name":"Testmann","role":1}]</td>
        <td></td>
        <td>Returns a json list of all users containing the searchparam in the username</td>
    </tr>
    <tr>
        <td>User</td>
        <td>setRole(String, String)</td>
        <td>/user/{userId}/role/{role}</td>
        <td>userId, role</td>
        <td></td>
        <td>POST</td>
        <td>102</td>
        <td>204</td>
        <td>Edit user roles with this POST request</td>
    </tr>
    <tr>
        <td>User</td>
        <td>setUsername(String, String)</td>
        <td>/user/{userId}/name</td>
        <td></td>
        <td>name</td>
        <td>POST</td>
        <td>102</td>
        <td>204, 205</td>
        <td>Edit the username the user with the userId</td>
    </tr>
    <tr>
        <td>User</td>
        <td>setPassword(String, String)</td>
        <td>/user/{userId}/password</td>
        <td></td>
        <td>password</td>
        <td>POST</td>
        <td>102</td>
        <td>204, 205</td>
        <td>Edit the password the user with the userId</td>
    </tr>
    <tr>
        <td>CurrentUser</td>
        <td>getCurrentUser(HttpServletRequest)</td>
        <td>/currentuser</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>{"id":1,"name":"losman","role":1}</td>
        <td></td>
        <td>Returns a json class of the currently loggedin user</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Movie</td>
        <td>getMovies()</td>
        <td>/movie</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"title":"Deadpool
            2","videoPath":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\movie\\Deadpool
            2 2018
            1080p.mp4","backgroundImg":"https://image.tmdb.org/t/p/original/3P52oz9HPQWxcwHOwxtyrVV1LKi.jpg","caseImg":"https://image.tmdb.org/t/p/original/to0spRl1CMDvyUbOnbb4fTk3VAd.jpg","descript":"Wisecracking
            mercenary Deadpool battles the evil and powerful Cable and other bad guys to save a boy's
            life.","genres":[{"name":"Action"},{"name":"Comedy"},{"name":"Science
            Fiction"}],"comments":[],"year":"2018","quality":"1080p","runtime":119,"popularity":217.858604,"voteAverage":7.8}]
        </td>
        <td></td>
        <td>Returns a json list of all movies</td>
    </tr>
    <tr>
        <td>Movie</td>
        <td>getOneMovie(String)</td>
        <td>/movie/{movieId}</td>
        <td>movieId</td>
        <td></td>
        <td>GET</td>
        <td>{"id":1,"title":"Deadpool
            2","videoPath":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\movie\\Deadpool
            2 2018
            1080p.mp4","backgroundImg":"https://image.tmdb.org/t/p/original/3P52oz9HPQWxcwHOwxtyrVV1LKi.jpg","caseImg":"https://image.tmdb.org/t/p/original/to0spRl1CMDvyUbOnbb4fTk3VAd.jpg","descript":"Wisecracking
            mercenary Deadpool battles the evil and powerful Cable and other bad guys to save a boy's
            life.","genres":[{"name":"Action"},{"name":"Comedy"},{"name":"Science
            Fiction"}],"comments":[],"year":"2018","quality":"1080p","runtime":119,"popularity":217.858604,"voteAverage":7.8}
        </td>
        <td></td>
        <td>Returns a json class of the requested movie</td>
    </tr>
    <tr>
        <td>Movie</td>
        <td>searchMovie(String)</td>
        <td>/movie/search/{searchParam}</td>
        <td>searchParam</td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"title":"Deadpool
            2","videoPath":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\movie\\Deadpool
            2 2018
            1080p.mp4","backgroundImg":"https://image.tmdb.org/t/p/original/3P52oz9HPQWxcwHOwxtyrVV1LKi.jpg","caseImg":"https://image.tmdb.org/t/p/original/to0spRl1CMDvyUbOnbb4fTk3VAd.jpg","descript":"Wisecracking
            mercenary Deadpool battles the evil and powerful Cable and other bad guys to save a boy's
            life.","genres":[{"name":"Action"},{"name":"Comedy"},{"name":"Science
            Fiction"}],"comments":[],"year":"2018","quality":"1080p","runtime":119,"popularity":217.858604,"voteAverage":7.8}]
        </td>
        <td></td>
        <td>Returns a json list of all movies containing the searchparam in the title</td>
    </tr>
    <tr>
        <td>Movie</td>
        <td>getMoviesForGenre(String)</td>
        <td>/movie/genre/{genreParam}</td>
        <td>genreParam</td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"title":"Deadpool
            2","videoPath":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\movie\\Deadpool
            2 2018
            1080p.mp4","backgroundImg":"https://image.tmdb.org/t/p/original/3P52oz9HPQWxcwHOwxtyrVV1LKi.jpg","caseImg":"https://image.tmdb.org/t/p/original/to0spRl1CMDvyUbOnbb4fTk3VAd.jpg","descript":"Wisecracking
            mercenary Deadpool battles the evil and powerful Cable and other bad guys to save a boy's
            life.","genres":[{"name":"Action"},{"name":"Comedy"},{"name":"Science
            Fiction"}],"comments":[],"year":"2018","quality":"1080p","runtime":119,"popularity":217.858604,"voteAverage":7.8}]
        </td>
        <td></td>
        <td>Returns a json list of all movies containing the genreparam</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Series</td>
        <td>getAllSeries()</td>
        <td>/serie</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"title":"breaking
            bad","seasons":[{"id":1,"episodes":[{"id":1,"comments":[{"id":3,"user":{"id":1,"name":"losman","role":1},"comment":"test
            comment3"},{"id":2,"user":{"id":1,"name":"losman","role":1},"comment":"test
            comment"}],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\breaking
            bad s1e1 2018
            1080p.mp4","quality":"1080p","episode":1},{"id":2,"comments":[],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\breaking
            bad s1e2 2018
            1080p.mp4","quality":"1080p","episode":2}],"season":1,"year":"2018"}],"genres":[{"name":"Drama"}],"descript":"When
            Walter White, a New Mexico chemistry teacher, is diagnosed with Stage III cancer and given a prognosis of
            only two years left to live, he becomes filled with a sense of fearlessness and an unrelenting desire to
            secure his family's financial future at any cost as he enters the dangerous world of drugs and
            crime.","caseImg":"https://image.tmdb.org/t/p/original/1yeVJox3rjo2jBKrrihIMj7uoS9.jpg","backgroundImg":"https://image.tmdb.org/t/p/original/bzoZjhbpriBT2N5kwgK0weUfVOX.jpg","popularity":46.909264},{"id":2,"title":"game
            of
            thrones","seasons":[{"id":2,"episodes":[{"id":3,"comments":[],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\game
            of thrones s1e1 2011
            1080p.mp4","quality":"1080p","episode":1}],"season":1,"year":"2011"}],"genres":[{"name":"Sci-Fi &
            Fantasy"},{"name":"Drama"},{"name":"Action & Adventure"}],"descript":"Seven noble families fight for control
            of the mythical land of Westeros. Friction between the houses leads to full-scale war. All while a very
            ancient evil awakens in the farthest north. Amidst the war, a neglected military order of misfits, the
            Night's Watch, is all that stands between the realms of men and icy horrors
            beyond.","caseImg":"https://image.tmdb.org/t/p/original/gwPSoYUHAKmdyVywgLpKKA4BjRr.jpg","backgroundImg":"https://image.tmdb.org/t/p/original/gX8SYlnL9ZznfZwEH4KJUePBFUM.jpg","popularity":62.224175}]
        </td>
        <td></td>
        <td>Returns a json list of all series</td>
    </tr>
    <tr>
        <td>Series</td>
        <td>getOneSerie(String)</td>
        <td>/serie/{serieId}</td>
        <td>serieId</td>
        <td></td>
        <td>GET</td>
        <td>{"id":2,"title":"game of
            thrones","seasons":[{"id":2,"episodes":[{"id":3,"comments":[],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\game
            of thrones s1e1 2011
            1080p.mp4","quality":"1080p","episode":1}],"season":1,"year":"2011"}],"genres":[{"name":"Sci-Fi &
            Fantasy"},{"name":"Drama"},{"name":"Action & Adventure"}],"descript":"Seven noble families fight for control
            of the mythical land of Westeros. Friction between the houses leads to full-scale war. All while a very
            ancient evil awakens in the farthest north. Amidst the war, a neglected military order of misfits, the
            Night's Watch, is all that stands between the realms of men and icy horrors
            beyond.","caseImg":"https://image.tmdb.org/t/p/original/gwPSoYUHAKmdyVywgLpKKA4BjRr.jpg","backgroundImg":"https://image.tmdb.org/t/p/original/gX8SYlnL9ZznfZwEH4KJUePBFUM.jpg","popularity":62.224175}
        </td>
        <td></td>
        <td>Returns a json class of the requested serie</td>
    </tr>
    <tr>
        <td>Series</td>
        <td>searchSerie(String)</td>
        <td>/serie/search/{searchParam}</td>
        <td>searchParam</td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"title":"breaking
            bad","seasons":[{"id":1,"episodes":[{"id":1,"comments":[{"id":3,"user":{"id":1,"name":"losman","role":1},"comment":"test
            comment3"},{"id":2,"user":{"id":1,"name":"losman","role":1},"comment":"test
            comment"}],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\breaking
            bad s1e1 2018
            1080p.mp4","quality":"1080p","episode":1},{"id":2,"comments":[],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\breaking
            bad s1e2 2018
            1080p.mp4","quality":"1080p","episode":2}],"season":1,"year":"2018"}],"genres":[{"name":"Drama"}],"descript":"When
            Walter White, a New Mexico chemistry teacher, is diagnosed with Stage III cancer and given a prognosis of
            only two years left to live, he becomes filled with a sense of fearlessness and an unrelenting desire to
            secure his family's financial future at any cost as he enters the dangerous world of drugs and
            crime.","caseImg":"https://image.tmdb.org/t/p/original/1yeVJox3rjo2jBKrrihIMj7uoS9.jpg","backgroundImg":"https://image.tmdb.org/t/p/original/bzoZjhbpriBT2N5kwgK0weUfVOX.jpg","popularity":46.909264}]
        </td>
        <td></td>
        <td>Returns a json list of all series containing the searchparam in the title</td>
    </tr>
    <tr>
        <td>Season</td>
        <td>getOneSeason(String)</td>
        <td>/season/{seasonId}</td>
        <td>seasonId</td>
        <td></td>
        <td>GET</td>
        <td>
            {"id":2,"episodes":[{"id":3,"comments":[],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\game
            of thrones s1e1 2011 1080p.mp4","quality":"1080p","episode":1}],"season":1,"year":"2011"}
        </td>
        <td></td>
        <td>Returns a json class of the requested season</td>
    </tr>
    <tr>
        <td>Episode</td>
        <td>getOneEpisode(String)</td>
        <td>/episode/{episodeId}</td>
        <td>episodeId</td>
        <td></td>
        <td>GET</td>
        <td>
            {"id":3,"comments":[],"path":"C:\\Users\\Felix\\Documents\\_Projekte\\haudi\\movie-db-api\\src\\main\\resources\\serie\\game
            of thrones s1e1 2011 1080p.mp4","quality":"1080p","episode":1}
        </td>
        <td></td>
        <td>Returns a json class of the requested episode</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Import</td>
        <td>importMovies()</td>
        <td>/import/movie</td>
        <td></td>
        <td></td>
        <td>POST</td>
        <td>103</td>
        <td></td>
        <td>Import movie-files from the location specified in /import/path/movie</td>
    </tr>
    <tr>
        <td>Import</td>
        <td>importSeries()</td>
        <td>/import/serie</td>
        <td></td>
        <td></td>
        <td>POST</td>
        <td>103</td>
        <td></td>
        <td>Import serie-files from the location specified in /import/path/serie</td>
    </tr>
    <tr>
        <td>Import</td>
        <td>setMovieImportPath(String)</td>
        <td>/import/path/movie</td>
        <td></td>
        <td>path</td>
        <td>POST</td>
        <td>103</td>
        <td></td>
        <td>Specify the location of movie files to import</td>
    </tr>
    <tr>
        <td>Import</td>
        <td>getMovieImportPath()</td>
        <td>/import/path/movie</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>C:\Users\Felix\Documents\_Projekte\haudi\movie-db-api\src\main\resources\movie</td>
        <td></td>
        <td>Returns the path to the movie files</td>
    </tr>
    <tr>
        <td>Import</td>
        <td>setSerieImportPath(String)</td>
        <td>/import/path/serie</td>
        <td></td>
        <td>path</td>
        <td>POST</td>
        <td>103</td>
        <td></td>
        <td>Specify the location of serie files to import</td>
    </tr>
    <tr>
        <td>Import</td>
        <td>getSerieImportPath()</td>
        <td>/import/path/serie</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>C:\Users\Felix\Documents\_Projekte\haudi\movie-db-api\src\main\resources\serie</td>
        <td></td>
        <td>Returns the path to the series files</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Comment</td>
        <td>getForMovie(String)</td>
        <td>/comment/movie/{movieId}</td>
        <td>movieId</td>
        <td></td>
        <td>GET</td>
        <td>[{"id":4,"user":{"id":1,"name":"losman","role":1},"comment":"test comment"}]</td>
        <td></td>
        <td>Returns the json list with requests for the requested movie</td>
    </tr>
    <tr>
        <td>Comment</td>
        <td>getForEpisode(String)</td>
        <td>/comment/episode/{episodeId}</td>
        <td>episodeId</td>
        <td></td>
        <td>GET</td>
        <td>[{"id":3,"user":{"id":1,"name":"losman","role":1},"comment":"test
            comment3"},{"id":2,"user":{"id":1,"name":"losman","role":1},"comment":"test comment"}]
        </td>
        <td></td>
        <td>Returns the json list with requests for the requested episode</td>
    </tr>
    <tr>
        <td>Comment</td>
        <td>addCommentForMovie(String, String, String)</td>
        <td>/comment/add/movie</td>
        <td></td>
        <td>userId, movieId, comment</td>
        <td>POST</td>
        <td>103</td>
        <td>205</td>
        <td>Add a comment to a movie</td>
    </tr>
    <tr>
        <td>Comment</td>
        <td>addCommentForEpisode(String, String, String)</td>
        <td>/comment/add/serie</td>
        <td></td>
        <td>userId, episodeId, comment</td>
        <td>POST</td>
        <td>103</td>
        <td>205</td>
        <td>Add a comment to a episode</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Request</td>
        <td>getRequestList()</td>
        <td>/request</td>
        <td></td>
        <td></td>
        <td>GET</td>
        <td>[{"id":1,"request":"Star stars","active":"0","user":{"id":1,"name":"losman","role":1}}]</td>
        <td></td>
        <td>Returns json list of all requests</td>
    </tr>
    <tr>
        <td>Request</td>
        <td>getOneRequest(String)</td>
        <td>/request/{requestId}</td>
        <td>requestId</td>
        <td></td>
        <td>GET</td>
        <td>{"id":1,"request":"Star stars","active":"0","user":{"id":1,"name":"losman","role":1}}</td>
        <td></td>
        <td>Returns json class of requested request</td>
    </tr>
    <tr>
        <td>Request</td>
        <td>createRequest(String, String)</td>
        <td>/request/add</td>
        <td></td>
        <td>userId, request</td>
        <td>POST</td>
        <td>103</td>
        <td>204, 205</td>
        <td>Creates new request for movie or serie in database</td>
    </tr>
    <tr>
        <td>Request</td>
        <td>closeRequest(String)</td>
        <td>/request/{requestId}/close</td>
        <td>requestId</td>
        <td></td>
        <td>POST</td>
        <td>103</td>
        <td>204</td>
        <td>Close request with requestid</td>
    </tr>
</table>