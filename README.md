# Tilefono eCommerce

Tilefono is a full-featured eCommerce web application for smartphone and mobile accessory sales. It provides both a customer-facing interface and an admin dashboard, with modern UI/UX built using server-side rendering and dynamic JavaScript.

---

## Features

### Customer Side
- Product listing with category, brand, price, and search filters
- Live search functionality
- Product detail view with multiple images
- Wishlist and cart functionality
- Checkout with address management and payment options (Wallet, COD, Razorpay)
- Coupon system
- User authentication with OTP and Google login
- Order history and invoice download

### Admin Panel
- Dashboard with order and user statistics
- Customer management (block/unblock)
- Product and category management with image upload and cropping
- Offer and coupon management
- Order management with real-time status updates
- Stock and inventory management
- Banner upload and homepage promotional management

---

## Tech Stack

| Layer        | Technology                   |
|--------------|------------------------------|
| Frontend     | HTML, CSS, JavaScript, EJS   |
| Backend      | Node.js, Express.js          |
| Database     | MongoDB with Mongoose        |
| Authentication | OTP via Twilio, Google OAuth |
| Payments     | Razorpay, Wallet, COD        |
| Image Handling | Multer, Cropper.js          |
| UI Enhancements | SweetAlert2, Moment.js     |

---

## Setup Instructions

```bash
# Clone the repository
git clone https://github.com/codeWithMuze/tilefono-ecommerce.git
cd tilefono-ecommerce

# Install dependencies
npm install

# Create a .env file and configure the environment variables

# Run the development server
npm start
