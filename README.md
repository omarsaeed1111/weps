# TechHub - Modern Tech Website

A premium, modern website built with HTML, Tailwind CSS, and JavaScript, featuring a Node.js backend for security and user data protection.

## 🚀 Features

- **Modern Design**: Premium UI with dark/light theme toggle
- **Responsive Layout**: Mobile-first design that works on all devices
- **6 Content Sections**: Tech reviews, tutorials, AI resources, recipes, entertainment, and money tips
- **Security**: Built-in security headers and CORS protection
- **Performance**: Optimized loading with lazy loading and animations
- **Future-Ready**: Ready for user authentication and database integration

## 🛠️ Tech Stack

### Frontend
- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework
- **JavaScript (ES6+)** - Interactive functionality
- **Responsive Design** - Mobile-first approach

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **Helmet** - Security middleware
- **CORS** - Cross-origin resource sharing
- **Environment Variables** - Configuration management

## 📁 Project Structure

```
modern-tech-website/
├── frontend/
│   ├── index.html          # Main HTML file
│   ├── css/
│   │   ├── input.css       # Tailwind CSS input
│   │   └── styles.css      # Compiled CSS
│   ├── js/
│   │   └── main.js         # JavaScript functionality
│   └── assets/             # Images, icons, fonts
├── backend/
│   ├── server.js           # Express server
│   ├── routes/             # API routes
│   ├── middleware/         # Security middleware
│   └── models/             # Data models
├── package.json            # Dependencies
├── tailwind.config.js      # Tailwind configuration
├── .env.example            # Environment variables template
└── README.md              # Documentation
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd modern-tech-website
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Build CSS**
```bash
npm run build:css
```

5. **Start development server**
```bash
npm run dev
```

### Available Scripts

- `npm run dev` - Start development server with live reload
- `npm run build:css` - Build Tailwind CSS
- `npm run server` - Start backend server only
- `npm run client` - Start frontend server only

## 🎯 Content Sections

1. **Tech Reviews** - Latest mobile and gadget reviews with ratings
2. **Tech Tutorials** - Step-by-step guides for apps and software
3. **AI Resources** - ChatGPT tutorials and AI tool guides
4. **Food Recipes** - Healthy diet plans and delicious recipes
5. **Entertainment** - Movie and series summaries
6. **Money Tips** - Online earning strategies and work-from-home guides

## 🔧 Configuration

### Environment Variables
Create a `.env` file based on `.env.example`:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/techhub
JWT_SECRET=your-secret-key
```

### Tailwind CSS
Customize the design by editing `tailwind.config.js`:

- Colors: Modify the `colors` object
- Fonts: Update the `fontFamily` configuration
- Animations: Add custom animations in `keyframes`

## 🎨 Customization

### Colors
The color scheme can be customized in `tailwind.config.js`:

```javascript
colors: {
  primary: {
    50: '#eff6ff',
    500: '#3b82f6',
    600: '#2563eb',
    700: '#1d4ed8',
    900: '#1e3a8a'
  }
}
```

### Fonts
Default font is Inter from Google Fonts. Change in `tailwind.config.js`:

```javascript
fontFamily: {
  sans: ['Your Font', 'system-ui', 'sans-serif']
}
```

## 📱 Responsive Design

The website is fully responsive with breakpoints:
- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🔒 Security Features

- **Helmet.js**: Security headers
- **CORS**: Cross-origin resource sharing
- **Input Validation**: Sanitization of user inputs
- **Rate Limiting**: Protection against abuse

## 🚀 Deployment

### Vercel (Recommended)
1. Push to GitHub
2. Import to Vercel
3. Set environment variables
4. Deploy

### Other Platforms
- **Netlify**: Drag and drop the frontend folder
- **Heroku**: Use the backend server
- **DigitalOcean**: Docker deployment ready

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support, email support@techhub.com or join our Discord server.

---

Made with ❤️ by the TechHub Team
