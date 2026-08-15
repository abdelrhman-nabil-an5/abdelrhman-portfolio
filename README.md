# Abdelrhman Nabil – Portfolio (Modern Version)

Modern dark-themed portfolio website for Embedded Systems & Robotics.

## How to preview
Just open `index.html` in your browser.

## How to add your photo
1. Create a folder named `images` next to `index.html`
2. Put your photo inside (example: `me.jpg`)
3. In `index.html` find this part inside `.avatar-box`:

```html
AN
<!-- استبدل الـ AN بصورة شخصية:
<img src="images/me.jpg" alt="Abdelrhman Nabil" style="width:100%;height:100%;object-fit:cover;">
-->
```

Replace it with:

```html
<img src="images/me.jpg" alt="Abdelrhman Nabil" style="width:100%;height:100%;object-fit:cover;">
```

## How to add project images
Replace each `[ صورة المشروع ]` with:

```html
<img src="images/project-name.jpg" alt="Project Name" style="width:100%;height:100%;object-fit:cover;">
```

## Free hosting options
- **Netlify Drop**: https://app.netlify.com/drop (easiest)
- GitHub Pages
- Vercel

---
Made for Abdelrhman Nabil
