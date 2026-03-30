<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Website Koo Bareedaa</title>
<style>
    /* Body & general style */
    body {
        font-family: 'Arial', sans-serif;
        margin: 0;
        padding: 0;
        background: linear-gradient(135deg, #6a11cb, #2575fc);
        color: #fff;
        text-align: center;
        transition: background 1s;
    }
  /* Header */
    header {
        padding: 60px 20px;
        background-color: rgba(0,0,0,0.3);
        animation: fadeIn 2s ease-in;
    }
    header h1 {
        font-size: 2.5em;
        margin: 0;
        animation: slideDown 1.5s ease-out;
    }
    header p {
        font-size: 1.2em;
        margin-top: 10px;
        animation: fadeIn 2s ease-in 1s forwards;
        opacity: 0;
    }

   /* Image */
    img {
        width: 250px;
        border-radius: 15px;
        margin: 20px 0;
        box-shadow: 0 0 20px rgba(0,0,0,0.5);
        animation: zoomIn 1.5s ease-in-out;
    }

   /* Button */
    a.button {
        display: inline-block;
        padding: 12px 30px;
        margin: 20px 0;
        background-color: #ff6347;
        color: #fff;
        text-decoration: none;
        font-weight: bold;
        border-radius: 10px;
        transition: 0.3s;
        animation: fadeIn 2s ease-in 0.5s forwards;
        opacity: 0;
    }
    a.button:hover {
        background-color: #ff4500;
        transform: scale(1.1);
    }

   /* Contact Form */
    form {
        background-color: rgba(0,0,0,0.4);
        padding: 30px;
        margin: 30px auto;
        max-width: 400px;
        border-radius: 15px;
        box-shadow: 0 0 20px rgba(0,0,0,0.5);
        text-align: left;
        animation: fadeIn 2s ease-in;
    }
    form label {
        display: block;
        margin-top: 15px;
        font-weight: bold;
    }
    form input, form textarea {
        width: 100%;
        padding: 10px;
        margin-top: 5px;
        border-radius: 8px;
        border: none;
        font-size: 1em;
    }
    form button {
        margin-top: 20px;
        padding: 12px 20px;
        background-color: #ff6347;
        border: none;
        color: #fff;
        font-weight: bold;
        border-radius: 10px;
        cursor: pointer;
        transition: 0.3s;
    }
    form button:hover {
        background-color: #ff4500;
        transform: scale(1.05);
    }

   /* Footer */
    footer {
        padding: 20px;
        background-color: rgba(0,0,0,0.2);
        position: relative;
    }

  /* Animations */
    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }
    @keyframes slideDown {
        from { transform: translateY(-50px); opacity: 0; }
        to { transform: translateY(0); opacity: 1; }
    }
    @keyframes zoomIn {
        from { transform: scale(0); opacity: 0; }
        to { transform: scale(1); opacity: 1; }
    }

   /* Responsive */
    @media (max-width: 600px) {
        header h1 { font-size: 2em; }
        img { width: 200px; }
        a.button { padding: 10px 20px; }
        form { padding: 20px; margin: 20px; }
    }
</style>
</head>
<body>

<header>
    <h1>Baga Gara Website Koo Dhuftan!</h1>
    <p>Kuni website koo isa bareedaa, responsive fi animations qabu dha.</p>
</header>

<img src="photo.jpg" alt="Suuraa koo">

<p>Waa'ee koo: Ani barataa website ijaaruu barachaa jiru.</p>

<a href="https://www.google.com" class="button">Google daawwadhu</a>
<!-- Contact Form -->
<form action="mailto:example@email.com" method="post" enctype="text/plain">
    <h2>Contact Me</h2>
    <label for="name">Maqaa:</label>
    <input type="text" id="name" name="name" required>
<label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

   <label for="message">Ergaa:</label>
    <textarea id="message" name="message" rows="5" required></textarea>

   <button type="submit">Ergaa Ergi</button>
</form>

<footer>
    &copy; 2026 Website Koo. Mirgoota Hundaa Eeggata.
</footer>

</body>
</html>
