<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Movie Review Blog</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:Arial, sans-serif;
background:#f4f4f4;
color:#333;
}

header{
background:#1f2937;
color:white;
text-align:center;
padding:20px;
}

nav{
margin-top:10px;
}

nav a{
color:white;
text-decoration:none;
margin:15px;
font-weight:bold;
}

nav a:hover{
color:yellow;
}

.container{
width:90%;
margin:auto;
padding:20px;
}

.movie{
display:flex;
background:white;
margin-bottom:20px;
border-radius:10px;
overflow:hidden;
box-shadow:0 4px 10px rgba(0,0,0,0.2);
}

.movie img{
width:220px;
height:300px;
}

.movie-details{
padding:20px;
}

.movie-details h2{
color:#1f2937;
margin-bottom:10px;
}

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
background:white;
}

table,th,td{
border:1px solid #ccc;
}

th{
background:#1f2937;
color:white;
}

th,td{
padding:10px;
text-align:center;
}

iframe{
display:block;
margin:auto;
margin-top:20px;
}

form{
background:white;
padding:20px;
margin-top:30px;
border-radius:10px;
}

input,textarea,select{
width:100%;
padding:10px;
margin:10px 0;
}

button{
background:#1f2937;
color:white;
padding:10px 20px;
border:none;
cursor:pointer;
}

button:hover{
background:#374151;
}

footer{
background:#1f2937;
color:white;
text-align:center;
padding:15px;
margin-top:20px;
}
</style>

</head>
<body>

<header>
<h1>🎬 Movie Review Blog</h1>

<nav>
<a href="#">Home</a>
<a href="#">Reviews</a>
<a href="#">Trailers</a>
<a href="#">Contact</a>
</nav>

</header>

<div class="container">

<div class="movie">

<img src="https://upload.wikimedia.org/wikipedia/en/5/5f/Avengers_Endgame_poster.jpg" alt="Avengers Endgame">

<div class="movie-details">

<h2>Avengers: Endgame</h2>

<p><b>Genre:</b> Action / Adventure / Sci-Fi</p>

<p><b>Release Year:</b> 2019</p>

<p><b>Rating:</b> ★★★★★ (4.9/5)</p>

<p>
Avengers: Endgame is one of Marvel's greatest superhero movies.
It features emotional storytelling, thrilling action sequences,
and an unforgettable conclusion to the Infinity Saga.
</p>

</div>

</div>

<h2>Movie Ratings</h2>

<table>

<tr>
<th>Movie</th>
<th>Genre</th>
<th>Rating</th>
<th>Year</th>
</tr>

<tr>
<td>Avengers: Endgame</td>
<td>Action</td>
<td>4.9/5</td>
<td>2019</td>
</tr>

<tr>
<td>Interstellar</td>
<td>Sci-Fi</td>
<td>4.8/5</td>
<td>2014</td>
</tr>

<tr>
<td>Joker</td>
<td>Drama</td>
<td>4.7/5</td>
<td>2019</td>
</tr>

</table>

<h2 style="margin-top:30px;">Official Trailer</h2>

<iframe
width="700"
height="400"
src="https://www.youtube.com/embed/TcMBFSGVi1c"
allowfullscreen>
</iframe>

<h2 style="margin-top:30px;">Overall Rating</h2>

<progress value="90" max="100"></progress>

<h2 style="margin-top:30px;">User Feedback</h2>

<form>

<label>Name</label>
<input type="text" placeholder="Enter your name">

<label>Email</label>
<input type="email" placeholder="Enter your email">

<label>Your Rating</label>

<select>
<option>★★★★★</option>
<option>★★★★</option>
<option>★★★</option>
<option>★★</option>
<option>★</option>
</select>

<label>Review</label>

<textarea rows="5" placeholder="Write your review"></textarea>

<button type="submit">Submit</button>
<button type="reset">Reset</button>

</form>

</div>

<footer>

<p>© 2026 Movie Review Blog | Designed using HTML & CSS</p>

</footer>

</body>
</html>
