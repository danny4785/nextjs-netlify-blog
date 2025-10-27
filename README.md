# Next.js Blog Template for Netlify

A modern, feature-rich blog template built with Next.js and Netlify CMS.

## Features

- **Tagging**: Organize content by tags
- **Author Support**: Display author information
- **Pagination**: Limit posts per page
- **CMS Integration**: Built with Netlify CMS for easy content management
- **SEO Optimized**: Built-in metadata and JSON-LD support
- **MDX Support**: Extend content with React components

## Tech Stack

- [Next.js](https://nextjs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Netlify CMS](https://www.netlifycms.org/)
- [MDX](https://mdxjs.com/)

## Getting Started

1. Clone this repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Deployment

Deploy to Netlify:

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/your-username/nextjs-netlify-blog-template&stack=cms)

## Customization

### Site Configuration

Update `config.json` with your site details:
- Site title and description
- Social media accounts
- Posts per page settings

### Content Management

Access the CMS at `/admin` to manage:
- Blog posts
- Author information
- Tags
- Site configuration

### Styling

All styles are located in:
- `src/components/` - Component styles using styled-jsx
- `public/styles/` - Global CSS files

## License

MIT