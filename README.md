# COMP 484 – HW4: Creating Lists

**Live demo:** [https://brianfigueroa281.github.io/comp484-hw4/](https://brianfigueroa281.github.io/comp484-hw4/)

**Student:** Brian Figueroa
**Course:** COMP 484 – Web Engineering I, CSUN

## About

For this homework I worked on the sample COMP 484 site and looked for places where the content should be a list. Before, a lot of the content was just stacked `<p>` tags. I changed those parts into the list type that fits the meaning of the content best.

## What I changed

| # | Page | Before | After | Why |
|---|------|--------|-------|-----|
| 1 | All pages | Nav links were each in their own `<p>` | Unordered list `<ul>` | The links are a group of items, and the order doesn't really matter. |
| 2 | `index.html` | HTML timeline dates were separate paragraphs | Ordered list `<ol>` | A timeline goes in order by year, so the order matters. |
| 3 | `syntax.html` | The three doctypes and their examples were paragraphs | Description list `<dl>` | Each doctype is a name with an example that goes with it. |
| 4 | `reference.html` | HTML terms and their meanings were paragraphs | Description list `<dl>` with `<dt>` and `<dd>` | It's a list of terms and definitions, which is what `<dl>` is made for. |

## Pages

- `index.html` – Introduction to HTML
- `syntax.html` – HTML syntax
- `links.html` – Creating links
- `reference.html` – HTML reference
- `next.html` – Next steps
- `structure.html` – HTML structure

## Files

```
comp484-hw4/
├── index.html
├── syntax.html
├── links.html
├── reference.html
├── next.html
├── structure.html
├── css/
│   └── styles.css
├── images/
│   ├── tags.png
│   └── W3C_Icon.png
└── lab_instructions.txt
```

## How to run it

Click the live demo link above, or download the repo and open `index.html` in any browser. No install needed, it's just HTML and CSS.

## What I learned

- Use `<ul>` when the items are a group but the order doesn't matter.
- Use `<ol>` when the order matters, like steps or a timeline.
- Use `<dl>` for terms and their descriptions.
- Picking the right list makes the page easier to read for screen readers and search engines, not just easier to look at.
