# Zero to Live: 1-Page Portfolio Cheat Sheet
**Peak Craft Informatics Community (PCIC) | Hawassa University Institute of Technology**  
Starter Template: `github.com/PCICC/portfolio-starter` | Live Demo: `pcicc.github.io/portfolio-starter`

---

## 1. Five GitHub Terms in Plain English
* **Repository (Repo):** A project folder stored on GitHub. Your site lives in a repo named `your-username.github.io`.
* **Template:** A ready-made starter folder you copy into your own account using the green **Use this template** button.
* **Commit:** A saved checkpoint of your edits, paired with a short message describing what you changed.
* **Branch (`main`):** The active version of your files that GitHub Pages reads to publish your website.
* **GitHub Pages:** GitHub's free hosting service that turns your `index.html` and `style.css` into a live public URL.

---

## 2. Launch First (So Your Site Builds While You Edit)
1. Open `github.com/PCICC/portfolio-starter`, click **Use this template -> Create a new repository**.
2. Name it **`your-username.github.io`** (exact lowercase GitHub username), set visibility to **Public**, and click **Create repository**.
3. Go to **Settings -> Pages -> Build and deployment -> Source: Deploy from a branch**.
4. Select **`main`** and **`/ (root)`**, then click **Save**. Your live URL will appear in 1 to 3 minutes at `https://your-username.github.io`.

> **Working in pairs on one device?** Partner A logs in normally. At the halfway swap, Partner B opens a **Private / Incognito browser window**, logs into their own GitHub account, and repeats the steps so both partners finish with their own website.

---

## 3. Four Safe Editing Rules (`index.html`)
1. Change **only the text between tags**: `<h3>Your Project Title</h3>`.
2. Never edit words inside `< >` brackets (such as `class="card"`), or the layout will break.
3. To **remove** a section or card, delete everything from its `START` comment to its matching `END` comment.
4. To **add** another card or skill, copy a complete `START` to `END` block, paste it below, and change the text.

*Tip: Press `Ctrl+F` (`Cmd+F` on Mac) and search `EDIT` to jump straight to each marker.*

---

## 4. Your 3 Required Commit Rounds
| Round | What to Edit | Example Commit Message |
| :--- | :--- | :--- |
| **Round 1 (Must do)** | `index.html`: `EDIT 1, 2, 4, 5, 6` (title, initials, name, headline, quick facts, bio) | `Add my name, department, and bio` |
| **Round 2 (Must do)** | `index.html`: `EDIT 8, 9, 14, 15` (skills, at least 1 featured project, contact links, footer) | `Add my skills, project, and contact links` |
| **Round 3 (Must do)** | `style.css` **PART 1** (pick a color theme) + update `theme-color` near top of `index.html` | `Change portfolio theme to Green Highlands` |
| **Round 4 (Bonus)** | `EDIT 3, 7, 10, 11, 12, 13` (badge, focus areas, extra work, volunteering, timeline) + **delete unused sample blocks** | `Add volunteering section and remove sample cards` |

*Built-in color themes in `style.css` PART 1: Lake Hawassa, Coffee Ceremony, Green Highlands, Sunset, Night Lab, Classic Navy, Medical Teal.*

---

## 5. Saving Changes: Two Tracks
* **Track A: Browser Track (Default, Zero Install)**
  * **Quick Edit:** Open a file on GitHub -> click the **pencil icon** -> edit -> click **Commit changes...** -> write a clear message -> commit to `main`.
  * **Full Editor (`github.dev`):** Press the `.` (period) key on your repo page to open VS Code in the browser. Commit from the **Source Control** icon on the left sidebar.
* **Track B: Local Track (Optional, VS Code + Git CLI)**
  ```bash
  git clone [https://github.com/your-username/your-username.github.io.git](https://github.com/your-username/your-username.github.io.git)
  cd your-username.github.io
  # After each editing round:
  git status
  git add index.html style.css
  git commit -m "Describe what changed"
  git push origin main
  ```

---

## 6. Quick Troubleshooting & Privacy Check
* **Site shows 404:** Confirm the repo is **Public**, named `your-username.github.io` (exact match), and has `index.html` in the root folder.
* **New commit is not showing live:** Wait 1 to 3 minutes, check for a green checkmark under the **Actions** tab, then hard refresh (`Ctrl+Shift+R`) or check on your phone.
* **Layout looks broken:** Open **Commits**, inspect your last change, and check for a missing `<`, `>`, or `class="..."`.
* **Leftover sample text:** Delete untouched demo cards (Abebe Kebede examples) before sharing your URL. If you delete a whole section, remove its top menu link too.
* **Privacy Rule (Public Website):** Share only professional details (department, projects, email, LinkedIn, GitHub). **Never publish** your phone number, dorm/room number, home address, student ID, or national ID. If adding Telegram, first set **Telegram -> Settings -> Privacy -> Phone Number -> Nobody**.