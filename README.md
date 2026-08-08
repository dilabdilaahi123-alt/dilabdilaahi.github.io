<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>IDILABDI - Affiliate Website</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <div class="logo">IDILABDI</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#posts">Posts</a>
    <a href="#products">Products</a>
    <a href="#media">Media</a>
    <a href="#pages">Pages</a>
    <a href="#comments">Comments</a>
  </nav>
</header>

<section id="home" class="hero">
  <div>
    <p class="small-title">WELCOME TO IDILABDI</p>
    <h1>Smart Picks.<br>Better Choices.</h1>
    <p>
      Discover useful products, honest reviews and the best affiliate offers.
    </p>

    <a href="#products" class="button">Explore Products</a>
  </div>
</section>

<section id="products" class="section">
  <h2>Featured Products</h2>

  <div class="products">

    <div class="card">
      <div class="image">PRODUCT</div>
      <h3>Premium Product</h3>
      <p>Discover this recommended product.</p>
      <a href="#" class="button">View Offer →</a>
    </div>

    <div class="card">
      <div class="image">DEAL</div>
      <h3>Best Deal</h3>
      <p>Check out this special affiliate offer.</p>
      <a href="#" class="button">Get Deal →</a>
    </div>

    <div class="card">
      <div class="image">PICK</div>
      <h3>Editor's Pick</h3>
      <p>One of our recommended products.</p>
      <a href="#" class="button">Learn More →</a>
    </div>

  </div>
</section>

<section id="posts" class="section dark">
  <h2>Latest Posts</h2>

  <div class="posts">

    <article class="post">
      <span>GUIDE</span>
      <h3>How to Choose the Right Product</h3>
      <p>
        Learn the important things to check before buying a product.
      </p>
      <a href="#">Read Post →</a>
    </article>

    <article class="post">
      <span>REVIEW</span>
      <h3>Our Latest Product Review</h3>
      <p>
        An honest review to help you make a better decision.
      </p>
      <a href="#">Read Post →</a>
    </article>

    <article class="post">
      <span>TIPS</span>
      <h3>5 Things You Should Know</h3>
      <p>
        Useful tips and information before you buy.
      </p>
      <a href="#">Read Post →</a>
    </article>

  </div>
</section>

<section id="media" class="section">
  <h2>Media</h2>

  <div class="media-box">
    <p>📷 Your images and videos will appear here.</p>
  </div>
</section>

<section id="pages" class="section dark">
  <h2>Pages</h2>

  <div class="page-links">
    <a href="#">About Us</a>
    <a href="#">Contact</a>
    <a href="#">Privacy Policy</a>
    <a href="#">Terms & Conditions</a>
  </div>
</section>

<section id="comments" class="section">
  <h2>Comments</h2>

  <form id="commentForm">
    <input
      type="text"
      id="name"
      placeholder="Your name"
      required
    >

    <textarea
      id="comment"
      placeholder="Write your comment..."
      required
    ></textarea>

    <button type="submit" class="button">
      Post Comment
    </button>
  </form>

  <div id="commentList"></div>
</section>

<footer>
  <div class="logo">IDILABDI</div>
  <p>© 2026 IDILABDI. All rights reserved.</p>
  <p>Affiliate website</p>
</footer>

<script src="app.js"></script>

</body>
</html>
