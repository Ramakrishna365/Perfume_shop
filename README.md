# Luxury Perfume Shop

A full-stack e-commerce website for selling luxury perfumes, built with React frontend and Node.js/MongoDB backend.

## Project Structure

```
perfume shop/
├── frontend/          # React frontend application
├── backend/           # Node.js/Express backend API
└── README.md         # This file
```

## Features

### Homepage
- **Responsive Navbar**: Navigation with mobile menu support
- **Hero Section**: Eye-catching banner with call-to-action
- **Featured Products**: Display of perfume cards with hover effects
- **Newsletter Signup**: Email subscription form

### Product Cards
- Interactive hover effects
- Product images with smooth transitions
- Star ratings and review counts
- Price display with available sizes
- Click to redirect to product details

### Product Page
- **Image Gallery**: Multiple product images with thumbnails
- **Detailed Information**: Full product description, pricing, and sizes
- **Reviews System**: Read and add customer reviews
- **Share Functionality**: Social media sharing
- **Size Selection**: Multiple size options with different prices
- **Add to Cart**: Interactive shopping cart functionality

### Backend Features
- RESTful API with Express.js
- MongoDB database with Mongoose
- Product management system
- Review system with ratings
- CORS enabled for frontend communication

## Tech Stack

### Frontend
- **React** 18.2.0
- **React Router DOM** 6.3.0
- **React Icons** 4.10.1
- **Axios** 1.4.0
- **CSS3** with modern styling

### Backend
- **Node.js** with Express.js
- **MongoDB** with Mongoose
- **CORS** middleware
- **dotenv** for environment variables

## Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd "d:\perfume shop\backend"
```

2. Install dependencies:
```bash
npm install
```

3. Start MongoDB service on your system

4. Seed the database with sample data:
```bash
npm run seed
```

5. Start the backend server:
```bash
npm run dev
```

The backend will run on http://localhost:5000

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd "d:\perfume shop\frontend"
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The frontend will run on http://localhost:3000

## Database Schema

### Product Model
- `name`: String (required)
- `brand`: String (required)
- `description`: String (required)
- `shortDescription`: String (required)
- `price`: Number (required)
- `sizes`: Array of {size: String, price: Number}
- `images`: Array of image URLs
- `category`: String
- `inStock`: Boolean
- `rating`: Number
- `reviews`: Array of review objects

### Review Schema
- `user`: String
- `rating`: Number (1-5)
- `comment`: String
- `date`: Date

## API Endpoints

- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products/:id/reviews` - Add review to product

## Responsive Design

The application is fully responsive with breakpoints for:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## Sample Products

The application comes pre-loaded with 6 luxury perfumes:
- Chanel No. 5
- Dior Sauvage
- Tom Ford Black Orchid
- Versace Eros
- YSL Black Opium
- Creed Aventus

Each product includes multiple images, detailed descriptions, size options, and sample reviews.

## Features Implemented

✅ Responsive navigation bar
✅ Call-to-action hero banner
✅ Product cards with hover effects
✅ Product card redirection to detail page
✅ Detailed product page with image gallery
✅ Reviews section with add/read functionality
✅ Share button with native sharing API
✅ Size selection with pricing
✅ Add to cart functionality
✅ MongoDB integration
✅ RESTful API
✅ Responsive design for all devices

## Future Enhancements

- User authentication and profiles
- Shopping cart persistence
- Payment integration
- Admin dashboard
- Product search and filtering
- Wishlist functionality
- Email notifications

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request
