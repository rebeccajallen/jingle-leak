# Operation Jingle Leak

**A teaching aid for introducing SQL to K-12 students.**

Operation Jingle Leak is a holiday-themed mystery game that teaches the basics of SQL, the language used to search databases. Santa's sleigh key has gone missing, and students act as detectives. They solve 8 clues by writing short queries against a small workshop database. In the story the database language is called **SQLelvish**. It's real, standard SQL with a friendlier name.

The activity is designed for students who have never written code. It takes about 25–40 minutes, and it runs in any modern web browser, with no accounts, logins or installs.

## Links

- **Game (share this link with students):** https://rebeccajallen.github.io/jingle-leak/
- **Intro slides (for the teacher to present):** https://rebeccajallen.github.io/jingle-leak/slides.html

## Using it in class

1. **Introduce the activity** with the slides. They set up the mystery, show what a database table looks like, introduce key SQL terms, and explain why SQL matters in cybersecurity, AI and web design.
2. **Share the game link.** Students type a detective name and press **Start the case**.
3. **Let students work through the clues.** Each clue gives a sample query, a fill-in-the-blank, a **Hint** button and a **Show me** button. On the last clue, students write a whole query on their own.
4. **Wrap up.** Students who finish see a "Certified SQLelvish Speaker" badge they can show you.

Model the first clue together if your group is brand new to typing code. Encourage students to try **Hint** before **Show me**.

### Slide controls

- **Right arrow / Space:** next slide
- **Left arrow:** previous slide
- **F:** full screen
- **N:** show or hide speaker notes

## What students learn

- What a database, table, row and column are
- Reading results like a data detective
- SQL keywords: `SELECT`, `FROM`, `WHERE`, `ORDER BY` (with `DESC`), `LIKE` with `%`, and `>`
- Choosing specific columns and combining `WHERE` with `ORDER BY`

## How it works

- The game runs **SQLite** in the browser using [sql.js](https://github.com/sql-js/sql.js). The database is built on the student's device each time the page loads, and queries never leave the student's computer.
- The game only accepts read-only questions (queries that start with `SELECT`), so students can't change or break the data.
- Progress is saved in the browser on each device, so students can close the page and pick up where they left off.
- Everything is in one file, `index.html`. The only outside downloads are the sql.js library (from a public CDN) and Google Fonts.

### SQLite notes for teachers

- `=` is case-sensitive: `'Vault'` is not the same as `'vault'`.
- `LIKE` ignores capitals for plain English letters.
- Times are stored as text in 24-hour `HH:MM` format, so they sort and compare correctly.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The game students play |
| `slides.html` | Intro slides for the teacher |
| `README.md` | This guide |

## A note on answers

The answer key is not published here, because students can see this repository. Teachers who would like the solution and teacher notes can contact the author.

---

Created by Dr. Rebecca J. Allen, Mount St. Joseph University.
