# FitTrack Pro - Fitness Tracking Application

A premium fitness tracking application with a beautiful dark-mode UI and glassmorphism design.

## Features

- 🏃‍♂️ Comprehensive fitness tracking
- 📊 Dashboard with performance metrics
- 🎨 Modern glassmorphism UI design
- 🌙 Dark mode optimized
- ⚡ Performance monitoring with Vercel Speed Insights

## Vercel Speed Insights Integration

This project is configured with Vercel Speed Insights to track and monitor web performance metrics including Core Web Vitals.

### How It Works

- Speed Insights is initialized via `speed-insights.js` 
- The script is included in all HTML pages
- Performance data is automatically collected and sent to Vercel when deployed
- View metrics in your Vercel dashboard under Speed Insights

### Files Modified

- `splash_screen/code.html` - Added Speed Insights script
- `login_screen/code.html` - Added Speed Insights script
- `register_screen/code.html` - Added Speed Insights script
- `home_dashboard/code.html` - Added Speed Insights script
- `speed-insights.js` - Speed Insights initialization script
- `package.json` - Added @vercel/speed-insights dependency

## Project Structure

```
stitch_fittrack_pro_fitness_app/
├── splash_screen/
│   └── code.html
├── login_screen/
│   └── code.html
├── register_screen/
│   └── code.html
├── home_dashboard/
│   └── code.html
├── speed-insights.js
├── index.html
├── package.json
└── vercel.json
```

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

This will start a local development server. Open your browser and navigate to `http://localhost:3000`.

### Deployment

Deploy to Vercel for automatic Speed Insights tracking:

```bash
vercel deploy
```

Or connect your Git repository to Vercel for continuous deployment.

## Speed Insights Configuration

After deployment:

1. Navigate to your project in the Vercel dashboard
2. Go to the Speed Insights tab
3. Enable Speed Insights for your project
4. Deploy your changes
5. Performance metrics will be collected automatically

## Technologies Used

- HTML5
- Tailwind CSS (via CDN)
- Google Fonts (Inter)
- Material Symbols Icons
- Vercel Speed Insights

## License

ISC
