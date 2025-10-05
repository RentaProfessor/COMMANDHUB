# BLACK BOX Project Hub

A static website showcasing the BLACK BOX Project - an offline voice assistant for seniors running on NVIDIA Jetson Orin Nano.

## 🚀 Quick Deploy to Cloudflare Pages

### Option 1: Direct Upload (Recommended)
1. Go to [Cloudflare Pages](https://pages.cloudflare.com/)
2. Click "Create a project"
3. Choose "Upload assets"
4. Drag and drop all files from this directory
5. Your site will be live in minutes!

### Option 2: Git Integration
1. Push this repository to GitHub/GitLab
2. Connect your repository to Cloudflare Pages
3. Set build settings:
   - **Build command**: `echo "No build required"`
   - **Build output directory**: `/` (root)
   - **Root directory**: `/` (root)

## 📁 Project Structure

```
BLACKBOXSETUp/
├── index.html          # Main website file
├── package.json        # Project metadata
├── _headers           # Cloudflare Pages headers configuration
├── _redirects         # Cloudflare Pages redirects configuration
└── README.md          # This file
```

## 🛠️ Local Development

### Prerequisites
- Python 3.x (for local server)
- Modern web browser

### Running Locally
```bash
# Navigate to project directory
cd BLACKBOXSETUp

# Start local server
python3 -m http.server 8000

# Open browser to http://localhost:8000
```

## 🌐 Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Interactive Navigation**: Smooth section switching
- **Copy-to-Clipboard**: Easy code snippet copying
- **Performance Charts**: Visual latency budget analysis
- **Accordion Interface**: Organized setup and troubleshooting guides
- **Modern UI**: Clean, accessible design with Tailwind CSS

## 📊 Performance

- **CDN Delivery**: Served from Cloudflare's global network
- **Optimized Assets**: Compressed and cached for fast loading
- **Mobile-First**: Responsive design for all devices
- **Accessibility**: WCAG compliant interface

## 🔧 Customization

### Updating Content
1. Edit `index.html` directly
2. The site uses vanilla JavaScript - no build process required
3. All styling is handled by Tailwind CSS via CDN

### Adding New Sections
1. Add new section div with unique ID
2. Update navigation links
3. Add section to JavaScript `sections` object
4. Update mobile navigation select options

### Styling Changes
- Modify the `<style>` block in `index.html`
- Tailwind classes can be added/removed as needed
- Color scheme uses slate and sky blue palette

## 📝 Content Sections

1. **Overview**: Project mission, status, and key metrics
2. **Hardware**: Complete bill of materials for the Jetson setup
3. **Setup Guide**: Interactive 8-phase installation process
4. **Software**: Technical stack and management scripts
5. **Performance**: Latency analysis and optimization details
6. **Troubleshooting**: Common issues and diagnostic commands

## 🔒 Security Headers

The `_headers` file configures:
- X-Frame-Options: DENY
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin
- Permissions-Policy: camera=(), microphone=(), geolocation=()

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🆘 Support

For issues with the website deployment:
1. Check Cloudflare Pages build logs
2. Verify all files are uploaded correctly
3. Test locally first with `python3 -m http.server 8000`

For BLACK BOX project questions, refer to the troubleshooting section in the website.

## 📄 License

MIT License - See project repository for details.

---

**Deployed on Cloudflare Pages** | **Built with ❤️ for the senior community**
