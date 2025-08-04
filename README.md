<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Gourmet Delight | Restaurant Menu</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"/>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css" />
</head>
<body>

  <!-- HEADER -->
  <header>
    <div class="container">
      <div class="logo">
        <h1>Gourmet<span>Delight</span></h1>
        <p>Fine Dining Experience</p>
      </div>
      <nav>
        <ul>
          <li><a href="#" class="active">Menu</a></li>
          <li><a href="#">About</a></li>
          <li><a href="#">Reservations</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </nav>
      <div class="mobile-menu-btn">
        <i class="fas fa-bars"></i>
      </div>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section class="hero">
    <div class="container">
      <h2>Our Seasonal Menu</h2>
      <p>Fresh ingredients, authentic flavors, unforgettable experience</p>
    </div>
  </section>

  <!-- MENU CATEGORIES -->
  <section class="menu-categories">
    <div class="container">
      <div class="category-buttons">
        <button class="active" data-category="all">All Items</button>
        <button data-category="starters">Starters</button>
        <button data-category="mains">Main Courses</button>
        <button data-category="desserts">Desserts</button>
        <button data-category="drinks">Drinks</button>
      </div>
    </div>
  </section>

  <!-- MENU ITEMS -->
  <section class="menu-items">
    <div class="container">
      <div class="menu-grid">
        <!-- Dynamic menu items go here -->
      </div>
    </div>
  </section>

  <!-- SPECIAL OFFER -->
  <section class="special-offer">
    <div class="container">
      <div class="offer-content">
        <h3>Today's Special</h3>
        <h4>Truffle Infused Risotto</h4>
        <p>Our chef's signature dish with seasonal mushrooms and parmesan crisp</p>
        <p class="price">$24.99 <span>$29.99</span></p>
        <button class="btn-primary">Order Now</button>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h4>Hours</h4>
          <p>Monday - Friday: 11am - 10pm</p>
          <p>Saturday - Sunday: 10am - 11pm</p>
        </div>
        <div class="footer-section">
          <h4>Location</h4>
          <p>123 Gourmet Street</p>
          <p>Foodie City, FC 12345</p>
        </div>
        <div class="footer-section">
          <h4>Contact</h4>
          <p>(123) 456-7890</p>
          <p>info@gourmetdelight.com</p>
        </div>
        <div class="footer-section social">
          <h4>Follow Us</h4>
          <div class="social-icons">
            <a href="#" aria-label="Facebook"><i class="fab fa-facebook-f"></i></a>
            <a href="#" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
            <a href="#" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
          </div>
        </div>
      </div>
      <div class="copyright">
        <p>&copy; 2023 Gourmet Delight. All rights reserved.</p>
      </div>
    </div>
  </footer>

  <!-- ✅ Embedded JavaScript -->
  <script>
    document.addEventListener('DOMContentLoaded', function () {
      const mobileMenuBtn = document.querySelector('.mobile-menu-btn');
      const nav = document.querySelector('nav');

      if (mobileMenuBtn && nav) {
        mobileMenuBtn.addEventListener('click', () => {
          nav.classList.toggle('active');
          const icon = mobileMenuBtn.querySelector('i');
          if (icon) {
            icon.classList.toggle('fa-times');
            icon.classList.toggle('fa-bars');
          }
        });
      }

      const navLinks = document.querySelectorAll('nav ul li a');
      navLinks.forEach(link => {
        link.addEventListener('click', () => {
          if (nav) nav.classList.remove('active');
          const icon = mobileMenuBtn?.querySelector('i');
          if (icon) {
            icon.classList.remove('fa-times');
            icon.classList.add('fa-bars');
          }
        });
      });

      // Menu data
      const menuItems = [
        {
          id: 1,
          title: "Bruschetta",
          price: 8.99,
          description: "Toasted bread topped with tomatoes, garlic, and fresh basil",
          category: "starters",
          image: "https://images.unsplash.com/photo-1529563021893-cc83c992d75d",
          tags: ["Vegetarian", "Gluten-Free Option"]
        },
        {
          id: 2,
          title: "Caesar Salad",
          price: 10.99,
          description: "Romaine lettuce, croutons, parmesan cheese with our signature Caesar dressing",
          category: "starters",
          image: "https://images.unsplash.com/photo-1546793665-c74683f339c1",
          tags: ["Vegetarian"]
        },
        {
          id: 3,
          title: "Filet Mignon",
          price: 32.99,
          description: "8oz tender cut beef filet with roasted vegetables and mashed potatoes",
          category: "mains",
          image: "https://images.unsplash.com/photo-1603360946369-dc9bb6258143",
          tags: ["Gluten-Free"]
        },
        {
          id: 4,
          title: "Grilled Salmon",
          price: 26.99,
          description: "Fresh Atlantic salmon with lemon butter sauce and seasonal vegetables",
          category: "mains",
          image: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2",
          tags: ["Gluten-Free", "Keto"]
        },
        {
          id: 5,
          title: "Mushroom Risotto",
          price: 18.99,
          description: "Creamy arborio rice with wild mushrooms and white wine reduction",
          category: "mains",
          image: "https://images.unsplash.com/photo-1633945274309-2c16c9682a8c",
          tags: ["Vegetarian", "Gluten-Free"]
        },
        {
          id: 6,
          title: "Tiramisu",
          price: 9.99,
          description: "Classic Italian dessert with coffee-soaked ladyfingers and mascarpone cream",
          category: "desserts",
          image: "https://images.unsplash.com/photo-1563805042-7684c019e1cb",
          tags: []
        },
        {
          id: 7,
          title: "Chocolate Lava Cake",
          price: 10.99,
          description: "Warm cake with a molten center, served with vanilla ice cream",
          category: "desserts",
          image: "https://images.unsplash.com/photo-1564355808539-22fda35bed7e",
          tags: ["Vegetarian"]
        },
        {
          id: 8,
          title: "Craft Cocktails",
          price: 12.99,
          description: "Ask your server about our seasonal craft cocktail selections",
          category: "drinks",
          image: "https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b",
          tags: ["Seasonal"]
        },
        {
          id: 9,
          title: "Wine Selection",
          price: 8.99,
          description: "Glass of our premium house red or white wine",
          category: "drinks",
          image: "https://images.unsplash.com/photo-1551029506-0807df4e2031",
          tags: []
        }
      ];

      const menuGrid = document.querySelector('.menu-grid');
      const categoryButtons = document.querySelectorAll('.category-buttons button');

      function displayMenuItems(category = 'all') {
        if (!menuGrid) return;

        menuGrid.innerHTML = '';

        const filteredItems = category === 'all'
          ? menuItems
          : menuItems.filter(item => item.category === category);

        filteredItems.forEach(item => {
          const menuItemElement = document.createElement('div');
          menuItemElement.classList.add('menu-item');

          const tagsHTML = item.tags.length
            ? `<div class="menu-item-tags">${item.tags.map(tag => `<span>${tag}</span>`).join('')}</div>`
            : '';

          menuItemElement.innerHTML = `
            <div class="menu-item-img">
              <img src="${item.image}" alt="${item.title}" loading="lazy">
            </div>
            <div class="menu-item-content">
              <div class="menu-item-title">
                <h3>${item.title}</h3>
                <span class="price">$${item.price.toFixed(2)}</span>
              </div>
              <p>${item.description}</p>
              ${tagsHTML}
            </div>
          `;

          menuGrid.appendChild(menuItemElement);
        });
      }

      categoryButtons.forEach(button => {
        button.addEventListener('click', () => {
          categoryButtons.forEach(btn => btn.classList.remove('active'));
          button.classList.add('active');
          const category = button.getAttribute('data-category');
          displayMenuItems(category);
        });
      });

      displayMenuItems();

      document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
          const targetId = this.getAttribute('href');
          if (targetId === '#' || targetId === '#!') {
            e.preventDefault();
            return;
          }

          const targetElement = document.querySelector(targetId);
          if (targetElement) {
            e.preventDefault();
            window.scrollTo({
              top: targetElement.offsetTop - 80,
              behavior: 'smooth'
            });
          }
        });
      });
    });
  </script>

</body>
</html>
