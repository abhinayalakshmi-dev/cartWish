# cartWish
itCartWish is a MERN-stack e-commerce web application that allows users to browse products, explore categories, manage shopping carts, and place orders through a user-friendly interface.

## Features
- **Authentication:** User login, signup, and protected routes
- **Product Catalog:** Browse products and view detailed single-product pages
- **Shopping Cart:** Add, update, and remove items using React Context & Reducers
- **Order Management:** View past and current orders (`MyOrder`)
- **Modular Architecture:** Separated custom hooks, API services, reducers, and utility functions

## Project Structure
```text
├── public/                 # Static public assets
├── src/
│   ├── assets/             # Images, icons, and fonts
│   ├── components/
│   │   ├── Authentication/ # Login, Signup, and auth forms
│   │   ├── Cart/           # Shopping cart UI
│   │   ├── Common/         # Reusable UI components
│   │   ├── Home/           # Landing page components
│   │   ├── MyOrder/        # Order history & details
│   │   ├── Navbar/         # Navigation bar
│   │   ├── Products/       # Product listing & filters
│   │   ├── Routing/        # App routes & protected route wrappers
│   │   └── SingleProduct/  # Individual product detail view
│   ├── contexts/           # React Context providers
│   ├── hooks/              # Custom React hooks
│   ├── reducers/           # State reducers
│   ├── services/           # API calls and backend services
│   ├── utils/              # Helper functions
│   ├── App.css             # App-level styles
│   ├── App.jsx             # Root component
│   ├── config.json         # App configuration
│   ├── index.css           # Global styles
│   └── main.jsx            # Entry point
├── .eslintrc.cjs           # ESLint configuration
├── .gitattributes          # Git attributes
├── .gitignore              # Ignored files and folders
├── index.html              # HTML entry point
├── package-lock.json       # Locked dependency versions
├── package.json            # Project metadata & dependencies
└── vite.config.js          # Vite configuration
```

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm

### Installation & Setup
1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```
