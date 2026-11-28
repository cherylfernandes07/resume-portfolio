# Cheryl F - AI Engineer Portfolio

A modern, responsive portfolio and resume website for Cheryl F, an AI Engineer. This project showcases professional experience, skills, projects, and activity.

## 🌟 Features

- **Responsive Design**: Mobile-friendly layout that works on all devices
- **Dark Mode**: Toggle between light and dark themes for better accessibility
- **GitHub Integration**: 
  - GitHub calendar showing commit activity
  - GitHub activity feed displaying recent contributions
- **Social Links**: Quick access to professional profiles (LinkedIn, GitHub, personal website)
- **Bootstrap Framework**: Clean, modern UI built with Bootstrap 5
- **FontAwesome Icons**: Comprehensive icon library for visual enhancement

## 🛠️ Tech Stack

- **HTML5**: Semantic markup
- **CSS3**: Custom styles with responsive design
- **Bootstrap 5**: Frontend framework for responsive layout
- **JavaScript**: Vanilla JS for interactivity and GitHub integrations
- **FontAwesome**: Icon library
- **Plugins**:
  - [GitHub Calendar](https://github.com/IonicaBizau/github-calendar) - Visual commit history
  - [GitHub Activity Feed](https://github.com/caseyscarborough/github-activity) - Recent activity display
  - [Vanilla RSS](https://github.com/sdepold/vanilla-rss) - RSS feed integration

## 📁 Project Structure

```
resume-portfolio/
├── index.html              # Main portfolio page
├── favicon.ico             # Website icon
├── license.txt             # License information
├── assets/
│   ├── css/
│   │   └── styles.css      # Custom styles
│   ├── js/
│   │   └── main.js         # JavaScript functionality
│   ├── images/
│   │   ├── Cheryl-F.jpg    # Profile photo
│   │   └── projects/       # Project images
│   ├── fontawesome/        # FontAwesome icon library
│   ├── plugins/
│   │   ├── bootstrap/      # Bootstrap framework
│   │   ├── github-activity/
│   │   ├── github-calendar/
│   │   ├── dark-mode-switch/
│   │   ├── vanilla-rss/
│   │   └── popper.min.js
│   └── scss/               # SCSS source files
└── README.md               # This file
```

## 🚀 Getting Started

### Prerequisites
- A web browser (Chrome, Firefox, Safari, Edge)
- No server-side dependencies required

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/cherylfernandes07/resume-portfolio.git
cd resume-portfolio
```

2. Open the portfolio in your browser:
   - Simply open `index.html` in your web browser
   - Or serve locally using a simple HTTP server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Python 2
     python -m SimpleHTTPServer 8000
     
     # Node.js (requires http-server: npm install -g http-server)
     http-server
     ```

3. Access at `http://localhost:8000`

## 🎨 Customization

### Edit Your Information
- Update profile details in `index.html` header section
- Replace `assets/images/Cheryl-F.jpg` with your profile photo
- Modify social media links in the header

### Customize Colors & Styles
- Edit `assets/css/styles.css` for custom styling
- Modify SCSS files in `assets/scss/` for more advanced customization
- Update dark mode styles in `assets/scss/_dark-mode.scss`

### Configure GitHub Integration
In `assets/js/main.js`, update:
- GitHub username for calendar: `new GitHubCalendar("#github-graph", "YOUR-USERNAME")`
- GitHub username for activity feed: `GitHubActivity.feed({ username: "YOUR-USERNAME" })`

### Modify RSS Feed
In `assets/js/main.js`, change the RSS feed URL:
```javascript
"https://feeds.feedburner.com/TechCrunch/startups"  // Update this URL
```

## 📱 Responsive Breakpoints

The portfolio is optimized for:
- Mobile phones (320px and up)
- Tablets (768px and up)
- Desktops (1024px and up)

## 🌙 Dark Mode

The portfolio includes a dark mode toggle switch. User preference is maintained via browser storage for a seamless experience.

## 📄 License

See [LICENSE.txt](./license.txt) for license information.

## 🔗 Connect

- **LinkedIn**: [cheryl-f-90967611](https://www.linkedin.com/in/cheryl-f-90967611/)
- **GitHub**: [@cherylfernandes07](https://github.com/cherylfernandes07)
- **Personal Site**: [cferns3456](https://sites.google.com/view/cferns3456/home)

## 💡 Contributing

This is a personal portfolio project. Feel free to fork and customize it for your own use!

## 🙏 Acknowledgments

- Bootstrap team for the responsive framework
- FontAwesome for the icon library
- Authors of GitHub Calendar and GitHub Activity plugins
- Vanilla RSS for feed integration

---

**Last Updated**: November 2026
