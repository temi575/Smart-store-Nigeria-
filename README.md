<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Safety & Tech Store Nigeria</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    /* ... (All your refined CSS from the uploaded file remains here) ... */
    
    /* ADDED: Login Overlay Styles */
    #loginOverlay {
      position: fixed;
      inset: 0;
      background: rgba(15, 25, 40, 0.98);
      z-index: 2000;
      display: none;
      justify-content: center;
      align-items: center;
      backdrop-filter: blur(10px);
    }
    .login-card {
      background: white;
      padding: 40px;
      border-radius: 20px;
      width: 90%;
      max-width: 400px;
      text-align: center;
      box-shadow: var(--shadow);
    }
    .login-card h2 { font-family: 'Syne', sans-serif; margin-bottom: 20px; color: var(--primary); }
    
    #adminPanel { display: none; } /* Hidden by default */
  </style>
</head>
<body>

  <div id="loginOverlay">
    <div class="login-card">
      <h2>Admin Login</h2>
      <input type="password" id="adminPassInput" placeholder="Enter Password" 
             style="width:100%; padding:12px; margin-bottom:15px; border:1px solid #ddd; border-radius:8px;">
      <button class="btn btn-primary" style="width:100%" onclick="checkPassword()">Access Dashboard</button>
      <button class="admin-link" style="color:#888; margin-top:15px;" onclick="closeLogin()">Cancel</button>
      <p id="loginError" style="color:var(--danger); font-size:12px; margin-top:10px; display:none;">Incorrect Password</p>
    </div>
  </div>

  <div id="storefront">
    <header>
      <h1>🛡️ Smart Safety & Tech Store</h1>
      <p>Premium Security & Technology Products — Nigeria's Most Trusted</p>
      <button class="admin-link" onclick="openLogin()" aria-label="Go to admin panel">Admin Access</button>
    </header>

    <div class="product-grid" id="productGrid">
      <div style="grid-column: 1/-1; text-align: center; padding: 50px; color: #888;">Connecting to store...</div>
    </div>
  </div>

  <div id="adminPanel">
    <div class="sidebar-overlay" id="overlay" onclick="closeSidebar()"></div>
    <div class="layout">
      <aside class="sidebar" id="sidebar">
        <button class="sidebar-close" onclick="closeSidebar()">✕</button>
        <h2>⚙ Admin</h2>
        <p>Smart Safety Store</p>
        <button class="nav-item active" onclick="setTab(this, 'tab-products')">📦 Products</button>
        <button class="nav-item" onclick="logout()">← Log Out</button>
      </aside>

      <main class="main">
        <div class="top-bar">
          <button class="menu-toggle" onclick="openSidebar()">☰</button>
          <h2 style="font-family:'Syne',sans-serif; color:white; font-size:20px;">Inventory Management</h2>
        </div>

        <div id="tab-products" class="tab-content">
          <div class="glass-box">
            <h3>Add New Product</h3>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap: 12px;">
              <input type="text" id="pName" placeholder="Product name">
              <input type="text" id="pPrice" placeholder="Price (e.g. ₦45,000)">
              <input type="url" id="pImg" placeholder="Image URL (PostImage)">
              <input type="text" id="pCategory" placeholder="Category">
            </div>
            <textarea id="pDesc" placeholder="Description..." rows="3" style="width:100%; margin-top:8px;"></textarea>
            <button class="btn btn-primary" style="margin-top:14px" onclick="addProduct()">+ Add Product to Store</button>
            <p id="addStatus" style="margin-top:10px; font-size:13px;"></p>
          </div>

          <div class="glass-box">
            <h3>Live Product List</h3>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>Image</th>
                    <th>Product</th>
                    <th>Category</th>
                    <th>Price</th>
                    <th>Action</th>
                  </tr>
                </thead>
                <tbody id="inventoryBody">
                  </tbody>
              </table>
            </div>
          </div>
        </div>
      </main>
    </div>
  </div>

  <script>
    const API = "https://sheetdb.io/api/v1/o6oi8mcyo9v60";
    const PASSWORD = "Temidire";

    // ── AUTH LOGIC ──
    function openLogin() { document.getElementById('loginOverlay').style.display = 'flex'; }
    function closeLogin() { document.getElementById('loginOverlay').style.display = 'none'; }
    
    function checkPassword() {
      const input = document.getElementById('adminPassInput').value;
      if (input === PASSWORD) {
        document.getElementById('loginOverlay').style.display = 'none';
        document.getElementById('storefront').style.display = 'none';
        document.getElementById('adminPanel').style.display = 'block';
        loadAdminProducts();
      } else {
        document.getElementById('loginError').style.display = 'block';
      }
    }

    function logout() {
      document.getElementById('adminPanel').style.display = 'none';
      document.getElementById('storefront').style.display = 'block';
    }

    // ── DATA LOGIC ──
    async function loadStoreProducts() {
      try {
        const res = await fetch(API);
        const products = await res.json();
        const grid = document.getElementById('productGrid');
        grid.innerHTML = '';
        products.forEach(p => {
          grid.innerHTML += `
            <div class="card">
              <img src="${p.img}" alt="${p.name}" loading="lazy">
              <div class="info">
                <span class="tag">${p.cat}</span>
                <h3>${p.name}</h3>
                <p class="desc">${p.desc}</p>
                <div class="price">${p.price}</div>
                <a class="wa-btn" href="https://wa.me/2349018484086?text=I%20want%20to%20order%20the%20${encodeURIComponent(p.name)}" target="_blank">
                  Order on WhatsApp
                </a>
              </div>
            </div>`;
        });
      } catch (e) { console.error("Store load failed", e); }
    }

    async function loadAdminProducts() {
      const tbody = document.getElementById('inventoryBody');
      tbody.innerHTML = '<tr><td colspan="5">Loading inventory...</td></tr>';
      try {
        const res = await fetch(API);
        const products = await res.json();
        tbody.innerHTML = '';
        products.forEach(p => {
          tbody.innerHTML += `
            <tr>
              <td><img src="${p.img}" width="50" style="border-radius:4px"></td>
              <td><strong>${p.name}</strong></td>
              <td>${p.cat}</td>
              <td>${p.price}</td>
              <td><button class="btn btn-danger" onclick="removeProduct('${p.name}')">Delete</button></td>
            </tr>`;
        });
      } catch (e) { tbody.innerHTML = '<td>Error loading.</td>'; }
    }

    async function addProduct() {
      const cat = document.getElementById('pCategory').value;
      const name = document.getElementById('pName').value;
      const desc = document.getElementById('pDesc').value;
      const price = document.getElementById('pPrice').value;
      const img = document.getElementById('pImg').value;

      try {
        const res = await fetch(API, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ data: [{ cat, name, desc, price, img }] })
        });
        if (res.ok) {
          alert("Product added successfully!");
          loadAdminProducts();
          loadStoreProducts();
        }
      } catch (e) { alert("Failed to add product."); }
    }

    async function removeProduct(name) {
      if (!confirm(`Delete ${name}?`)) return;
      try {
        const res = await fetch(`${API}/name/${encodeURIComponent(name)}`, { method: 'DELETE' });
        if (res.ok) loadAdminProducts();
      } catch (e) { alert("Delete failed."); }
    }

    // Initial Load
    loadStoreProducts();

    // UI Helpers
    function openSidebar() { document.getElementById('sidebar').classList.add('open'); }
    function closeSidebar() { document.getElementById('sidebar').classList.remove('open'); }
  </script>
</body>
</html>
# Smart-store-Nigeria-
