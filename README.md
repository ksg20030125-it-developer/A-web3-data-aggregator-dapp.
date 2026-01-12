# 🐋 Whale - Web3 Crypto Aggregator DApp

A modern, feature-rich web3 data aggregator Decentralized Application (DApp) built with Next.js and React. Whale provides users with real-time cryptocurrency market data, comprehensive analytics, and an intuitive interface for tracking digital assets.

![Whale Landing Page](./public/assets/screenshots/4.png)

## 📸 Screenshots

### All Rankings - Cryptocurrency Market Overview
![All Rankings](./public/assets/screenshots/1.png)
*Real-time cryptocurrency rankings with price, market cap, 24h change, and circulating supply data*

### Coin Details - Deep Dive Analytics
![Bitcoin Details](./public/assets/screenshots/2.png)
*Detailed coin information with price history charts and comprehensive market analysis*

### Market Overview Dashboard
![Market Overview](./public/assets/screenshots/3.png)
*Bento grid layout showcasing market stats, dominance, volumes, and AI-powered insights*

## ✨ Features

- 📊 **Real-time Market Data** - Live cryptocurrency prices and market statistics from CoinGecko API
- 📈 **Interactive Charts** - Visual price history and market dominance analytics
- 🎨 **Modern UI/UX** - Clean, responsive design with dark/light theme support
- 📱 **Mobile Responsive** - Optimized for both desktop and mobile devices
- 🔍 **Detailed Analytics** - Comprehensive coin information and market insights
- 🌐 **Web3 Integration** - Wallet connection support (MetaMask, WalletConnect, Phantom, Coinbase)
- ⚡ **Fast Performance** - Built with Next.js 14 for optimal loading speeds
- 🎭 **Theme Toggle** - Seamless dark and light mode switching

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd WhaleAggregator
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

### Build for Production

```bash
npm run build
npm start
```

## 🛠️ Technologies Used

- **Framework:** Next.js 14.2.5
- **UI Library:** React 18
- **Styling:** Tailwind CSS
- **Language:** TypeScript
- **Animation:** Framer Motion
- **Charts:** Recharts
- **Icons:** Radix UI Icons, Lucide React
- **Data Formatting:** Millify
- **API:** CoinGecko API

## 📁 Folder Structure

```
WhaleAggregator/
├── src/
│   ├── app/                     # Next.js app directory
│   │   ├── (demo)/             # Demo pages
│   │   │   ├── dashboard/      # Main dashboard
│   │   │   ├── markets/        # Market pages
│   │   │   ├── cryptoprice/    # Price tracking
│   │   │   └── ...
│   │   ├── globals.css         # Global styles
│   │   └── layout.tsx          # Root layout
│   ├── components/             # Reusable UI components
│   │   ├── ui/                 # Base UI components
│   │   ├── sidebar-panel/      # Sidebar navigation
│   │   ├── connect-wallets/    # Wallet integration
│   │   └── ...
│   ├── features/               # Feature-specific components
│   │   ├── coins-data/         # Cryptocurrency data
│   │   ├── charts/             # Chart components
│   │   └── ...
│   ├── hooks/                  # Custom React hooks
│   ├── lib/                    # Utility functions
│   ├── providers/              # Context providers
│   └── types/                  # TypeScript definitions
├── public/
│   └── assets/                 # Static assets
│       ├── screenshots/        # App screenshots
│       ├── icons/              # Icon components
│       └── wallets/            # Wallet logos
└── ...
```

## 🎯 Key Pages

- **Landing Page** (`/`) - Introduction and app overview
- **Dashboard** (`/dashboard`) - Main analytics dashboard
- **All Rankings** (`/markets`) - Complete cryptocurrency rankings
- **Coin Details** - Individual cryptocurrency analysis
- **Market Overview** (`/markets/overview`) - Market statistics and insights
- **NFT Markets** (`/markets/nft`) - NFT marketplace data
- **Exchanges** (`/exchanges`) - Cryptocurrency exchange information
- **News** (`/news`) - Latest crypto news and updates
- **Profile** (`/profile`) - User profile management
- **Settings** (`/settings`) - Application settings

## 🔐 Web3 Wallet Support

- MetaMask
- WalletConnect
- Phantom
- Coinbase Wallet

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

Built with ❤️ using Next.js and React
