# Henry Tyler's personal website

Explain changes in plain English and give exact clicks.
This file is in a public repository. Put nothing private in it.

## Purpose
A LinkedIn replacement for a high school student in Las Vegas interested in economics and finance.
Readers: professors (research roles), then admissions officers and business contacts. About 30 seconds, often on a phone.

## Chosen design
- Home: "Skyline" layout. Night Las Vegas Strip photo (Julian Paefgen, Unsplash, credit it), name in the sky
  passing behind the High Roller and Eiffel Tower, small page links top right, headshot overlapping the photo's lower edge.
  On phones the name sits below the photo. Mock-up: home-options/mockups.html?layout=a&font=3&color=gold
- Colors: dark navy main (#0a1022), gold accent (#f2b84b). Long text near-black on white.
- Fonts: Syne headings, Manrope text. Self-host them.
- Show the school name on the site: Bishop Gorman High School.

Avoid: gradients, glows, glass, purple UI, centered hero with two buttons, rows of identical rounded icon cards,
emojis, pill badges, skill bars, stat counters, "Hi, I'm Henry", typing effects, scroll fade-ins, Inter.
Motion: small hover and focus effects only.

## Writing rules
- Never invent facts, numbers, quotes, awards or results. Ask.
- Plain student voice. No "passionate about", "driven", "leveraging", "thrilled to announce". No em dashes.
- Leave out target colleges, career goals, competitions not yet taken, unconfirmed roles.
- Don't write Henry's posts for him.
- Placeholders are short: "Photo here", "Details about this here".

## Pages
Home (name, one line, short bio, photo; featured: DECA/FBLA chapters, AI assistants; latest 2-3 updates; resume and contact links).
Experience (Leadership, Research, Competitions and Awards, Activities, Skills; hide empty ones; resume PDF button).
Updates (newest first; filter News and Writing; Writing posts get their own page; no comments, likes or view counts).
Contact (mailto link with copy button, one line about research opportunities, no form). Plus a 404 page.

## Technical
Astro, posts as Markdown (title, date, label, summary, draft), experience in one data file, few dependencies,
no database, login or tracking. GitHub Pages, auto deploy on push, site URL in one setting.
`materials/` and `drafts/` are gitignored. Never publish the original resume. Strip photo location data.
Get Henry's approval before anything becomes public.

## "new post"
When Henry says "new post" and pastes text: fix only typos, ask which label if unclear, create the file,
show a preview, publish only after he says yes.
