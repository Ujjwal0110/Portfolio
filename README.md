# Modern Developer Portfolio

A premium, modern developer portfolio website built with React, Tailwind CSS, and Framer Motion. Features smooth animations, glassmorphism design, and a fully responsive layout.

## Features

- Dark theme with premium color palette
- Smooth animations and transitions using Framer Motion
- Glassmorphism-style project cards
- Responsive mobile-first design
- Working contact form with EmailJS integration
- Resume download functionality
- Smooth scrolling navigation

## Sections

- **Hero** - Name, role, tagline, and CTA buttons
- **About Me** - Professional introduction with feature highlights
- **Skills** - Animated skill cards with progress bars
- **Projects** - Glassmorphism project cards with hover effects
- **Contact** - Working contact form with EmailJS
- **Footer** - Social links and quick navigation

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure EmailJS (For Contact Form)

1. Create a free account at [EmailJS](https://www.emailjs.com/)
2. Create an email service and template
3. Get your Public Key, Service ID, and Template ID
4. Update the following in `src/components/Contact.tsx`:

```typescript
await emailjs.sendForm(
  'YOUR_SERVICE_ID',      // Replace with your Service ID
  'YOUR_TEMPLATE_ID',     // Replace with your Template ID
  formRef.current!,
  'YOUR_PUBLIC_KEY'       // Replace with your Public Key
);
```

### 3. Add Your Resume

1. Place your resume PDF in the `public` folder
2. Name it `resume.pdf` or update the filename in `src/components/Hero.tsx`

### 4. Customize Content

Edit the following files to personalize your portfolio:

- `src/components/Hero.tsx` - Name, role, tagline, social links
- `src/components/About.tsx` - Professional introduction
- `src/components/Skills.tsx` - Your skills and proficiency levels
- `src/components/Projects.tsx` - Your projects with descriptions
- `src/components/Contact.tsx` - Contact information
- `src/components/Footer.tsx` - Footer content

### 5. Run Development Server

```bash
npm run dev
```

### 6. Build for Production

```bash
npm run build
```

## Deployment to Netlify

1. Push your code to GitHub
2. Go to [Netlify](https://www.netlify.com/)
3. Click "New site from Git"
4. Connect your GitHub repository
5. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Click "Deploy site"

## Technologies Used

- React 18
- TypeScript
- Tailwind CSS
- Framer Motion
- EmailJS
- Vite
- Lucide React (Icons)

## License

MIT License - Feel free to use this template for your own portfolio!
# Portfolio
