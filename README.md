
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>S.M. | One World, Many Languages</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background: #f4f6fc;
  color: #17233e;
}

header {
  background: #101b35;
  color: white;
  padding: 22px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 30px;
  font-weight: bold;
  color: #a99aff;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 20px;
}

.hero {
  text-align: center;
  padding: 95px 20px;
  background: linear-gradient(135deg,#101b35,#5842a5);
  color: white;
}

.hero h1 {
  font-size: clamp(35px, 6vw, 58px);
  margin-bottom: 20px;
}

.hero p {
  font-size: 18px;
  line-height: 1.6;
  margin-bottom: 30px;
}

button {
  background: #8065ef;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 14px 25px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #674bd5;
}

section {
  padding: 55px 8%;
  text-align: center;
}

.features {
  display: grid;
  grid-template-columns:
    repeat(auto-fit,minmax(210px,1fr));
  gap: 20px;
  margin-top: 30px;
}

.card {
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 4px 15px #17233e12;
}

.card h3 {
  margin-bottom: 12px;
  color: #654bd1;
}

.form-box {
  max-width: 420px;
  margin: 25px auto;
  background: white;
  padding: 28px;
  border-radius: 14px;
}

input, select {
  width: 100%;
  padding: 13px;
  margin: 10px 0;
  border: 1px solid #d4d8e5;
  border-radius: 7px;
}

footer {
  background: #101b35;
  color: white;
  padding: 30px;
  text-align: center;
}

#notice {
  margin-top: 15px;
  color: #6046c5;
}
</style>
</head>

<body>

<header>
  <div class="logo">S.M.</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#features">Features</a>
    <a href="#join">Join</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>One World. Many Languages.</h1>
  <p>
    Discover cultures, learn languages
    and make international friends.
  </p>
  <button onclick="showJoin()">
    Join S.M.
  </button>
</div>

<section id="features">
  <h2>Discover S.M.</h2>

  <div class="features">
    <div class="card">
      <h3>🌍 International Community</h3>
      <p>Discover cultures and communities worldwide.</p>
    </div>

    <div class="card">
      <h3>🌐 Languages</h3>
      <p>Explore languages from different countries.</p>
    </div>

    <div class="card">
      <h3>💬 Messaging</h3>
      <p>Connect through language-exchange conversations.</p>
    </div>

    <div class="card">
      <h3>✨ Translation</h3>
      <p>Our planned translator will help people
      communicate across language barriers.</p>
    </div>
  </div>
</section>

<section id="join">
  <h2>Join the S.M. Community</h2>

  <div class="form-box">
    <form id="joinForm">
      <input id="displayName"
        type="text"
        placeholder="Display name"
        maxlength="30"
        required>

      <select id="language">
        <option value="">Choose preferred language</option>
        <option>English</option>
        <option>Spanish</option>
        <option>French</option>
        <option>Portuguese</option>
        <option>Japanese</option>
        <option>Korean</option>
        <option>Arabic</option>
      </select>

      <button type="submit">Preview profile</button>
    </form>

    <p id="notice"></p>
  </div>
</section>

<footer>
  <p>S.M. — One World. Many Languages.</p>
  <p>International friendship and language exchange.</p>
</footer>

<script>
function showJoin() {
  document.getElementById("join")
    .scrollIntoView({behavior:"smooth"});
}

document.getElementById("joinForm")
.addEventListener("submit", function(event) {
  event.preventDefault();

  const name = document.getElementById("displayName")
    .value.trim();

  const language = document.getElementById("language")
    .value;

  if (!name || !language) {
    return;
  }

  document.getElementById("notice").textContent =
    "Welcome, " + name +
    "! Your preferred language is " + language +
    ". This is a local profile preview, not an account.";
});
</script>

</body>
</html>
