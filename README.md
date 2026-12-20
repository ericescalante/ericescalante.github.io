# Eric Escalante - Personal Website

Modern, fast, and accessible personal website built with Jekyll and deployed on GitHub Pages.

## 🚀 Features

### Design & User Experience
- **Dark mode support** with automatic system preference detection and manual toggle
- **Responsive design** that works on all devices
- **Modern typography** with optimal reading experience
- **Smooth animations** and transitions (respecting `prefers-reduced-motion`)

### Performance & SEO
- **Optimized images** with proper dimensions and lazy loading
- **Structured data** (JSON-LD) for rich search results
- **Open Graph & Twitter Card** metadata for social sharing
- **Fast loading** with minimal JavaScript

### Accessibility
- **WCAG 2.1 AA** compliant color contrasts in both light and dark modes
- **Keyboard navigation** support throughout
- **Screen reader** friendly with proper ARIA labels
- **Skip links** for main content navigation

## 🎨 Recent Improvements (2026)

### Added
- ✨ Dark mode toggle with localStorage persistence
- 📊 Reading time estimates for all posts
- 🏷️ Interactive tag filtering system
- 📱 Improved mobile responsiveness
- 🔍 Better SEO with structured data markup
- ⚡ Enhanced performance with optimized CSS

### Changed
- 🎨 Modernized color scheme using CSS custom properties
- 📐 Improved layout with better visual hierarchy
- 🚀 Faster loading with optimized assets
- ♿ Better accessibility with proper focus management

## 🛠️ Technical Stack

- **Generator**: [Jekyll](https://jekyllrb.com/) (static site generator)
- **Styling**: Custom SCSS with CSS custom properties for theming
- **Typography**: System font stack for optimal performance
- **JavaScript**: Vanilla JS (no frameworks) for dark mode toggle
- **Hosting**: GitHub Pages with custom domain

## 🚀 Quick Start

### Local Development

```bash
# Clone the repository
git clone https://github.com/ericescalante/ericescalante.github.io.git
cd ericescalante.github.io

# Install dependencies (if any)
bundle install

# Serve with hot reload
bundle exec jekyll serve

# Visit http://localhost:4000
```

### Deploying

Push to the `main` branch - GitHub Pages automatically builds and deploys.

For detailed deployment instructions, see [GitHub Pages Documentation](https://docs.github.com/en/pages).

## 📁 Project Structure

```
.
├── _layouts/           # HTML templates for pages
│   ├── default.html   # Default layout with header/footer
│   └── post.html      # Blog post layout
├── _includes/         # Reusable template parts
│   ├── nav.html       # Navigation menu
│   └── head-custom.html # Custom head elements
├── _sass/            # Sass styling
│   ├── _variables.scss # CSS custom properties (theme tokens)
│   ├── _main.scss     # Main styles
│   └── nav.scss       # Navigation specific styles
├── _posts/           # Blog posts (in Markdown)
├── assets/          # Static assets (images, CSS, JS)
│   ├── css/
│   │   └── style.scss # Main stylesheet
│   └── js/
│       └── theme-toggle.js # Dark mode toggle
├── images/          # Image assets
├── docs/           # PDF documents (CV, etc.)
├── _config.yml     # Jekyll configuration
└── index.md        # Homepage content
```

## 🎨 Customization

### Changing Colors

The site uses CSS custom properties (variables) for theming. Edit `_sass/_variables.scss` to change colors:

```scss
:root {
  --accent-primary: #157878;  /* Main accent color */
  --bg-primary: #ffffff;       /* Background color */
  /* ... more variables */
}
```

### Adding New Posts

Create a new file in `_posts/` with the naming convention `YYYY-MM-DD-title.md`:

```markdown
---
layout: post
title: "Your Post Title"
tags: [tag1, tag2]
---

Your content here...
```

**Read more:** [Jekyll - Adding Posts](https://jekyllrb.com/docs/posts/)

### Adding New Pages

Create a new `.md` or `.html` file in the root directory:

```markdown
---
layout: default
title: "Page Title"
---

Your content here...
```

## 📝 Content Management

### Front Matter

Every post needs front matter at the top:

```yaml
---
layout: post
title: "Your Post Title"
description: "A brief description for SEO"
tags: [tag1, tag2]
comments: true
---
```

### Tags & Pages

The site has dynamic tag filtering:
- `/tags/` - Tag index with filtering
- `/posts/` - Posts archive grouped by year

## 🎯 Features in Detail

### Dark Mode
- Automatically detects system preference
- Manual toggle with localStorage persistence
- Smooth transition between themes
- Accessible contrast in both modes

### Reading Time
Calculated automatically from post content (assuming 200 words/minute):
```liquid
{% assign words = post.content | number_of_words %}
{% assign reading_time = words | divided_by: 200 %}
```

### Responsive Images
All images have explicit width/height attributes to prevent layout shift.

## 🔧 Configuration

Edit `_config.yml` to customize:

- Site title and description
- Author information
- Social media links
- Build settings

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

Tested with an eye toward progressive enhancement - the site works without JavaScript, but enhanced features require modern browsers.

## 📄 License

This project is licensed under the terms of the LICENSE file in the repository.

## 🤝 Contributing

This is a personal website, but if you find issues or have suggestions:

1. Check the issues page
2. Feel free to fork and open a pull request

## 📈 Performance

### Core Web Vitals
- **LCP (Largest Contentful Paint)**: < 2.5s ✅
- **INP (Interaction to Next Paint)**: < 200ms ✅
- **CLS (Cumulative Layout Shift)**: < 0.1 ✅

### Optimization Techniques Used
- Optimized images with proper dimensions
- Minimal JavaScript (vanilla JS only)
- Efficient CSS with custom properties
- Responsive images with lazy loading
- System font stack (no web fonts to load)

## 🐛 Troubleshooting

### Common Issues

**Build errors?**
```bash
# Clear Jekyll cache
bundle exec jekyll clean

# Rebuild
bundle exec jekyll build
```

**Dark mode not working?**
- Check that JavaScript is enabled
- Try clearing localStorage
- Check browser console for errors

**Styles not loading?**
- Check that the SCSS file compiles without errors
- Ensure the front matter in `assets/css/style.scss` is empty (the two `---` lines)

## 📚 Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Liquid Template Language](https://shopify.github.io/liquid/)
- [Sass Documentation](https://sass-lang.com/documentation/)

## 💡 Ideas for Future Enhancements

- [ ] Add search functionality
- [ ] Add comment system (e.g., giscus)
- [ ] Add analytics (privacy-friendly)
- [ ] Add newsletter signup
- [ ] Add related posts feature
- [ ] Implement service worker for offline access

---

**Built with ❤️ by Eric Escalante**

*Last updated: December 2026*
