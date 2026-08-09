# Kinderfield-Primary-Sudirman-Marketplace-Bot
A website to buy school suppliess, extracurricular activities, or event ticket from Kinderfield Primary Sudirman
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kinderfield Primary Sudirman Marketplace</title>
    <style>
        /* Century Gothic Font Setup */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Century Gothic', CenturyGothic, AppleGothic, sans-serif;
        }

        :root {
            --maroon: #800000;
            --gold: #D4AF37;
            --mahogany: #4A0E0E;
            --white: #FFFFFF;
            --light-bg: #FAF9F6;
        }

        body {
            background-color: var(--light-bg);
            color: #333;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Typography & Header */
        header {
            background-color: var(--maroon);
            color: var(--white);
            padding: 20px 40px;
            border-bottom: 5px solid var(--gold);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .site-title {
            font-size: 60pt;
            color: var(--gold);
            font-weight: bold;
            line-height: 1.1;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .cart-icon-btn {
            background-color: var(--gold);
            color: var(--mahogany);
            border: none;
            padding: 10px 20px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 5px;
            position: relative;
        }

        .cart-count {
            background-color: var(--mahogany);
            color: var(--white);
            border-radius: 50%;
            padding: 2px 8px;
            font-size: 12px;
            margin-left: 5px;
        }

        .user-nav {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .avatar-small {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 2px solid var(--gold);
            object-fit: cover;
        }

        /* Buttons */
        .btn-primary {
            background-color: var(--maroon);
            color: var(--white);
            border: 2px solid var(--gold);
            padding: 10px 20px;
            cursor: pointer;
            font-weight: bold;
            border-radius: 4px;
            transition: 0.2s;
        }

        .btn-primary:hover {
            background-color: var(--mahogany);
            color: var(--gold);
        }

        .btn-gold {
            background-color: var(--gold);
            color: var(--mahogany);
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            font-weight: bold;
            border-radius: 4px;
        }

        .btn-gold:hover {
            background-color: #b8952d;
        }

        /* Layout */
        .container {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
            flex-grow: 1;
            width: 100%;
        }

        /* Authentication & Profile Modals */
        .auth-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(74, 14, 14, 0.85);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .auth-card {
            background: var(--white);
            border: 3px solid var(--gold);
            padding: 30px;
            width: 450px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            max-height: 90vh;
            overflow-y: auto;
        }

        .auth-card h2 {
            color: var(--maroon);
            margin-bottom: 20px;
            border-bottom: 2px solid var(--gold);
            padding-bottom: 10px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            color: var(--mahogany);
            font-weight: bold;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--mahogany);
            border-radius: 4px;
        }

        .password-hint {
            font-size: 11px;
            color: var(--maroon);
            margin-top: 3px;
        }

        .captcha-box {
            background: #eee;
            padding: 10px;
            border-radius: 4px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Role Selector Tabs */
        .role-tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 2px solid var(--maroon);
        }

        .role-tab {
            flex: 1;
            padding: 10px;
            text-align: center;
            background: #f0f0f0;
            cursor: pointer;
            font-weight: bold;
            color: var(--mahogany);
        }

        .role-tab.active {
            background: var(--maroon);
            color: var(--gold);
        }

        /* Main Content & Admin Panel */
        .admin-panel {
            background: var(--white);
            border: 2px solid var(--gold);
            padding: 20px;
            margin-bottom: 30px;
            border-radius: 8px;
        }

        .admin-panel h3 {
            color: var(--maroon);
            margin-bottom: 15px;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: var(--white);
            border: 1px solid var(--gold);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
        }

        .product-card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .product-details {
            padding: 15px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .product-title {
            font-weight: bold;
            color: var(--mahogany);
            font-size: 18px;
            margin-bottom: 5px;
        }

        .product-price {
            color: var(--maroon);
            font-size: 16px;
            font-weight: bold;
            margin-bottom: 15px;
        }

        /* Drawer / Modal Side-cart */
        .cart-sidebar {
            position: fixed;
            top: 0;
            right: -400px;
            width: 400px;
            height: 100%;
            background: var(--white);
            box-shadow: -5px 0 15px rgba(0,0,0,0.2);
            transition: 0.3s;
            z-index: 999;
            padding: 20px;
            display: flex;
            flex-direction: column;
        }

        .cart-sidebar.open {
            right: 0;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--maroon);
            padding-bottom: 10px;
            margin-bottom: 20px;
            color: var(--maroon);
        }

        .cart-items {
            flex-grow: 1;
            overflow-y: auto;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            border-bottom: 1px solid #eee;
            padding-bottom: 10px;
        }

        .cart-item-qty {
            width: 50px;
            padding: 5px;
            margin-left: 10px;
        }

        .payment-info {
            background: var(--light-bg);
            border: 1px solid var(--gold);
            padding: 15px;
            margin-top: 15px;
            border-radius: 5px;
            font-size: 13px;
        }

        .payment-info strong {
            color: var(--maroon);
        }

        /* Floating WhatsApp Button */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background-color: #25d366;
            color: #FFF;
            border-radius: 50px;
            text-align: center;
            font-size: 30px;
            box-shadow: 2px 2px 10px rgba(0,0,0,0.3);
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
        }

        .whatsapp-float:hover {
            background-color: #128c7e;
        }

        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="site-title">Kinderfield Primary Sudirman Marketplace</div>
        <div class="header-actions">
            <div id="userProfileDisplay" class="user-nav hidden">
                <img id="headerAvatar" src="https://via.placeholder.com/40" class="avatar-small" alt="Profile">
                <span id="headerName" style="color: var(--gold); font-weight: bold;"></span>
                <button class="btn-primary" onclick="openProfileModal()" style="padding: 5px 10px; font-size: 12px;">Edit Profile</button>
                <button class="btn-primary" onclick="logout()" style="padding: 5px 10px; font-size: 12px; background: var(--mahogany);">Logout</button>
            </div>
            <button class="cart-icon-btn" onclick="toggleCart()">
                🛒 Cart <span class="cart-count" id="cartCount">0</span>
            </button>
        </div>
    </header>

    <!-- Authentication Overlay (Login / Register) -->
    <div id="authOverlay" class="auth-overlay">
        <div class="auth-card">
            <div class="role-tabs">
                <div id="tabParent" class="role-tab active" onclick="switchRole('parent')">Parents</div>
                <div id="tabAdmin" class="role-tab" onclick="switchRole('admin')">School Admin</div>
            </div>

            <!-- LOGIN FORM -->
            <form id="loginForm" onsubmit="handleLogin(event)">
                <h2 id="loginTitle">Parent Login</h2>
                <div class="form-group">
                    <label>Username</label>
                    <input type="text" id="loginUsername" required>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="loginPassword" required>
                </div>
                <div class="form-group" style="display: flex; align-items: center; gap: 8px;">
                    <input type="checkbox" id="rememberMe" style="width: auto;">
                    <label for="rememberMe" style="margin: 0;">Remember Me</label>
                </div>
                <button type="submit" class="btn-primary" style="width: 100%;">Login</button>
                <p style="margin-top: 15px; text-align: center; font-size: 14px;">
                    Don't have an account? <a href="#" onclick="toggleAuthMode('register')" style="color: var(--maroon); font-weight: bold;">Register Here</a>
                </p>
            </form>

            <!-- REGISTER FORM -->
            <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
                <h2 id="registerTitle">Parent Registration</h2>
                
                <div class="form-group">
                    <label>Your Full Name</label>
                    <input type="text" id="regName" required>
                </div>
                <div class="form-group">
                    <label>Email or Phone Number</label>
                    <input type="text" id="regContact" required>
                </div>

                <!-- Parent Specific Fields -->
                <div id="parentExtraFields">
                    <div class="form-group">
                        <label>Your Age</label>
                        <input type="number" id="regAge" min="18">
                    </div>
                    <div class="form-group">
                        <label>Child Name</label>
                        <input type="text" id="regChildName">
                    </div>
                    <div class="form-group">
                        <label>Child Age</label>
                        <input type="number" id="regChildAge">
                    </div>
                </div>

                <div class="form-group">
                    <label>Username</label>
                    <input type="text" id="regUsername" required>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="regPassword" oninput="checkPasswordStrength(this.value)" required>
                    <div id="passwordHint" class="password-hint">Suggested: Use 8+ characters with numbers & symbols.</div>
                </div>

                <!-- Bot / Human Activity Check -->
                <div class="captcha-box">
                    <input type="checkbox" id="humanCheck" required style="width: auto;">
                    <label for="humanCheck" style="margin: 0; font-size: 13px;">I am human (Security Check)</label>
                </div>

                <button type="submit" class="btn-primary" style="width: 100%;">Register Account</button>
                <p style="margin-top: 15px; text-align: center; font-size: 14px;">
                    Already registered? <a href="#" onclick="toggleAuthMode('login')" style="color: var(--maroon); font-weight: bold;">Login Here</a>
                </p>
            </form>
        </div>
    </div>

    <!-- Profile Edit Modal -->
    <div id="profileModal" class="auth-overlay hidden">
        <div class="auth-card">
            <h2>Adjust Profile</h2>
            <form onsubmit="saveProfile(event)">
                <div class="form-group">
                    <label>Profile Picture URL</label>
                    <input type="text" id="editAvatarUrl" placeholder="https://example.com/photo.jpg">
                </div>
                <div class="form-group">
                    <label>Your Name</label>
                    <input type="text" id="editName" required>
                </div>
                <div class="form-group">
                    <label>Your Age</label>
                    <input type="number" id="editAge">
                </div>
                <div id="editParentFields">
                    <div class="form-group">
                        <label>Child Name</label>
                        <input type="text" id="editChildName">
                    </div>
                    <div class="form-group">
                        <label>Child Age</label>
                        <input type="number" id="editChildAge">
                    </div>
                </div>
                <button type="submit" class="btn-primary" style="width: 100%;">Save Changes</button>
                <button type="button" class="btn-gold" onclick="closeProfileModal()" style="width: 100%; margin-top: 10px;">Cancel</button>
            </form>
        </div>
    </div>

    <!-- Main Content Area -->
    <div class="container">
        
        <!-- Admin Panel (Only Visible to Admin) -->
        <div id="adminPanel" class="admin-panel hidden">
            <h3>School Admin Management - Add Product</h3>
            <form id="addProductForm" onsubmit="handleAddProduct(event)" style="display: grid; grid-template-columns: 1fr 1fr 1fr auto; gap: 10px; align-items: end;">
                <div>
                    <label style="font-size: 12px; font-weight: bold;">Product Name</label>
                    <input type="text" id="prodName" style="width:100%; padding:8px;" required>
                </div>
                <div>
                    <label style="font-size: 12px; font-weight: bold;">Price (IDR)</label>
                    <input type="number" id="prodPrice" style="width:100%; padding:8px;" required>
                </div>
                <div>
                    <label style="font-size: 12px; font-weight: bold;">Image URL</label>
                    <input type="text" id="prodImg" style="width:100%; padding:8px;" placeholder="Optional">
                </div>
                <button type="submit" class="btn-gold">Add Product</button>
            </form>
        </div>

        <!-- Marketplace Items Grid -->
        <h2 style="color: var(--maroon); margin-bottom: 20px; border-bottom: 2px solid var(--gold); padding-bottom: 5px;">Available Products</h2>
        <div id="productGrid" class="product-grid">
            <!-- Products rendered by JS -->
        </div>
    </div>

    <!-- Right-Top / Drawer Shopping Cart -->
    <div id="cartSidebar" class="cart-sidebar">
        <div class="cart-header">
            <h2>Shopping Cart</h2>
            <button onclick="toggleCart()" style="background:none; border:none; font-size:20px; cursor:pointer;">✕</button>
        </div>
        <div id="cartItems" class="cart-items">
            <!-- Cart items injected here -->
        </div>
        <div>
            <h3 style="display: flex; justify-content: space-between; margin-top: 10px;">
                <span>Total:</span>
                <span id="cartTotal" style="color: var(--maroon);">Rp 0</span>
            </h3>

            <!-- Payment Instructions -->
            <div class="payment-info">
                <strong>Payment Method:</strong><br>
                Bank Transfer: <strong>BCA Bank</strong><br>
                Account Name: <strong>Yayasan Tadika Cahaya Bangsa</strong>
            </div>

            <button class="btn-primary" style="width: 100%; margin-top: 15px;" onclick="checkout()">Checkout & Send Order</button>
        </div>
    </div>

    <!-- Floating WhatsApp Logo Link -->
    <a href="https://wa.me/6285718883732" class="whatsapp-float" target="_blank" title="Contact Us on WhatsApp">
        <svg style="width:35px;height:35px;fill:white;" viewBox="0 0 24 24">
            <path d="M12.031 2c-5.514 0-9.999 4.486-9.999 10.001 0 1.764.462 3.487 1.336 5.004l-1.368 5.002 5.119-1.343c1.472.802 3.136 1.238 4.849 1.238 5.513 0 9.999-4.486 9.999-10.001 0-5.515-4.486-10.001-9.936-10.001zm0 18.204c-1.55 0-3.075-.417-4.413-1.208l-.316-.187-3.033.796.809-2.957-.205-.327c-.868-1.385-1.328-2.996-1.328-4.65 0-4.636 3.772-8.408 8.412-8.408 4.639 0 8.41 3.772 8.41 8.408 0 4.636-3.771 8.408-8.336 8.408zm4.586-6.28c-.251-.126-1.486-.734-1.716-.818-.231-.084-.399-.126-.567.126-.168.252-.65 0.818-.797.986-.147.168-.294.189-.545.063-.251-.126-1.062-.392-2.024-1.249-.747-.667-1.252-1.49-1.399-1.742-.147-.252-.016-.388.11-.513.113-.112.251-.294.377-.441.126-.147.168-.252.252-.42.084-.168.042-.315-.021-.441-.063-.126-.567-1.365-.776-1.868-.204-.492-.412-.425-.567-.433l-.483-.008c-.168 0-.441.063-.672.315-.231.252-.882.861-.882 2.1 0 1.239.903 2.435 1.029 2.603.126.168 1.777 2.713 4.305 3.805.602.26 1.072.415 1.439.531.604.191 1.154.164 1.589.099.485-.073 1.486-.608 1.696-1.196.21-.588.21-1.092.147-1.196-.063-.105-.231-.189-.482-.315z"/>
        </svg>
    </a>

    <!-- Application Script -->
    <script>
        // Default Mock Data
        let currentRole = 'parent'; // 'parent' or 'admin'
        let currentUser = null;
        let products = [
            { id: 1, name: 'Primary School Uniform Set', price: 250000, img: 'https://via.placeholder.com/250x180/800000/FFFFFF?text=Uniform+Set' },
            { id: 2, name: 'Textbook & Workbook Grade 1', price: 450000, img: 'https://via.placeholder.com/250x180/D4AF37/000000?text=Books+Grade+1' }
        ];
        let cart = [];

        // Initialization
        window.onload = function() {
            renderProducts();
            // Check remembered session
            const savedUser = localStorage.getItem('rememberedUser');
            if (savedUser) {
                currentUser = JSON.parse(savedUser);
                document.getElementById('authOverlay').classList.add('hidden');
                updateUIForLoggedInUser();
            }
        };

        // UI & Role Switcher
        function switchRole(role) {
            currentRole = role;
            document.getElementById('tabParent').classList.toggle('active', role === 'parent');
            document.getElementById('tabAdmin').classList.toggle('active', role === 'admin');
            
            document.getElementById('loginTitle').innerText = role === 'parent' ? 'Parent Login' : 'School Admin Login';
            document.getElementById('registerTitle').innerText = role === 'parent' ? 'Parent Registration' : 'School Admin Registration';
            
            // Toggle parent specific registration inputs
            const parentFields = document.getElementById('parentExtraFields');
            if (role === 'admin') {
                parentFields.classList.add('hidden');
            } else {
                parentFields.classList.remove('hidden');
            }
        }

        function toggleAuthMode(mode) {
            if (mode === 'register') {
                document.getElementById('loginForm').classList.add('hidden');
                document.getElementById('registerForm').classList.remove('hidden');
            } else {
                document.getElementById('registerForm').classList.add('hidden');
                document.getElementById('loginForm').classList.remove('hidden');
            }
        }

        // Registration & Security
        function checkPasswordStrength(val) {
            const hint = document.getElementById('passwordHint');
            if (val.length < 6) {
                hint.innerText = "Password strength: Weak (Use at least 8 chars)";
                hint.style.color = "red";
            } else if (val.match(/[A-Z]/) && val.match(/[0-9]/) && val.length >= 8) {
                hint.innerText = "Password strength: Strong!";
                hint.style.color = "green";
            } else {
                hint.innerText = "Password strength: Medium (Add numbers & capital letters)";
                hint.style.color = "orange";
            }
        }

        function handleRegister(e) {
            e.preventDefault();
            const username = document.getElementById('regUsername').value;
            const contact = document.getElementById('regContact').value;

            currentUser = {
                role: currentRole,
                name: document.getElementById('regName').value,
                contact: contact,
                username: username,
                age: document.getElementById('regAge').value || 'N/A',
                childName: document.getElementById('regChildName').value || 'N/A',
                childAge: document.getElementById('regChildAge').value || 'N/A',
                avatar: 'https://via.placeholder.com/40/800000/FFFFFF?text=User'
            };

            // Simulate sending a confirmation email
            alert(`Confirmation Email Sent!\n\nA confirmation link has been sent to ${contact}. Welcome to Kinderfield Primary Sudirman Marketplace.`);
            
            completeLogin();
        }

        function handleLogin(e) {
            e.preventDefault();
            const userIn = document.getElementById('loginUsername').value;
            
            // Mock Login
            currentUser = {
                role: currentRole,
                name: userIn,
                contact: 'user@example.com',
                username: userIn,
                age: '35',
                childName: 'Student Name',
                childAge: '7',
                avatar: 'https://via.placeholder.com/40/800000/FFFFFF?text=User'
            };

            if (document.getElementById('rememberMe').checked) {
                localStorage.setItem('rememberedUser', JSON.stringify(currentUser));
            }

            completeLogin();
        }

        function completeLogin() {
            document.getElementById('authOverlay').classList.add('hidden');
            updateUIForLoggedInUser();
        }

        function logout() {
            localStorage.removeItem('rememberedUser');
            currentUser = null;
            document.getElementById('authOverlay').classList.remove('hidden');
            document.getElementById('userProfileDisplay').classList.add('hidden');
            document.getElementById('adminPanel').classList.add('hidden');
        }

        function updateUIForLoggedInUser() {
            document.getElementById('userProfileDisplay').classList.remove('hidden');
            document.getElementById('headerName').innerText = currentUser.name;
            document.getElementById('headerAvatar').src = currentUser.avatar;

            // Only School Admin can add/erase selling products
            if (currentUser.role === 'admin') {
                document.getElementById('adminPanel').classList.remove('hidden');
            } else {
                document.getElementById('adminPanel').classList.add('hidden');
            }
            renderProducts();
        }

        // Edit Profile
        function openProfileModal() {
            document.getElementById('editName').value = currentUser.name;
            document.getElementById('editAge').value = currentUser.age;
            document.getElementById('editAvatarUrl').value = currentUser.avatar;

            if (currentUser.role === 'parent') {
                document.getElementById('editParentFields').classList.remove('hidden');
                document.getElementById('editChildName').value = currentUser.childName;
                document.getElementById('editChildAge').value = currentUser.childAge;
            } else {
                document.getElementById('editParentFields').classList.add('hidden');
            }
            document.getElementById('profileModal').classList.remove('hidden');
        }

        function closeProfileModal() {
            document.getElementById('profileModal').classList.add('hidden');
        }

        function saveProfile(e) {
            e.preventDefault();
            currentUser.name = document.getElementById('editName').value;
            currentUser.age = document.getElementById('editAge').value;
            currentUser.avatar = document.getElementById('editAvatarUrl').value || currentUser.avatar;

            if (currentUser.role === 'parent') {
                currentUser.childName = document.getElementById('editChildName').value;
                currentUser.childAge = document.getElementById('editChildAge').value;
            }

            updateUIForLoggedInUser();
            closeProfileModal();
            alert('Profile updated successfully!');
        }

        // Product Management (Admin Only Features)
        function renderProducts() {
            const grid = document.getElementById('productGrid');
            grid.innerHTML = '';

            products.forEach(p => {
                const card = document.createElement('div');
                card.className = 'product-card';
                card.innerHTML = `
                    <img src="${p.img}" alt="${p.name}">
                    <div class="product-details">
                        <div>
                            <div class="product-title">${p.name}</div>
                            <div class="product-price">Rp ${p.price.toLocaleString('id-ID')}</div>
                        </div>
                        <div style="display:flex; gap:5px; margin-top:10px;">
                            <button class="btn-primary" style="flex:1;" onclick="addToCart(${p.id})">Add to Cart</button>
                            ${currentUser && currentUser.role === 'admin' ? 
                                `<button onclick="deleteProduct(${p.id})" style="background:red; color:white; border:none; padding:5px 10px; cursor:pointer; border-radius:4px;" title="Erase Product">🗑️</button>` 
                                : ''}
                        </div>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function handleAddProduct(e) {
            e.preventDefault();
            if (!currentUser || currentUser.role !== 'admin') {
                alert('Only school admins can add products.');
                return;
            }

            const name = document.getElementById('prodName').value;
            const price = parseInt(document.getElementById('prodPrice').value);
            const img = document.getElementById('prodImg').value || 'https://via.placeholder.com/250x180/4A0E0E/FFFFFF?text=Item';

            const newProd = {
                id: Date.now(),
                name: name,
                price: price,
                img: img
            };

            products.push(newProd);
            renderProducts();
            document.getElementById('addProductForm').reset();
        }

        function deleteProduct(id) {
            if (!currentUser || currentUser.role !== 'admin') {
                alert('Only school admins can erase products.');
                return;
            }
            if (confirm('Are you sure you want to erase this item from the store?')) {
                products = products.filter(p => p.id !== id);
                renderProducts();
            }
        }

        // Cart & Checkout Functionality
        function toggleCart() {
            document.getElementById('cartSidebar').classList.toggle('open');
        }

        function addToCart(productId) {
            const item = products.find(p => p.id === productId);
            const existing = cart.find(c => c.id === productId);

            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            updateCartUI();
        }

        function updateCartQuantity(id, qty) {
            const item = cart.find(c => c.id === id);
            if (item) {
                item.qty = parseInt(qty);
                if (item.qty <= 0) {
                    cart = cart.filter(c => c.id !== id);
                }
            }
            updateCartUI();
        }

        function updateCartUI() {
            const cartItemsContainer = document.getElementById('cartItems');
            cartItemsContainer.innerHTML = '';
            
            let total = 0;
            let totalItems = 0;

            cart.forEach(item => {
                const itemTotal = item.price * item.qty;
                total += itemTotal;
                totalItems += item.qty;

                const div = document.createElement('div');
                div.className = 'cart-item';
                div.innerHTML = `
                    <div>
                        <div style="font-weight:bold; font-size:14px;">${item.name}</div>
                        <div style="font-size:12px; color:var(--maroon);">Rp ${item.price.toLocaleString('id-ID')}</div>
                    </div>
                    <div>
                        <input type="number" min="1" class="cart-item-qty" value="${item.qty}" onchange="updateCartQuantity(${item.id}, this.value)">
                    </div>
                `;
                cartItemsContainer.appendChild(div);
            });

            document.getElementById('cartTotal').innerText = `Rp ${total.toLocaleString('id-ID')}`;
            document.getElementById('cartCount').innerText = totalItems;
        }

        function checkout() {
            if (cart.length === 0) {
                alert('Your shopping cart is empty.');
                return;
            }

            // Simulate generating order details & automated email dispatch
            let orderSummary = `ORDER CONFIRMATION - Kinderfield Primary Sudirman Marketplace\n`;
            orderSummary += `--------------------------------------------------\n`;
            orderSummary += `Parent Name: ${currentUser.name}\n`;
            orderSummary += `Child Name: ${currentUser.childName}\n`;
            orderSummary += `Child Age: ${currentUser.childAge}\n\n`;
            orderSummary += `Purchased Items:\n`;

            cart.forEach(i => {
                orderSummary += `- ${i.name} (Qty: ${i.qty}) = Rp ${(i.price * i.qty).toLocaleString('id-ID')}\n`;
            });

            orderSummary += `\nTotal Payment Amount: ${document.getElementById('cartTotal').innerText}\n`;
            orderSummary += `Payment Method: BCA Bank (Yayasan Tadika Cahaya Bangsa)\n`;
            orderSummary += `--------------------------------------------------\n`;

            // Confirm dispatch to administrative spreadsheet target email
            alert(`Thank you for your order!\n\nAll purchase & payment details have been compiled into a spreadsheet format and dispatched to:\nsudirman.primary@kinderfield.sch.id\n\nPlease transfer your payment to BCA Bank Account under the name Yayasan Tadika Cahaya Bangsa.`);

            cart = [];
            updateCartUI();
            toggleCart();
        }
    </script>
</body>
</html>
