# Technical Communication Learning Journey

A mobile-first website to track daily vocabulary, concepts, and learnings from Technical Communication studies.

## 📱 Features

- **Mobile-First Design**: Optimized for reading and updating on your phone
- **Sticky Navigation**: Quick access to all categories while scrolling
- **Collapsible Sections**: Tap to expand/collapse subcategories for better organization
- **Organized by Topic**: Grammar, Writing Styles, Document Types, Tools & Techniques
- **Smooth Scrolling**: Tap nav links to jump to sections instantly

## 📋 How to Use

### Daily Updates

1. Open `index.html` in a text editor (on mobile: use apps like Acode, QuickEdit, or any text editor)
2. Navigate to the category and subcategory you want to update
3. Find the template comment marked `<!-- TEMPLATE - Copy this block`
4. Copy the template entry
5. Paste it at the **top** of that subcategory's content (above existing entries)
6. Fill in your new learning with today's date
7. Update the "Last updated" date in the header
8. Save the file

### Category Structure

**📖 Grammar & Vocabulary**
- Terminology: Technical terms and definitions
- Grammar Rules: Rules with examples

**✍️ Writing Styles & Techniques**
- Writing Principles: Clarity, conciseness, etc.
- Sentence Structure: Patterns and constructions

**📄 Document Types**
- Reports & Proposals
- Instructions & Procedures
- Emails & Correspondence

**🛠️ Tools & Best Practices**
- Editing & Proofreading
- Style Guides & Standards
- Practice Exercises

### Publishing to GitHub Pages

#### First Time Setup:
```bash
cd "C:\Users\zeesh\Desktop\Technical Communication"
git init
git add .
git commit -m "Initial commit: Technical Communication learning site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/tc-notes.git
git push -u origin main
```

Then:
1. Go to your repository Settings → Pages
2. Select `main` branch as the source
3. Your site will be live at: `https://YOUR_USERNAME.github.io/tc-notes/`

#### Daily Updates:
```bash
cd "C:\Users\zeesh\Desktop\Technical Communication"
git add .
git commit -m "Day X: Added [topic] notes"
git push
```

Changes go live in 1-2 minutes!

## 🎨 Customization

**Colors**: Edit the `:root` variables in `styles.css`:
- `--primary-color`: Main heading color
- `--secondary-color`: Links and accents
- `--accent-color`: Entry border color
- `--nav-bg`: Navigation background

**Navigation**: Edit the nav links in `index.html` to add/remove categories

**Categories**: Add new sections by copying an existing `<section class="category">` block

## 💡 Mobile Tips

- **Collapsing**: Tap any subcategory header to collapse it and save space
- **Navigation**: Swipe left/right on the top nav bar to see all categories
- **Quick Jump**: Tap a nav link to instantly scroll to that section
- **Editing on Mobile**: Use apps like:
  - **Android**: Acode, QuickEdit, Turbo Editor
  - **iOS**: Textastic, Koder, Buffer Editor

## 📝 Template Format

Each entry follows this pattern:
```html
<div class="entry">
    <div class="date">Day X - [Date]</div>
    <div class="term"><strong>Term/Topic:</strong> Name</div>
    <div class="definition"><strong>Definition/Notes:</strong> Details</div>
    <div class="usage"><strong>Example/Usage:</strong> Example text</div>
</div>
```

Always add new entries at the **top** (newest first) for chronological tracking!

## 🚀 Quick Start

1. Clone/download this folder
2. Open `index.html` in any browser to preview
3. Edit `index.html` in any text editor to add content
4. Push to GitHub to publish online
5. Access from any device to review your notes

Happy learning! 📚
