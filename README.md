# The Odin Project Learning & Test Notes

Personal playground for learning **HTML/CSS/JavaScript**, coming from **The Odin Project**.

## Git Basics
- **Commands related to a remote repository:**
    - `git clone git@github.com:USER-NAME/REPOSITORY-NAME.git`
    - `git push` or `git push origin [BRANCH]`
- **Commands related to the workflow:**
    - `git add .`
    - `git commit -m "A message describing what you have done to make this snapshot different"`
- **Commands related to status check or log history:**
    - `git status`
    - `git log`
- **Basic Syntax:** `program | action | destination`
    - `git add .` is read as `git | add | .`, where the period represents everything in the current directory
    - `git commit -m "message"` is read as `git | commit -m | "message"`
    - `git status` is read as `git | status | (no destination)`

---

## Test File Index

| # | File | Topic / Concept | Status | Source Link |
|---|---|---|---|---|
| 03 | [`tt_git-basics_hello-world.txt`](tt_git-basics_hello-world.txt) | Git Basics / Adding, commiting, checking status/log using git commands | Done | [Git Basics](https://www.theodinproject.com/lessons/foundations-git-basics)
| 02 | [`tt_hf01_tags.html`](tt_hf01_tags.html) | What is HTML? / Elements and Tags | Done | [HTML & CSS for Absolute Beginners: What is HTML?](https://www.youtube.com/watch?v=X4sClFRMJ00Done) |

---

## File Notes

### [`tt_hf01_tags.html`](tt_hf01_tags.html)
- You have to tell the browser what text is and do that by using HTML elements
- Example of HTML elements is a paragraph element (`<p>`)
- To make something an element you have to have an opening and closing tag (opening tag: `<p>` and closing tag: `</p>`)
- How it looks:
    - `<p>` TEXT `</p>`
- `<p>` is a predefined element
- It's very important to use the correct elements as it helps the browser to understand what it should be doing and build more accessible websites

### [`tt_hf02_work-text-01.html`](tt_hf02_work-text-01.html)
- If we want the browser to be put content on two different paragraphs then we have to specify that using `<p>` elements
- Heading Elements: Hierarchical elements that go from most (`<h1>`) to least (`<h6>`) important
- There's meaning behind headings and google/browsers priortize them
- There's no such thing as `<h7>`, `<p1>`, `<p2>` etc.

---

## The Odin Project File Code
- **top:** The Odin Project
- **fc:** Foundations Course
    - **hf:** HTML Foundations