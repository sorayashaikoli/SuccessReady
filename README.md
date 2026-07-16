# SuccessReady

A free, organized website that teaches high schoolers the professional
skills they need before entering the workforce for the first time, the
kind of things school doesn't always cover, but internships and career
programs do. Built by a high schooler, for other high schoolers.

## My Mission

I'm a junior in high school. After completing internships and programs that
taught me these skills, I realized how much of an advantage they gave me,
and that not every student has access to the same programs. SuccessReady
exists because these are crucial skills worth learning early and keeping
for the future, and it's built to be one place where any high schooler can
find everything they need, faster than piecing it together alone.

## What's covered

1. **Dress Code**: business professional, business casual, and casual, what each includes and how to tell which one a company expects.
2. **Interview Skills**: how to prepare before an interview, researching the company, dressing appropriately, and presenting yourself with confidence.
3. **Excel Basics**: core spreadsheet concepts, common functions, and a full keyboard shortcut reference with a printable cheat sheet.
4. **Professional Communication**: how to write and speak professionally, with side-by-side examples of casual vs. professional phrasing.
5. **Teamwork & Leadership**: how to collaborate on a team and how to lead one, with an emphasis on making sure everyone is heard.
6. **Personal Finance**: credit vs. debit cards, how loans and interest work, how savings accounts earn interest, and how taxes affect a paycheck.

## Tech

A static, dependency-free website: plain HTML, CSS, and a small amount of
vanilla JavaScript for the mobile navigation menu. No build step required.

```
index.html              Home page
dress-code.html          Topic 1
interview-skills.html    Topic 2
excel-basics.html        Topic 3
excel-cheatsheet.html    Printable Excel shortcuts reference
communication.html       Topic 4
teamwork.html             Topic 5
personal-finance.html    Topic 6
css/style.css            Shared styles
js/main.js               Mobile nav toggle + active link highlighting
```

## Running locally

No build tools needed. Just open `index.html` in a browser, or serve the
folder with any static file server, e.g.:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
