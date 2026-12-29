# 🌐 Syed Anas Ali | Personal Portfolio

A modern, fully responsive personal portfolio built with **React** and **Tailwind CSS**, featuring both light and dark modes. It brings my skills, projects, certificates, resume and contact details together in one place.

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-8-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)

## 🌟 Live Demo

👉 **[Visit my portfolio](https://syed-anas-ali-personal-portfolio-we.vercel.app)**

## 📖 About the Project

This portfolio is my personal space on the web, where recruiters, developers and collaborators can get to know my work and reach out to me.

It is a **fully responsive Single Page Application (SPA)** built with React. I used it to put core concepts into practice and to keep the code clean, reusable and easy to update.

## ⚡ Single Page Application

The browser loads a single HTML page, and React Router updates the content as you move around the site. This means:

- Navigation between pages happens without full reloads
- Project detail pages open smoothly from their cards
- The experience feels fast, much like a native app

## 📱 Fully Responsive

Built with Tailwind CSS, the layout adapts to different screen sizes, so the portfolio is comfortable to use on mobiles, tablets, laptops and desktops.
## ✨ Features

- **Light and dark mode** so visitors can browse in the theme they prefer
- **Fully responsive design** for mobile, tablet and desktop
- **Hero section** with a short introduction and quick links
- **About and Skills** sections covering my background and technologies
- **Projects showcase** presented as clean, easy-to-scan cards
- **Project detail pages** that open from the View Details button on each card
- **Certificates and Resume** views for my credentials
- **Contact form** powered by EmailJS, with no backend server required
- **Client-side routing** for smooth navigation without page reloads

## 🔍 How Project Details Work

Every project has its own unique ID. When you click **View Details** on a card:

1. React Router takes you to a detail page whose URL includes that project's ID.
2. The page reads the ID from the URL.
3. It finds the matching project and displays its information.

This way, a single reusable component serves the detail page for every project, so adding a new project doesn't require building a new page.

## ⚛️ React Concepts Used

| Concept | How it helps |
| --- | --- |
| Components | Split the interface into small, reusable pieces |
| Props | Pass data from parent components to child components |
| `useState` | Manages values that change as the user interacts |
| `useEffect` | Handles side effects after rendering |
| Conditional Rendering | Shows different UI depending on the current state |
| Context API & `useContext` | Shares data across components without prop drilling |
| Dynamic Routing | Creates a separate detail view for each project using its ID |

## 📦 Packages Used

### Dependencies

| Package | Purpose |
| --- | --- |
| `react`, `react-dom` | Building and rendering the user interface |
| `react-router` | Page navigation and dynamic project routes |
| `tailwindcss`, `@tailwindcss/vite` | Utility-first styling and Vite integration |
| `@emailjs/browser` | Sending contact form messages |
| `lucide-react` | Clean, lightweight interface icons |
| `react-icons` | Brand and social media icons |

### Development Dependencies

| Package | Purpose |
| --- | --- |
| `vite`, `@vitejs/plugin-react` | Development server and production builds |
| `eslint`, `@eslint/js` | Code quality checks |
| `eslint-plugin-react-hooks` | Enforces the rules of Hooks |
| `eslint-plugin-react-refresh` | Keeps components compatible with Fast Refresh |
| `globals` | Global variable definitions for ESLint |
| `@types/react`, `@types/react-dom` | Type hints for better editor support |

## 🚀 Getting Started

### Prerequisites

- **Node.js 22.22.0 or higher** (required by React Router 8)
- **npm**

### Installation

```bash
git clone https://github.com/Anas-syed89/Personal_Portfolio_Website.git
cd Personal_Portfolio_Website
npm install
npm run dev
```

Then open the local address shown in your terminal, usually `http://localhost:5173`.

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates an optimised production build |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Checks the code with ESLint |

## 🔮 Future Improvements

- Project filtering by technology
- Smoother animations and transitions
- Improved form validation
- SEO and performance enhancements

## 👤 Author

**Syed Anas Ali**

- GitHub: [@Anas-syed89](https://github.com/Anas-syed89)
- LinkedIn: [syedanasali2007](https://www.linkedin.com/in/syedanasali2007)

## ⭐ Support

If you like this project, please consider giving it a **star**. Thank you for visiting! 🚀
