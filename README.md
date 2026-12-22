# Portfolio Template

A simple, fast, one-folder portfolio site you can publish for free on GitHub Pages. No build tools, no frameworks, just HTML and CSS that you edit as text.

**What you get:** a home page with a list of your projects, an About section with your photo, a Contact section, and one page per project with a main photo, write-up, optional videos and slides, and a photo gallery.

Everything starts with placeholder text and gray placeholder images, so you can see the layout and replace each piece with your own.

---

## 1. Get your own copy

Pick **one**:

- **Use this template** (recommended): click the green **Use this template** button at the top of this repo, then **Create a new repository**.
- **Fork**: click **Fork** at the top right.

**Name your new repository exactly `your-github-username.github.io`.** For example, if your username is `maria-lopez`, the repo is `maria-lopez.github.io`. This exact name is what makes GitHub publish it as your personal site. Make it **Public**.

## 2. Turn on GitHub Pages

1. In your new repo, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. Wait a minute or two, then open `https://your-github-username.github.io`. You should see the template.

## 3. Edit your site

You can do everything in the browser, with nothing to install.

**Edit a file:** open it in your repo, click the pencil icon (✏️), make your changes, and click **Commit changes**. Your site updates about a minute later.

**Upload photos or PDFs:** open the `images/` or `files/` folder, click **Add file → Upload files**, drop them in, and commit.

Prefer working on your computer? See [Working locally](#working-locally-optional) below.

### Checklist: what to change

Open `index.html`. Every spot you need to edit has a comment starting with `EDIT:`.

- [ ] Your name (top of the page, in the title, and in the header)
- [ ] The one-sentence intro
- [ ] Each project card: title, description, and the small line with year and where it was done
- [ ] The About section: your photo and two paragraphs
- [ ] Contact links: email, GitHub, LinkedIn
- [ ] `files/resume.pdf`: replace it with your resume, keeping the same file name

Then open each file in `projects/` and fill in the title, summary, write-up, and photos.

### Add a project

1. Open a file in `projects/` (for example `project-one.html`) and copy its contents.
2. Create a new file: **Add file → Create new file**, name it `projects/my-new-project.html`, paste, and edit.
3. Upload that project's photos to `images/`, named to match (see below).
4. In `index.html`, copy one whole `<li> ... </li>` block, paste it where you want it in the list, and point it at your new page and thumbnail.

To remove a project, delete its `<li>` block in `index.html` and delete its page in `projects/`.

### Photos

| Where it appears | Name it | Shape | Width |
|---|---|---|---|
| Your headshot | `profile.jpg` | square | 480 px |
| Home page thumbnail | `my-project-thumb.jpg` | 4:3 | 800 px |
| Top of a project page | `my-project-hero.jpg` | any | 1600 px |
| Project gallery | `my-project-1.jpg`, `my-project-2.jpg` | 4:3 | 1200 px |

**Resize your photos before uploading.** Phone photos are often 4000+ pixels wide and several megabytes, which makes your site slow to load. Free options: [squoosh.app](https://squoosh.app) (works in the browser), the Photos app on Windows, or Preview on Mac. Aim for **under 300 KB** per image.

**Use `.jpg` or `.png`, not `.heic`.** Chrome and Firefox can't display HEIC photos from iPhones. On iPhone, set *Settings → Camera → Formats → Most Compatible*, or convert them at squoosh.app.

### Optional: slide decks and videos

Each project page has commented-out blocks for a **slides PDF link** and **YouTube Shorts embeds**. Remove the `<!--` and `-->` around the one you want and fill in the file name or video ID. The instructions are written next to each block.

### Change the colors or font

Open `style.css`. The first block has the colors and font as named variables. Change those and the whole site updates.

---

## Working locally (optional)

If you'd like to edit on your computer and preview before publishing:

1. Install [Git](https://git-scm.com/downloads) (accept the defaults) and [VS Code](https://code.visualstudio.com).
2. Clone your repo. On Windows, open **Git Bash**. On Mac or Linux, open **Terminal**.
   ```
   git clone https://github.com/your-github-username/your-github-username.github.io.git
   cd your-github-username.github.io
   ```
3. Preview your site. Run this inside the folder, then open <http://localhost:8000>:
   ```
   python3 -m http.server 8000
   ```
   (On Windows, if `python3` isn't found, try `python -m http.server 8000`.) Or use the **Live Server** extension in VS Code.
4. After editing, publish your changes:
   ```
   git add .
   git commit -m "describe what you changed"
   git push
   ```

> **Note:** Git is the tool, and Git Bash is the terminal window on Windows that comes with it. Mac and Linux don't need Git Bash because their built-in terminal already works.

---

## Troubleshooting

**A photo or page works on my computer but is broken on the live site.**
File names are case-sensitive on GitHub Pages, but not on Windows or Mac. `Photo.JPG` and `photo.jpg` are different files online. Use **all-lowercase file names with hyphens** (`my-project-thumb.jpg`) and make sure the name in your HTML matches the real file exactly, including the extension.

**I get a 404 page.**
Check the file name and folder in the link, and check that the file was actually committed (look for it in your repo on github.com).

**I made a change but the live site looks the same.**
Wait a minute, then hard refresh with `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac), or open the site in a private window. You can also check the **Actions** tab in your repo for a green check on the latest "pages build and deployment".

**The site is slow to load.**
Your images are probably too large. Resize them (see Photos above).

**Still stuck?**
Copy the exact error message or take a screenshot before asking for help. It makes problems much faster to solve.

---

## For chapter leads: publishing this template

To let members click **Use this template**: put these files in a new public repo (for example `portfolio-template`), then go to **Settings** and check **Template repository**. Members will see the green **Use this template** button.

You can delete this section from your members' copies, or replace this README with a short one about your own site.
