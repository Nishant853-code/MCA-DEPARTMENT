# Department of MCA — OUTR Bhubaneswar

A simple, dynamic department webpage built for the **Department of Master of Computer Applications (MCA)** at **Odisha University of Technology and Research (OUTR), Bhubaneswar**.

## Features
- **Live Scrolling Notices:** Continuously moving notice ticker that pauses on hover.
- **Dynamic Data Loading:** Fetches notices, faculty details, and branch advisors from `data.json`.
- **User & Admin Portal Login:** Top-right login popup where students can log in and admins can publish new notices live to the notice bar.
- **Course Overview & Enquiry:** Displays MCA programme highlights, contact information (`outr.ac.in`), and a student enquiry form.

## Project Files
- `index.html` — Main webpage structure
- `style.css` — Styling, layout, and scrolling ticker animation
- `script.js` — JSON fetching, card rendering, and login logic
- `data.json` — Department notices, faculty, and advisor records
- `outr-logo.png` — University logo

## Demo Login Credentials
- **User Login:** `student` / `1234`
- **Admin Login:** `admin` / `admin123`

## How to Run Locally
Open the folder in VS Code and run `index.html` using the **Live Server** extension (required for `fetch("data.json")` to load locally).
