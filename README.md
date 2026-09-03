# Developer Portfolio

A modern, responsive, and fully static personal portfolio website designed for developers. Built with HTML5, CSS3, and Vanilla JavaScript, adhering to modern UI/UX principles with glassmorphism and subtle animations.

## Features

- **Modern UI**: Clean typography, glassmorphism elements, and smooth scrolling.
- **Dark/Light Mode**: Toggle seamlessly between dark and light themes (preference saved in localStorage).
- **Fully Responsive**: Optimized for Mobile, Tablet, and Desktop screens.
- **Scroll Animations**: Subtle reveal animations triggered via the Intersection Observer API.
- **Skill Progress Bars**: Animated progress bars showing proficiency.
- **No Backend**: Fully static, contact form is UI-only for display purposes.

## Folder Structure

```
portfolio/
 ├── index.html        # Main HTML file containing all sections
 ├── css/
 │    └── style.css    # CSS variables, responsive layout, animations
 ├── js/
 │    └── script.js    # Theme toggle, intersection observers, mobile menu logic
 ├── README.md         # Detailed instructions overview
```

## Deployment on GitHub Pages

This portfolio is ready to be deployed on GitHub Pages with zero configuration:

1. Create a new repository on GitHub (e.g., `username.github.io` or `portfolio`).
2. Run the following commands to initialize and push your code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/reponame.git
   git push -u origin main
   ```
3. Go to your repository settings on GitHub.
4. Navigate to the **Pages** section on the left sidebar.
5. Under **Source**, select the `main` branch and `/ (root)` folder, then click Save.
6. Your portfolio will be live at `https://yourusername.github.io/reponame/`.

## Built With

- HTML5
- CSS3 (Flexbox/Grid, Custom Properties)
- Vanilla JavaScript (ES6+)
- [Phosphor Icons](https://phosphoricons.com/)
- [Google Fonts](https://fonts.google.com/) (Outfit & Fira Code)
