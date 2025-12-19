# QR Code Generator

A simple, responsive QR code generator with dark theme that converts URLs into scannable QR codes.

## Features

- 🎨 Clean dark theme interface
- 📱 Fully responsive (desktop, tablet, mobile)
- 🔗 Automatic HTTPS protocol addition
- 💾 Multiple download formats (PNG, SVG, JPG)
- ⚡ Zero dependencies (uses CDN)
- ✨ Simple one-file application

## Usage

1. Open `index.html` in your web browser
2. Enter any URL in the input field
3. Click "Generate QR Code" or press Enter
4. Download in your preferred format (PNG, SVG, or JPG)
5. Scan the QR code with your phone to visit the URL

## Technical Details

- **Library:** QRCode.js (davidshimjs)
- **QR Code Size:** 256x256 pixels
- **Error Correction:** High (Level H)
- **File Naming:** qrcode-[timestamp].[extension]

## Browser Compatibility

Works in all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Android)

## License

This project uses QRCode.js which is available under the MIT license.