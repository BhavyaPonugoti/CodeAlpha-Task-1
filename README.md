HTML CODE
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Food Delivery Wireframe</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div class="app">

    <!-- Header -->
    <header class="header">
      <input type="text" placeholder="🔍 Search for food or restaurants" class="search-bar" />
    </header>

    <!-- Categories -->
    <section class="section categories">
      <h2>🍔 Categories</h2>
      <div class="category-list">
        <div class="category">Pizza</div>
        <div class="category">Burgers</div>
        <div class="category">Sushi</div>
      </div>
    </section>

    <!-- Restaurant List -->
    <section class="section restaurants">
      <h2>🏪 Nearby Restaurants</h2>
      <div class="restaurant">
        <div class="logo"></div>
        <div class="info">
          <p class="name">McDonald's</p>
          <p class="rating">⭐ 4.5</p>
        </div>
      </div>
      <div class="restaurant">
        <div class="logo"></div>
        <div class="info">
          <p class="name">Pizza Hut</p>
          <p class="rating">⭐ 4.2</p>
        </div>
      </div>
      <div class="restaurant">
        <div class="logo"></div>
        <div class="info">
          <p class="name">KFC</p>
          <p class="rating">⭐ 4.0</p>
        </div>
      </div>
    </section>

    <!-- Footer (Navigation) -->
    <footer class="footer">
      <div class="nav-item">🏠 Home</div>
      <div class="nav-item">🛒 Cart</div>
      <div class="nav-item">👤 Profile</div>
    </footer>
  </div>
</body>
</html>

CSS CODE
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: sans-serif;
}

body {
  background: #f5f5f5;
}

.app {
  max-width: 400px;
  margin: auto;
  border: 1px solid #ccc;
  background: #fff;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.header {
  padding: 15px;
  background-color: #eee;
}

.search-bar {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.section {
  padding: 15px;
}

.categories .category-list {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}

.category {
  padding: 10px;
  background: #ddd;
  border-radius: 5px;
  font-size: 14px;
}

.restaurants .restaurant {
  display: flex;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px dashed #ccc;
}

.restaurant .logo {
  width: 40px;
  height: 40px;
  background: #bbb;
  border-radius: 5px;
  margin-right: 10px;
}

.restaurant .info .name {
  font-weight: bold;
}

.restaurant .info .rating {
  font-size: 14px;
  color: #555;
}

.footer {
  display: flex;
  justify-content: space-around;
  padding: 15px;
  background: #eee;
  border-top: 1px solid #ccc;
}

.nav-item {
  font-size: 16px;
}

OUTPUT
<img width="815" height="698" alt="Screenshot (189)" src="https://github.com/user-attachments/assets/f65e6972-88c0-40e0-86ce-26ace4e70fe1" />

DESCRIPTION
This project presents a **low-fidelity wireframe** of a **food delivery mobile app** using **HTML and CSS**. It simulates the core structure of a typical app, including a search bar, food categories, nearby restaurants, and a bottom navigation bar. The layout is designed with simple blocks and placeholder elements to represent key UI components without detailed styling or interactivity. It follows a mobile-first design approach, keeping the layout clean and easy to understand. This code is ideal for showcasing early-stage UX/UI planning and can be further developed into a high-fidelity design or a functional web/mobile application.

