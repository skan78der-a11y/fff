# Four.meme - Memecoin Launchpad

## Overview
This is a coin voting interface for Four.meme, a memecoin launchpad on BNB Chain. The site features an interactive voting system where users can vote for coins to earn rewards and prioritize listings.

## Project Structure
- `index.html` - Main HTML file with coin voting interface
- `*.css` - Stylesheet files (legacy)
- `*.svg`, `*.png` - Image assets and favicons
- `favicon-*.png` - Favicon files

## Features
- Interactive coin voting system
- Live vote feed showing recent votes with wallet addresses
- Progress bar visualization
- Auto-updating vote feed with simulated activity
- Responsive design for mobile and desktop
- Gradient styling matching Four.meme branding

## Setup
The project uses a simple Python HTTP server to serve the static files on port 5000.

## Recent Changes
- 2025-11-11: Initial import from GitHub  
- 2025-11-11: Integrated coin voting interface into original site (replaced 404 error)
- Maintained original site header, footer, and theme styling
- Used existing utility classes and #6CFF32 accent color for consistency
- Configured Python HTTP server workflow for static file serving
- Set up deployment configuration for autoscale
- Set up .gitignore for Replit environment
- 2025-11-11: Successfully configured for Replit environment
  - Installed Python 3.11
  - Created server.py with cache-control headers for proper updates
  - Configured web-server workflow on port 5000 with webview output
  - Set up deployment configuration for autoscale
  - Verified website displays correctly with voting interface
