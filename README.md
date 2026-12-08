# Zero to Live: Portfolio Starter Template

Welcome to the official starter repository for the **Peak Craft Informatics Community (PCIC)** workshop: **Zero to Live: Build and Deploy Your First Portfolio on GitHub Pages** at Hawassa University Institute of Technology.

This template is designed for undergraduate students from **any academic discipline** (Engineering, Architecture, Informatics, Health Sciences, Business, Agriculture, Law, Arts, and more). No prior coding experience is required. If you can edit a sentence, you can launch this website.

**Live Demo:** [View the sample portfolio](https://pcicc.github.io/portfolio-starter/)

---

## What's Inside

- **`index.html`**: Holds your text and sections (Hero, About, Skills, Featured Work, Volunteering, Education & Experience, and Contact), guided by numbered `EDIT 1` to `EDIT 15` comments.
- **`style.css`**: Controls colors, spacing, dark mode, and mobile layout. You only need to touch **PART 1** at the top to change your colors. It works offline with zero external libraries and supports Amharic (Ge'ez) text out of the box.

---

## Step 1: Create Your Own Copy

1. Click the green **Use this template** button at the top right of this page and select **Create a new repository**.
2. Set the **Repository name** to **`your-github-username.github.io`** (use your exact GitHub username in lowercase).
3. Keep the repository **Public** (required for free GitHub Pages hosting).
4. Click **Create repository**.

> **Working in pairs on one device?** Partner A logs in normally. When it is time to swap roles, Partner B opens a **Private / Incognito browser window**, logs into their own GitHub account, and repeats these steps so both partners leave with their own live site.

---

## Step 2: Choose Your Editing Track

### Track A: Browser Track (Default, No Installation Required)
Best for beginners, university lab desktops, shared laptops, or mobile backup.

- **Simple file editor:** Click `index.html` (or `style.css`) in your repository, then click the **pencil icon (Edit this file)** at the top right. When done with a round, click **Commit changes...**, write a clear commit message, and commit directly to `main`.
- **Full browser editor (`github.dev`):** From your repository's main page, press the `.` (period) key on your keyboard to open VS Code right inside your browser. Commit your edits from the **Source Control** tab on the left sidebar.

### Track B: Local Track (Optional, VS Code + Git CLI)
For attendees who already have Git and VS Code installed on their laptop.

```bash
git clone https://github.com/your-github-username/your-github-username.github.io.git
cd your-github-username.github.io
code .
```

After each editing round, stage, commit, and push your changes:

```bash
git add index.html style.css
git commit -m "Describe what you changed"
git push origin main
```

---

## Step 3: Customize Your Portfolio (3 Required Rounds)

Press `Ctrl+F` (`Cmd+F` on Mac) inside `index.html` and search for `EDIT` to jump straight to each step.

### Four Quick Rules
1. Change **only the text between tags** (for example: `<h3>Your Project Title</h3>`).
2. Do not alter class names or attributes inside `< >` brackets (like `class="card"`), or the styling may break.
3. To **remove** an item, delete its entire block from its `START` comment to its matching `END` comment.
4. To **add** an item, copy a full `START` to `END` block, paste it below, and update the text.

### Workshop Editing Checklist
Complete all three required rounds so you finish with **at least 3 descriptive commits**:

- **Round 1 (Must do: Identity & Bio):** Update `EDIT 1`, `2`, `4`, `5`, and `6` in `index.html` (page title, initials, name, headline, quick facts card, and About Me).
  - *Commit #1 example:* `Add my name, department, quick facts, and bio`
- **Round 2 (Must do: Skills, Work & Contact):** Update `EDIT 8`, `9`, `14`, and `15` in `index.html` (skills, at least one featured project, contact links, and footer).
  - *Commit #2 example:* `Add my skills, featured project, and contact links`
- **Round 3 (Must do: Colors & Styling):** Open `style.css` and pick a ready-made color pair from **PART 1** (`Lake Hawassa`, `Coffee Ceremony`, `Green Highlands`, `Sunset`, `Night Lab`, `Classic Navy`, or `Medical Teal`), then update the matching `theme-color` line near the top of `index.html`.
  - *Commit #3 example:* `Update portfolio color theme to Green Highlands`
- **Round 4 (Bonus: Polish & Cleanup):** Customize `EDIT 3`, `7`, `10`, `11`, `12`, and `13` (status badge, focus areas, extra projects, volunteering, and timeline).
  - **Before sharing your link:** Delete any untouched sample blocks (such as placeholder projects, volunteering, or internships) so sample data does not stay on your live portfolio. If you delete a whole section, also remove its link from the top navigation bar.

---

## Step 4: Deploy Live with GitHub Pages

1. Open your repository's **Settings** tab and click **Pages** in the left sidebar.
2. Under **Build and deployment > Source**, choose **Deploy from a branch**.
3. Under **Branch**, select **`main`** and **`/ (root)`**, then click **Save**.
4. Wait 1 to 3 minutes and refresh the Pages settings screen until your live link appears:
   `https://your-github-username.github.io`
5. **Verify auto-updates:** Make one quick follow-up commit (such as adding another skill or updating your status badge), wait 1 to 2 minutes, and refresh your live URL (on both desktop and phone) to confirm the change appears.

---

## Optional: Add a Profile Photo

1. Prepare a square photo kept **under 200 KB** so your site loads quickly on slow connections.
2. Upload it to the root of your repository as `photo.jpg`.
3. In `index.html` (`EDIT 5`), replace:
   ```html
   <div class="avatar" aria-hidden="true">AK</div>
   ```
   with:
   ```html
   <img class="avatar" src="photo.jpg" alt="Photo of Your Name" />
   ```

---

## Quick Troubleshooting

- **My site shows a 404 page:** Check that your repository is **Public**, named exactly `your-github-username.github.io`, and contains `index.html` (all lowercase) in the root folder.
- **My recent edit isn't showing up:** Wait 2 to 3 minutes for GitHub Pages to rebuild (check the green checkmark under the **Actions** tab), then do a hard refresh (`Ctrl+Shift+R` or open in a Private window).
- **The page layout looks broken:** Check your last commit in GitHub's **Commits** history to see if a `<` or `>` tag or `class="..."` attribute was accidentally deleted.

---

## Privacy Reminder

Your portfolio is public on the internet. Share professional information: your department, projects, skills, LinkedIn, GitHub, and email. **Never publish:**
- Your personal phone number
- Your dormitory, room number, or home address
- Your student ID or national ID number

*(If you add a Telegram link, first go to **Telegram > Settings > Privacy and Security > Phone Number** and set it to **Nobody**.)*

---

## Community Guidelines & License

- All workshop sessions and repositories follow the [PCIC Code of Conduct](https://github.com/PCICC/.github/blob/main/CODE_OF_CONDUCT.md).
- Released under the [MIT License](LICENSE). Feel free to customize, reuse, and share.