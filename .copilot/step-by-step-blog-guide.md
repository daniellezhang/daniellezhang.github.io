# Step-by-Step Guide: Creating a Custom Blog + Personal Website with HTML/Markdown

## 1. Plan Your Website Structure
- Decide on main pages: Home, About, Blog, Contact, etc.
- For a blog, create a folder (e.g., `posts/`) for your articles.

## 2. Write Content in Markdown or HTML
- Use `.md` files for easy writing, or `.html` for full control.
- Example structure:
  - `index.html` (Home)
  - `about.html` (About)
  - `posts/first-post.md` (Blog post)

## 3. (Optional) Use a Static Site Generator
- Tools like Jekyll, Hugo, or Eleventy convert Markdown to HTML and generate blog indexes.
- Install a generator (e.g., Jekyll: `gem install jekyll bundler`).
- Initialize your site: `jekyll new .` or follow the tool's docs.
- Place your Markdown posts in the appropriate folder (e.g., `_posts/` for Jekyll).

## 4. Add Styling
- Create a `style.css` file for custom styles.
- Link it in your HTML files: `<link rel="stylesheet" href="style.css">`

## 5. Test Locally
- Open your HTML files in a browser.
- If using a generator, run the local server (e.g., `jekyll serve`).

## 6. Set Up Version Control
- Initialize a Git repository: `git init`
- Commit your files: `git add . && git commit -m "Initial commit"`

## 7. Choose a Hosting Platform
- **GitHub Pages** (recommended for static sites):
  - Push your repo to GitHub.
  - In repo settings, enable GitHub Pages.
  - Set the branch (e.g., `main` or `gh-pages`).
- **Netlify/Vercel/Cloudflare Pages**:
  - Sign up and connect your GitHub repo.
  - Configure build settings if using a generator.
  - Deploy and set up a custom domain if desired.

## 8. Update and Maintain
- Add new posts by creating new Markdown or HTML files.
- Commit and push changes to update your site.

---

### Resources
- [Jekyll Docs](https://jekyllrb.com/docs/)
- [GitHub Pages Guide](https://pages.github.com/)
- [Netlify Docs](https://docs.netlify.com/)
- [Vercel Docs](https://vercel.com/docs)
- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)

---

Feel free to customize this workflow to fit your needs!