# personal-portfolio
A responsive personal portfolio website built using HTML and CSS.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #101827;
            color: white;
            text-align: center;
        }
        header {
            padding: 70px 20px;
            background: #1e293b;
        }
        h1 { color: #38bdf8; }
        section {
            padding: 35px 20px;
        }
        .card {
            background: #263449;
            padding: 20px;
            margin: 15px auto;
            max-width: 500px;
            border-radius: 12px;
        }
        a { color: #38bdf8; }
        footer {
            padding: 20px;
            background: #1e293b;
        }
    </style>
</head>
<body>

<header>
    <h1>Hello, I'm a Developer</h1>
    <p>B.Tech Computer Science | Data Science</p>
    <p>Welcome to my personal portfolio!</p>
</header>

<section>
    <h2>About Me</h2>
    <div class="card">
        I am a computer science student passionate
        about programming, technology and web development.
    </div>
</section>

<section>
    <h2>My Skills</h2>
    <div class="card">
        HTML | CSS | Java | Python | Data Science
    </div>
</section>

<section>
    <h2>My Projects</h2>
    <div class="card">
        <h3>Personal Portfolio Website</h3>
        <p>My first web development project.</p>
    </div>
</section>

<footer>
    <p>Created with ❤️ by Developer</p>
</footer>

</body>
</html>
