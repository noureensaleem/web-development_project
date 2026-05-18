<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Zone - Pre-book Your Activities</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Navigation Bar -->
    <nav class="navbar">
        <div class="container">
            <div class="navbar-brand">
                <h1>🎮 GAME ZONE</h1>
            </div>
            <ul class="nav-menu">
                <li><a href="#home" onclick="showPage('home')">Home</a></li>
                <li><a href="#activities" onclick="showPage('activities')">Activities</a></li>
                <li><a href="#bookings" onclick="showPage('bookings')">My Bookings</a></li>
                <li><a href="#login" onclick="showPage('login')" id="loginBtn">Login</a></li>
                <li><a href="#logout" onclick="logout()" id="logoutBtn" style="display:none;">Logout</a></li>
            </ul>
        </div>
    </nav>

    <!-- Auth Pages -->
    <div id="login" class="page">
        <div class="auth-container">
            <div class="auth-box">
                <h2>Welcome to Game Zone</h2>
                <p>Sign Up or Sign In</p>
                <form id="authForm" onsubmit="handleAuth(event)">
                    <div class="form-group">
                        <label for="fullName">Full Name</label>
                        <input type="text" id="fullName" placeholder="Enter your name" required>
                    </div>
                    <div class="form-group">
                        <label for="phone">Phone Number</label>
                        <input type="tel" id="phone" placeholder="Enter your phone number" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email ID</label>
                        <input type="email" id="email" placeholder="Enter your email" required>
                    </div>
                    <button type="submit" class="btn btn-primary">Continue</button>
                </form>
            </div>
        </div>
    </div>

    <!-- Home Page -->
    <div id="home" class="page active">
        <div class="hero-section">
            <div class="hero-content">
                <h1>Welcome to Game Zone</h1>
                <p>Where you can prebook your activity to enjoy with your loved ones</p>
                <button class="btn btn-primary btn-large" onclick="showPage('activities')">
                    Explore Activities
                </button>
            </div>
        </div>
    </div>

    <!-- Activities Page -->
    <div id="activities" class="page">
        <div class="container">
            <h1 class="page-title">Our Activities</h1>
            <p class="subtitle">Choose your favorite activity and book a slot</p>
            
            <div class="activities-grid" id="activitiesGrid">
                <!-- Activities will be populated by JavaScript -->
            </div>
        </div>
    </div>

    <!-- Activity Details Page -->
    <div id="activityDetails" class="page">
        <div class="container">
            <button class="btn btn-secondary" onclick="showPage('activities')">← Back to Activities</button>
            
            <div class="activity-detail">
                <div class="detail-images" id="detailImages">
                    <!-- Images will be populated here -->
                </div>
                
                <div class="detail-info">
                    <h1 id="detailTitle"></h1>
                    <p id="detailDescription"></p>
                    
                    <div class="availability-section">
                        <h3>Check Availability</h3>
                        <button class="btn btn-primary" onclick="toggleAvailability()">
                            Show Available Slots
                        </button>
                    </div>
                    
                    <div id="availabilityContent" class="availability-content" style="display:none;">
                        <h4>Select Date</h4>
                        <input type="date" id="dateInput" min="">
                        
                        <div class="slots-grid" id="slotsGrid">
                            <!-- Slots will be populated here -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Members Selection Page -->
    <div id="membersSelection" class="page">
        <div class="container">
            <button class="btn btn-secondary" onclick="showPage('activityDetails')">← Back</button>
            
            <div class="members-card">
                <h2>Select Number of Members</h2>
                <p id="selectedSlotInfo"></p>
                
                <div class="members-selector">
                    <label for="memberCount">Number of Members:</label>
                    <div class="counter">
                        <button onclick="decrementMembers()">−</button>
                        <input type="number" id="memberCount" value="1" min="1" max="20" readonly>
                        <button onclick="incrementMembers()">+</button>
                    </div>
                </div>
                
                <div class="booking-summary">
                    <h3>Booking Summary</h3>
                    <p>Activity: <strong id="summaryActivity"></strong></p>
                    <p>Date & Slot: <strong id="summarySlot"></strong></p>
                    <p>Members: <strong id="summaryMembers"></strong></p>
                    <p>Advance Payment: <strong>₹500</strong></p>
                    <p class="info-text">*Cancellation fee: ₹200 | Refund: ₹300</p>
                </div>
                
                <button class="btn btn-primary btn-large" onclick="proceedToPayment()">
                    Proceed to Payment
                </button>
            </div>
        </div>
    </div>

    <!-- Payment Page -->
    <div id="payment" class="page">
        <div class="container">
            <button class="btn btn-secondary" onclick="showPage('membersSelection')">← Back</button>
            
            <div class="payment-container">
                <h2>Payment Options</h2>
                
                <div class="payment-summary">
                    <h3>Order Summary</h3>
                    <p>Activity: <strong id="paymentActivity"></strong></p>
                    <p>Date & Time: <strong id="paymentDateTime"></strong></p>
                    <p>Members: <strong id="paymentMembers"></strong></p>
                    <hr>
                    <p class="total">Total Amount: <strong>₹500</strong></p>
                </div>
                
                <div class="payment-methods">
                    <h3>Select Payment Method</h3>
                    
                    <div class="payment-option">
                        <label>
                            <input type="radio" name="paymentMethod" value="upi" checked>
                            <span class="payment-label">
                                <strong>UPI Payment</strong>
                                <small>Google Pay / PhonePe</small>
                            </span>
                        </label>
                    </div>
                    
                    <div class="payment-option">
                        <label>
                            <input type="radio" name="paymentMethod" value="card">
                            <span class="payment-label">
                                <strong>Debit or Credit Card</strong>
                                <small>Visa / Mastercard / RuPay</small>
                            </span>
                        </label>
                    </div>
                </div>
                
                <button class="btn btn-primary btn-large" onclick="processPayment()">
                    Complete Payment - ₹500
                </button>
            </div>
        </div>
    </div>

    <!-- Booking Confirmation Page -->
    <div id="confirmation" class="page">
        <div class="container">
            <div class="confirmation-card">
                <div class="success-icon">✓</div>
                <h2>Booking Confirmed!</h2>
                <p>Your booking has been successfully confirmed.</p>
                
                <div class="confirmation-details">
                    <h3>Booking Details</h3>
                    <p>Booking ID: <strong id="bookingId"></strong></p>
                    <p>Activity: <strong id="confirmActivity"></strong></p>
                    <p>Date & Time: <strong id="confirmDateTime"></strong></p>
                    <p>Members: <strong id="confirmMembers"></strong></p>
                    <p>Amount Paid: <strong>₹500</strong></p>
                    
                    <div class="cancellation-policy">
                        <h4>Cancellation Policy</h4>
                        <ul>
                            <li>Advance Payment: ₹500</li>
                            <li>Cancellation Fee: ₹200</li>
                            <li>Refund Amount: ₹300</li>
                            <li>Refund Time: 2-3 working days</li>
                        </ul>
                    </div>
                </div>
                
                <p class="email-notice">✉ A confirmation email with invoice has been sent to <strong id="confirmEmail"></strong></p>
                
                <div class="confirmation-actions">
                    <button class="btn btn-primary" onclick="downloadInvoice()">
                        📥 Download Invoice
                    </button>
                    <button class="btn btn-secondary" onclick="showPage('home')">
                        Back to Home
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- My Bookings Page -->
    <div id="bookings" class="page">
        <div class="container">
            <h1 class="page-title">My Bookings</h1>
            <div id="bookingsList">
                <!-- Bookings will be populated here -->
            </div>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary-color: #FF6B6B;
    --secondary-color: #4ECDC4;
    --dark-color: #2C3E50;
    --light-color: #F7F7F7;
    --success-color: #2ECC71;
    --warning-color: #F39C12;
    --border-radius: 10px;
    --shadow: 0 5px 15px rgba(0,0,0,0.1);
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #F5F5F5;
    color: #333;
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Navbar */
.navbar {
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
    color: white;
    padding: 1rem 0;
    box-shadow: var(--shadow);
    position: sticky;
    top: 0;
    z-index: 100;
}

.navbar .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.navbar-brand h1 {
    font-size: 1.8rem;
    font-weight: bold;
}

.nav-menu {
    display: flex;
    list-style: none;
    gap: 2rem;
}

.nav-menu a {
    color: white;
    text-decoration: none;
    cursor: pointer;
    transition: 0.3s;
    font-weight: 500;
}

.nav-menu a:hover {
    opacity: 0.8;
    transform: scale(1.05);
}

/* Buttons */
.btn {
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: var(--border-radius);
    cursor: pointer;
    font-size: 1rem;
    font-weight: 600;
    transition: all 0.3s;
    text-decoration: none;
    display: inline-block;
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: #ff5252;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(255, 107, 107, 0.3);
}

.btn-secondary {
    background-color: var(--secondary-color);
    color: white;
}

.btn-secondary:hover {
    background-color: #42b8ac;
    transform: translateY(-2px);
}

.btn-large {
    padding: 1rem 2rem;
    font-size: 1.2rem;
}

/* Pages */
.page {
    display: none;
    min-height: calc(100vh - 80px);
    animation: fadeIn 0.3s ease-in;
}

.page.active {
    display: block;
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Hero Section */
.hero-section {
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
    color: white;
    padding: 6rem 2rem;
    text-align: center;
    border-radius: var(--border-radius);
    margin: 2rem 0;
}

.hero-content h1 {
    font-size: 3rem;
    margin-bottom: 1rem;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
}

.hero-content p {
    font-size: 1.3rem;
    margin-bottom: 2rem;
    opacity: 0.95;
}

/* Page Title */
.page-title {
    text-align: center;
    font-size: 2.5rem;
    color: var(--dark-color);
    margin: 2rem 0 1rem;
}

.subtitle {
    text-align: center;
    color: #666;
    margin-bottom: 2rem;
    font-size: 1.1rem;
}

/* Activities Grid */
.activities-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    padding: 2rem 0;
}

.activity-card {
    background: white;
    border-radius: var(--border-radius);
    overflow: hidden;
    box-shadow: var(--shadow);
    transition: all 0.3s;
    cursor: pointer;
}

.activity-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.15);
}

.activity-image {
    width: 100%;
    height: 200px;
    object-fit: cover;
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 4rem;
    color: white;
}

.activity-content {
    padding: 1.5rem;
}

.activity-content h3 {
    color: var(--primary-color);
    margin-bottom: 0.5rem;
    font-size: 1.3rem;
}

.activity-content p {
    color: #666;
    margin-bottom: 1rem;
    font-size: 0.95rem;
}

.activity-type {
    display: inline-block;
    background: var(--secondary-color);
    color: white;
    padding: 0.3rem 0.8rem;
    border-radius: 20px;
    font-size: 0.85rem;
    margin-bottom: 1rem;
}

/* Auth Container */
.auth-container {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: calc(100vh - 80px);
    padding: 2rem;
}

.auth-box {
    background: white;
    padding: 3rem;
    border-radius: var(--border-radius);
    box-shadow: var(--shadow);
    max-width: 400px;
    width: 100%;
}

.auth-box h2 {
    color: var(--primary-color);
    margin-bottom: 0.5rem;
    text-align: center;
    font-size: 1.8rem;
}

.auth-box p {
    text-align: center;
    color: #666;
    margin-bottom: 2rem;
}

.form-group {
    margin-bottom: 1.5rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: var(--dark-color);
}

.form-group input {
    width: 100%;
    padding: 0.75rem;
    border: 2px solid #e0e0e0;
    border-radius: 5px;
    font-size: 1rem;
    transition: 0.3s;
}

.form-group input:focus {
    outline: none;
    border-color: var(--primary-color);
    box-shadow: 0 0 5px rgba(255, 107, 107, 0.2);
}

#authForm button {
    width: 100%;
    margin-top: 1rem;
}

/* Activity Details */
.activity-detail {
    background: white;
    border-radius: var(--border-radius);
    overflow: hidden;
    box-shadow: var(--shadow);
    padding: 2rem;
    margin: 2rem 0;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
}

.detail-images {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

.detail-image {
    width: 100%;
    height: 300px;
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    border-radius: var(--border-radius);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 5rem;
    color: white;
}

.detail-info h1 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    font-size: 2rem;
}

.detail-info p {
    color: #666;
    margin-bottom: 1.5rem;
    line-height: 1.8;
}

.availability-section {
    margin: 2rem 0;
}

.availability-section h3 {
    margin-bottom: 1rem;
    color: var(--dark-color);
}

.availability-content {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: var(--border-radius);
    margin-top: 1rem;
}

.availability-content h4 {
    margin-bottom: 1rem;
    color: var(--dark-color);
}

#dateInput {
    width: 100%;
    padding: 0.75rem;
    border: 2px solid #ddd;
    border-radius: 5px;
    margin-bottom: 1.5rem;
    font-size: 1rem;
}

.slots-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
    gap: 1rem;
    margin-top: 1rem;
}

.slot-button {
    padding: 1rem;
    border: 2px solid #ddd;
    background: white;
    border-radius: 5px;
    cursor: pointer;
    transition: all 0.3s;
    font-weight: 600;
    text-align: center;
}

.slot-button:hover {
    border-color: var(--primary-color);
    background: var(--light-color);
}

.slot-button.available {
    border-color: var(--secondary-color);
    color: var(--secondary-color);
}

.slot-button.selected {
    background: var(--primary-color);
    color: white;
    border-color: var(--primary-color);
}

.slot-button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    background: #f0f0f0;
}

/* Members Selection */
.members-card {
    background: white;
    border-radius: var(--border-radius);
    padding: 3rem;
    box-shadow: var(--shadow);
    max-width: 600px;
    margin: 2rem auto;
}

.members-card h2 {
    color: var(--primary-color);
    margin-bottom: 1rem;
    text-align: center;
}

#selectedSlotInfo {
    text-align: center;
    color: #666;
    margin-bottom: 2rem;
}

.members-selector {
    background: var(--light-color);
    padding: 2rem;
    border-radius: var(--border-radius);
    margin-bottom: 2rem;
    text-align: center;
}

.members-selector label {
    display: block;
    margin-bottom: 1rem;
    font-weight: 600;
    color: var(--dark-color);
}

.counter {
    display: flex;
    justify-content: center;
    gap: 1rem;
    align-items: center;
}

.counter button {
    width: 50px;
    height: 50px;
    border: none;
    background: var(--primary-color);
    color: white;
    border-radius: 5px;
    font-size: 1.5rem;
    cursor: pointer;
    transition: 0.3s;
}

.counter button:hover {
    background: #ff5252;
}

.counter input {
    width: 100px;
    text-align: center;
    font-size: 1.5rem;
    padding: 0.5rem;
    border: 2px solid var(--primary-color);
    border-radius: 5px;
}

.booking-summary {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: var(--border-radius);
    margin-bottom: 2rem;
}

.booking-summary h3 {
    margin-bottom: 1rem;
    color: var(--primary-color);
}

.booking-summary p {
    margin-bottom: 0.5rem;
    color: #666;
}

.info-text {
    font-size: 0.9rem;
    color: #999;
    margin-top: 1rem;
    font-style: italic;
}

.members-card button {
    width: 100%;
}

/* Payment Container */
.payment-container {
    background: white;
    border-radius: var(--border-radius);
    padding: 2rem;
    box-shadow: var(--shadow);
    max-width: 600px;
    margin: 2rem auto;
}

.payment-summary {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: var(--border-radius);
    margin-bottom: 2rem;
}

.payment-summary h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
}

.payment-summary p {
    margin-bottom: 0.5rem;
    color: #666;
}

.payment-summary hr {
    margin: 1rem 0;
    border: none;
    border-top: 1px solid #ddd;
}

.total {
    font-size: 1.3rem;
    color: var(--dark-color);
}

.payment-methods {
    margin-bottom: 2rem;
}

.payment-methods h3 {
    color: var(--primary-color);
    margin-bottom: 1.5rem;
}

.payment-option {
    margin-bottom: 1rem;
}

.payment-option label {
    display: flex;
    align-items: center;
    padding: 1rem;
    border: 2px solid #ddd;
    border-radius: 5px;
    cursor: pointer;
    transition: all 0.3s;
}

.payment-option label:hover {
    border-color: var(--primary-color);
    background: var(--light-color);
}

.payment-option input[type="radio"] {
    margin-right: 1rem;
    cursor: pointer;
}

.payment-label {
    display: block;
}

.payment-label strong {
    color: var(--dark-color);
    display: block;
}

.payment-label small {
    color: #999;
    font-size: 0.9rem;
}

.payment-container button {
    width: 100%;
}

/* Confirmation */
.confirmation-card {
    background: white;
    border-radius: var(--border-radius);
    padding: 3rem;
    box-shadow: var(--shadow);
    max-width: 700px;
    margin: 2rem auto;
    text-align: center;
}

.success-icon {
    width: 80px;
    height: 80px;
    background: var(--success-color);
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3rem;
    margin: 0 auto 1rem;
}

.confirmation-card h2 {
    color: var(--success-color);
    font-size: 2rem;
    margin-bottom: 0.5rem;
}

.confirmation-card > p {
    color: #666;
    margin-bottom: 2rem;
}

.confirmation-details {
    background: var(--light-color);
    padding: 1.5rem;
    border-radius: var(--border-radius);
    margin: 2rem 0;
    text-align: left;
}

.confirmation-details h3 {
    color: var(--primary-color);
    margin-bottom: 1rem;
}

.confirmation-details p {
    margin-bottom: 0.5rem;
    color: #666;
}

.cancellation-policy {
    background: white;
    padding: 1rem;
    border-radius: 5px;
    margin-top: 1rem;
    border-left: 4px solid var(--warning-color);
}

.cancellation-policy h4 {
    color: var(--dark-color);
    margin-bottom: 0.5rem;
}

.cancellation-policy ul {
    list-style-position: inside;
    color: #666;
}

.cancellation-policy li {
    margin-bottom: 0.3rem;
}

.email-notice {
    background: var(--light-color);
    padding: 1rem;
    border-radius: 5px;
    margin-bottom: 2rem;
    color: #666;
}

.confirmation-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
}

.confirmation-actions button {
    flex: 1;
}

/* Bookings List */
#bookingsList {
    display: grid;
    gap: 1.5rem;
    padding: 2rem 0;
}

.booking-item {
    background: white;
    border-radius: var(--border-radius);
    padding: 1.5rem;
    box-shadow: var(--shadow);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.booking-item-info h3 {
    color: var(--primary-color);
    margin-bottom: 0.5rem;
}

.booking-item-info p {
    color: #666;
    margin: 0.3rem 0;
    font-size: 0.95rem;
}

.booking-status {
    padding: 0.5rem 1rem;
    border-radius: 20px;
    font-weight: 600;
    font-size: 0.9rem;
}

.booking-status.confirmed {
    background: var(--success-color);
    color: white;
}

.booking-status.pending {
    background: var(--warning-color);
    color: white;
}

.booking-actions {
    display: flex;
    gap: 0.5rem;
}

.booking-actions .btn {
    padding: 0.5rem 1rem;
    font-size: 0.9rem;
}

.empty-state {
    text-align: center;
    padding: 3rem 1rem;
    color: #999;
}

.empty-state p {
    font-size: 1.1rem;
    margin-bottom: 1.5rem;
}

/* Responsive */
@media (max-width: 768px) {
    .navbar .container {
        flex-direction: column;
        gap: 1rem;
    }

    .nav-menu {
        gap: 1rem;
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero-content h1 {
        font-size: 2rem;
    }

    .activity-detail {
        grid-template-columns: 1fr;
    }

    .activities-grid {
        grid-template-columns: 1fr;
    }

    .btn-large {
        width: 100%;
    }

    .confirmation-actions {
        flex-direction: column;
    }

    .booking-item {
        flex-direction: column;
        gap: 1rem;
        align-items: flex-start;
    }

    .booking-item-info {
        width: 100%;
    }

    .booking-status {
        align-self: flex-start;
    }
}



// Game Data
const activities = [
    {
        id: 1,
        name: 'Laser Tag',
        type: 'Indoor',
        description: 'Experience the ultimate laser tag adventure! Put on your gear and battle it out in our high-tech arena with thrilling gameplay for all skill levels.',
        icon: '🔫',
        images: ['🔫', '🎯', '💡'],
        slots: ['09:00 AM', '11:00 AM', '01:00 PM', '03:00 PM', '05:00 PM', '07:00 PM']
    },
    {
        id: 2,
        name: 'Paint Ball',
        type: 'Outdoor',
        description: 'Get messy and have fun! Our paintball arena offers exciting outdoor combat with professional equipment and multiple themed arenas.',
        icon: '🎨',
        images: ['🎨', '💥', '🎯'],
        slots: ['10:00 AM', '12:00 PM', '02:00 PM', '04:00 PM', '06:00 PM', '08:00 PM']
    },
    {
        id: 3,
        name: 'Trampoline Park',
        type: 'Indoor',
        description: 'Bounce, flip, and soar in our massive trampoline park! Perfect for families and friends looking for an energy-filled adventure.',
        icon: '🤸',
        images: ['🤸', '⬆️', '🎉'],
        slots: ['09:00 AM', '11:00 AM', '01:00 PM', '03:00 PM', '05:00 PM', '07:00 PM']
    },
    {
        id: 4,
        name: 'Soapy Football',
        type: 'Outdoor',
        description: 'Slide, kick, and score in our wet and slippery soccer arena! A hilarious and refreshing twist on traditional football.',
        icon: '⚽',
        images: ['⚽', '💦', '🌊'],
        slots: ['10:00 AM', '12:00 PM', '02:00 PM', '04:00 PM', '06:00 PM']
    },
    {
        id: 5,
        name: 'Go Karting',
        type: 'Indoor',
        description: 'Race against friends in our state-of-the-art electric go-kart track! Compete for the fastest lap and the championship title.',
        icon: '🏎️',
        images: ['🏎️', '🏁', '⚡'],
        slots: ['09:00 AM', '10:30 AM', '12:00 PM', '01:30 PM', '03:00 PM', '04:30 PM', '06:00 PM']
    },
    {
        id: 6,
        name: 'Cricket',
        type: 'Outdoor',
        description: 'Play cricket with our automatic ball thrower machine! Perfect for practice, matches, or casual fun with friends.',
        icon: '🏏',
        images: ['🏏', '🎱', '📍'],
        slots: ['08:00 AM', '10:00 AM', '12:00 PM', '02:00 PM', '04:00 PM', '06:00 PM']
    }
];

// State Management
let currentUser = null;
let selectedActivity = null;
let selectedDate = null;
let selectedSlot = null;
let selectedMembers = 1;
let currentBooking = null;

// Initialize
document.addEventListener('DOMContentLoaded', function() {
    loadUserFromStorage();
    renderActivities();
    setMinDate();
});

// Auth Functions
function handleAuth(event) {
    event.preventDefault();
   
    const fullName = document.getElementById('fullName').value;
    const phone = document.getElementById('phone').value;
    const email = document.getElementById('email').value;
   
    currentUser = {
        name: fullName,
        phone: phone,
        email: email,
        bookings: []
    };
   
    saveUserToStorage();
    updateAuthUI();
    showPage('activities');
   
    // Show welcome message
    alert(`Welcome ${fullName}! Your account has been created successfully.`);
    document.getElementById('authForm').reset();
}

function logout() {
    currentUser = null;
    localStorage.removeItem('gameZoneUser');
    updateAuthUI();
    showPage('login');
    selectedActivity = null;
    selectedDate = null;
    selectedSlot = null;
    selectedMembers = 1;
}

function saveUserToStorage() {
    localStorage.setItem('gameZoneUser', JSON.stringify(currentUser));
}

function loadUserFromStorage() {
    const stored = localStorage.getItem('gameZoneUser');
    if (stored) {
        currentUser = JSON.parse(stored);
        updateAuthUI();
    }
}

function updateAuthUI() {
    const loginBtn = document.getElementById('loginBtn');
    const logoutBtn = document.getElementById('logoutBtn');
   
    if (currentUser) {
        loginBtn.style.display = 'none';
        logoutBtn.style.display = 'block';
    } else {
        loginBtn.style.display = 'block';
        logoutBtn.style.display = 'none';
    }
}

// Page Navigation
function showPage(pageId) {
    if (!currentUser && pageId !== 'login' && pageId !== 'home') {
        showPage('login');
        return;
    }
   
    // Hide all pages
    const pages = document.querySelectorAll('.page');
    pages.forEach(page => page.classList.remove('active'));
   
    // Show selected page
    const selectedPage = document.getElementById(pageId);
    if (selectedPage) {
        selectedPage.classList.add('active');
        window.scrollTo(0, 0);
    }
}

// Activities Page
function renderActivities() {
    const grid = document.getElementById('activitiesGrid');
    grid.innerHTML = '';
   
    activities.forEach(activity => {
        const card = document.createElement('div');
        card.className = 'activity-card';
        card.onclick = () => showActivityDetails(activity.id);
       
        card.innerHTML = `
            <div class="activity-image">${activity.icon}</div>
            <div class="activity-content">
                <h3>${activity.name}</h3>
                <span class="activity-type">${activity.type}</span>
                <p>${activity.description.substring(0, 80)}...</p>
                <button class="btn btn-primary">View Details</button>
            </div>
        `;
       
        grid.appendChild(card);
    });
}

function showActivityDetails(activityId) {
    selectedActivity = activities.find(a => a.id === activityId);
    selectedDate = null;
    selectedSlot = null;
   
    // Populate details
    document.getElementById('detailTitle').textContent = selectedActivity.name;
    document.getElementById('detailDescription').textContent = selectedActivity.description;
   
    // Show images
    const imagesContainer = document.getElementById('detailImages');
    imagesContainer.innerHTML = '';
    selectedActivity.images.forEach((img, index) => {
        const imgDiv = document.createElement('div');
        imgDiv.className = 'detail-image';
        imgDiv.textContent = img;
        imagesContainer.appendChild(imgDiv);
    });
   
    // Reset availability
    document.getElementById('availabilityContent').style.display = 'none';
   
    showPage('activityDetails');
}

function toggleAvailability() {
    const content = document.getElementById('availabilityContent');
    if (content.style.display === 'none') {
        content.style.display = 'block';
        renderSlots();
    } else {
        content.style.display = 'none';
    }
}

function setMinDate() {
    const today = new Date();
    const minDate = new Date(today);
    minDate.setDate(minDate.getDate());
   
    const dateInput = document.getElementById('dateInput');
    dateInput.min = minDate.toISOString().split('T')[0];
    dateInput.value = minDate.toISOString().split('T')[0];
   
    // Render slots on load
    renderSlots();
}

function renderSlots() {
    const slotsGrid = document.getElementById('slotsGrid');
    slotsGrid.innerHTML = '';
   
    if (!selectedActivity) return;
   
    selectedActivity.slots.forEach(slot => {
        const button = document.createElement('button');
        button.className = 'slot-button available';
        button.textContent = slot;
        button.onclick = () => selectSlot(button, slot);
        slotsGrid.appendChild(button);
    });
}

function selectSlot(button, slot) {
    // Remove previous selection
    document.querySelectorAll('.slot-button').forEach(btn => {
        btn.classList.remove('selected');
    });
   
    // Mark new selection
    button.classList.add('selected');
    selectedSlot = slot;
    selectedDate = document.getElementById('dateInput').value;
}

function proceedToPayment() {
    if (!selectedSlot) {
        alert('Please select a time slot');
        return;
    }
   
    document.getElementById('selectedSlotInfo').innerHTML = `
        <strong>${selectedActivity.name}</strong> - ${selectedDate} at ${selectedSlot}
    `;
   
    document.getElementById('summaryActivity').textContent = selectedActivity.name;
    document.getElementById('summarySlot').textContent = `${selectedDate} at ${selectedSlot}`;
    document.getElementById('summaryMembers').textContent = selectedMembers;
   
    selectedMembers = 1;
    document.getElementById('memberCount').value = 1;
   
    showPage('membersSelection');
}

// Members Selection
function incrementMembers() {
    const input = document.getElementById('memberCount');
    if (parseInt(input.value) < 20) {
        input.value = parseInt(input.value) + 1;
        selectedMembers = parseInt(input.value);
    }
}

function decrementMembers() {
    const input = document.getElementById('memberCount');
    if (parseInt(input.value) > 1) {
        input.value = parseInt(input.value) - 1;
        selectedMembers = parseInt(input.value);
    }
}

function proceedToPayment() {
    if (!selectedSlot) {
        alert('Please select a time slot');
        return;
    }
   
    selectedMembers = parseInt(document.getElementById('memberCount').value);
   
    // Update booking summary
    document.getElementById('paymentActivity').textContent = selectedActivity.name;
    document.getElementById('paymentDateTime').textContent = `${selectedDate} at ${selectedSlot}`;
    document.getElementById('paymentMembers').textContent = selectedMembers;
   
    showPage('payment');
}

// Payment Processing
function processPayment() {
    const paymentMethod = document.querySelector('input[name="paymentMethod"]:checked').value;
   
    // Create booking
    currentBooking = {
        id: 'BK' + Date.now(),
        activity: selectedActivity.name,
        date: selectedDate,
        time: selectedSlot,
        members: selectedMembers,
        amount: 500,
        paymentMethod: paymentMethod,
        status: 'confirmed',
        bookingDate: new Date().toLocaleDateString()
    };
   
    // Add to user's bookings
    if (!currentUser.bookings) {
        currentUser.bookings = [];
    }
    currentUser.bookings.push(currentBooking);
    saveUserToStorage();
   
    // Show confirmation
    document.getElementById('bookingId').textContent = currentBooking.id;
    document.getElementById('confirmActivity').textContent = currentBooking.activity;
    document.getElementById('confirmDateTime').textContent = `${currentBooking.date} at ${currentBooking.time}`;
    document.getElementById('confirmMembers').textContent = currentBooking.members;
    document.getElementById('confirmEmail').textContent = currentUser.email;
   
    showPage('confirmation');
}

// Invoice Download
function downloadInvoice() {
    if (!currentBooking) return;
   
    const invoiceContent = `
GAME ZONE - BOOKING INVOICE
=====================================

Booking ID: ${currentBooking.id}
Booking Date: ${currentBooking.bookingDate}

ACTIVITY DETAILS:
Activity: ${currentBooking.activity}
Date: ${currentBooking.date}
Time: ${currentBooking.time}
Members: ${currentBooking.members}

CUSTOMER DETAILS:
Name: ${currentUser.name}
Email: ${currentUser.email}
Phone: ${currentUser.phone}

PAYMENT DETAILS:
Payment Method: ${currentBooking.paymentMethod.toUpperCase()}
Advance Payment: ₹${currentBooking.amount}
Status: ${currentBooking.status}

CANCELLATION POLICY:
- Advance Payment: ₹500
- Cancellation Fee: ₹200
- Refund Amount: ₹300
- Refund Time: 2-3 working days

=====================================
Thank you for booking with Game Zone!
Enjoy your activity and have fun!
=====================================
    `;
   
    // Create blob and download
    const blob = new Blob([invoiceContent], { type: 'text/plain' });
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `Invoice_${currentBooking.id}.txt`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    window.URL.revokeObjectURL(url);
   
    alert('Invoice downloaded successfully!');
}

// My Bookings
function showBookings() {
    showPage('bookings');
    renderBookings();
}

function renderBookings() {
    const bookingsList = document.getElementById('bookingsList');
    bookingsList.innerHTML = '';
   
    if (!currentUser || !currentUser.bookings || currentUser.bookings.length === 0) {
        bookingsList.innerHTML = `
            <div class="empty-state">
                <p>You don't have any bookings yet.</p>
                <button class="btn btn-primary" onclick="showPage('activities')">
                    Browse Activities
                </button>
            </div>
        `;
        return;
    }
   
    currentUser.bookings.forEach(booking => {
        const bookingDiv = document.createElement('div');
        bookingDiv.className = 'booking-item';
       
        bookingDiv.innerHTML = `
            <div class="booking-item-info">
                <h3>🎮 ${booking.activity}</h3>
                <p><strong>Booking ID:</strong> ${booking.id}</p>
                <p><strong>Date:</strong> ${booking.date} at ${booking.time}</p>
                <p><strong>Members:</strong> ${booking.members}</p>
                <p><strong>Amount Paid:</strong> ₹${booking.amount}</p>
            </div>
            <div class="booking-status ${booking.status}">
                ${booking.status.charAt(0).toUpperCase() + booking.status.slice(1)}
            </div>
            <div class="booking-actions">
                <button class="btn btn-secondary btn-sm" onclick="downloadBookingInvoice('${booking.id}')">
                    📥 Invoice
                </button>
                <button class="btn btn-primary btn-sm" onclick="cancelBooking('${booking.id}')">
                    ❌ Cancel
                </button>
            </div>
        `;
       
        bookingsList.appendChild(bookingDiv);
    });
}

function downloadBookingInvoice(bookingId) {
    const booking = currentUser.bookings.find(b => b.id === bookingId);
    if (!booking) return;
   
    const invoiceContent = `
GAME ZONE - BOOKING INVOICE
=====================================

Booking ID: ${booking.id}
Booking Date: ${booking.bookingDate}

ACTIVITY DETAILS:
Activity: ${booking.activity}
Date: ${booking.date}
Time: ${booking.time}
Members: ${booking.members}

CUSTOMER DETAILS:
Name: ${currentUser.name}
Email: ${currentUser.email}
Phone: ${currentUser.phone}

PAYMENT DETAILS:
Payment Method: ${booking.paymentMethod.toUpperCase()}
Advance Payment: ₹${booking.amount}
Status: ${booking.status}

CANCELLATION POLICY:
- Advance Payment: ₹500
- Cancellation Fee: ₹200
- Refund Amount: ₹300
- Refund Time: 2-3 working days

=====================================
Thank you for booking with Game Zone!
Enjoy your activity and have fun!
=====================================
    `;
   
    const blob = new Blob([invoiceContent], { type: 'text/plain' });
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `Invoice_${booking.id}.txt`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    window.URL.revokeObjectURL(url);
   
    alert('Invoice downloaded successfully!');
}

function cancelBooking(bookingId) {
    if (!confirm('Are you sure you want to cancel this booking?\n\nRefund Amount: ₹300 (After ₹200 cancellation fee)\nRefund Time: 2-3 working days')) {
        return;
    }
   
    const bookingIndex = currentUser.bookings.findIndex(b => b.id === bookingId);
    if (bookingIndex > -1) {
        currentUser.bookings[bookingIndex].status = 'cancelled';
        saveUserToStorage();
        renderBookings();
        alert('Booking cancelled successfully!\n₹300 will be refunded within 2-3 working days.');
    }
}

// Button size styling adjustment in CSS
const style = document.createElement('style');
style.textContent = `
    .btn-sm {
        padding: 0.5rem 1rem;
        font-size: 0.9rem;
    }
   
    @media (max-width: 768px) {
        .booking-item {
            flex-direction: column;
        }
       
        .booking-actions {
            width: 100%;
            flex-direction: column;
        }
       
        .booking-actions .btn {
            width: 100%;
        }
    }
`;
document.head.appendChild(style);




