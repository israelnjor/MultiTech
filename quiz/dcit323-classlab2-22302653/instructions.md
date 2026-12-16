# DCIT323 Week 6: HTML Mini Assessment (in class)

|      |                                                                                         |
| ---- | --------------------------------------------------------------------------------------- |
| Time | 20 minutes, in class                                                                    |
| Due  | Today, 9:15am. Pushes up to 5 minutes late lose 2 marks; after that they do not count. |
| Work | Individual                                                                              |

You turn the plain text below into one accessible HTML page, `index.html`: a sign-up page for a DCIT Tech Club workshop. All the words are given, so you only write the markup. There is no CSS and no JavaScript. You build the page in four steps, with a commit and a screenshot after each one, and finish with a handwritten reflection.

## The rules

- Work alone. You may use the Week 6 slides. Do not use AI tools.
- Use exactly the words, file names, `id`s and `name`s given here: the page is marked against them.
- No `<style>`, `style="..."`, `<script>` or `onclick`.
- Commit at the end of every step: at least five commits in all. Push before 9:20am: whatever is on GitHub then is what gets marked.

## Setup

Accept the assignment on LabClassroom, clone your repository and open it in VS Code. It contains `images/workshop.svg`, `README.md` and this file. Create `index.html` at the root, next to `images/`. In VS Code, typing `!` then Tab writes the skeleton for you; check it against Step 1.

**Screenshots.** At the end of Steps 1 to 4, open `index.html` in your browser (refresh it after saving), press **Win+Shift+S** (on a Mac, **Cmd+Ctrl+Shift+4**) and select the browser window. Then click at the end of that step's line under `## Screenshots` in `README.md` and press **Ctrl+V** (**Cmd+V**): VS Code saves the image in your repository and writes the link for you. Commit the image with that step.

## Step 1: The skeleton and the header

`<!DOCTYPE html>`, `<html lang="en">`, and in `head`: `<meta charset="utf-8">`, the viewport `meta`, and this exact title: `Web Accessibility Workshop | DCIT Tech Club`.

In `body`, a `header` with the text `DCIT Tech Club` (not a heading), then a `nav` with `aria-label="Main"` and a list of three links, in this order:

| Link text   | Goes to       |
| ----------- | ------------- |
| Schedule    | `#schedule` |
| How to join | `#join`     |
| Register    | `#register` |

Then one `main`. Its first heading is the `h1` `Web Accessibility Workshop`, followed by this paragraph:

> The DCIT Tech Club invites all level 300 students to a free, hands-on workshop on building websites that everyone can use. Bring your laptop.

Screenshot, then commit.

## Step 2: The image, the schedule and the steps

In `main`, after the paragraph: the image `images/workshop.svg`, with `width="600"`, `height="400"` and alt text that describes what it shows: three students working on laptops at one table.

Then two `section`s, each starting with an `h2`. Headings go in order: the one `h1`, then the `h2`s. Do not skip a level.

**Section with `id="schedule"`, heading `Schedule`.** A table with the caption `Workshop schedule, Saturday 9 January 2027`. The header row has three header cells with `scope="col"`: `Time`, `Session`, `Room`. Then one row per session below; in each, the time is a header cell with `scope="row"`.

- At 9:00, Welcome and introductions, in Room 010.
- At 9:30, Semantic HTML in practice, in Lab 2.
- At 11:00, Testing with a screen reader, in Lab 2.

**Section with `id="join"`, heading `How to join`.** These steps, in order, as a list where the order matters:

1. Fill in the registration form.
2. Check your email for a confirmation.
3. Bring your laptop and student ID on the day.

Then this sentence, where `the WCAG overview` is a link to `https://www.w3.org/WAI/standards-guidelines/wcag/` that opens in a new tab safely:

> Read the WCAG overview before the workshop.

Screenshot, then commit.

## Step 3: The form

**Section with `id="register"`, heading `Register`.** A `form` with `action="#"` and `method="post"`, with these fields. Every field has a visible `label` linked to it with `for` and `id`.

| Label      | Field                                                               | `id` and `name`                                                                      | Rules                                                                                                                                      |
| ---------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Full name  | text                                                                | `fullname`                                                                             | Required                                                                                                                                   |
| Email      | email                                                               | `email`                                                                                | Required                                                                                                                                   |
| Student ID | text                                                                | `studentid`                                                                            | Required. Exactly 8 digits: `pattern="[0-9]{8}"`, with a `title` that explains it, such as `8 digits, for example 10987654`          |
| Track      | three radio buttons in a `fieldset` with the `legend` `Track` | `name="track"`; `id`s `track-beginner`, `track-intermediate`, `track-advanced` | Values `beginner`, `intermediate`, `advanced`, labelled `Beginner`, `Intermediate`, `Advanced`. `required` on the first one. |

The form ends with a submit button with the text `Register`.

Screenshot, then commit.

## Step 4: The speakers and the footer

**Section with `id="speakers"`, heading `Speakers`,** after the register section. Each speaker's name is a term, and their talk is its description:

- Ama Owusu: Forms that everyone can fill in.
- Kwame Boateng: What a screen reader hears on your page.

After `main`, a `footer` with `© 2027 DCIT Tech Club`.

Screenshot, then commit.

## Step 5: Reflection (handwritten)

On paper, answer these two questions in one or two sentences each. Write your name, student ID and the date at the top. Photograph the page, save it in your repository as `reflection/page1.jpg` (or `.png`), and link it from `README.md`.

1. Why is the schedule a table and the steps an ordered list, rather than paragraphs?
2. Write the alt text you gave the image, and say why you chose those words.

Pages that are typed instead of handwritten, or that are not about your own work, get no marks.

## Submission

Fill in your name and student ID in `README.md`, check that your four screenshots and your reflection show in it, commit and push before 9:15am. Your last push before the deadline is marked; a push up to 10 minutes late loses 2 marks, and pushes after that do not count.
