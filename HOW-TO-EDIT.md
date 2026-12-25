# How to edit your website

You can do everything in the browser, on github.com, on a laptop or phone. Open a file, press the pencil icon, change the text, then press **Commit changes**. The site updates in a minute or two.

| To change | Open |
|---|---|
| Headline, intro, email, links, photo | `_data/profile.yml` |
| A project | `_projects/` |
| Jobs | `_data/experience.yml` |
| Certificates and education | `_data/credentials.yml` |
| Big numbers | `_data/numbers.yml` |
| Skills | `_data/skills.yml` |
| The two phones at the top of the home page | `_data/hero.yml` |
| Resume | upload a new `Jeswin_Joy_Resume.pdf` to `assets/`, same name |

## Add a project

1. Open `_templates/new-project.md` and copy everything in it.
2. Go to the `_projects` folder. Choose **Add file**, then **Create new file**.
3. Name it like `my-new-project.md`: small letters, dashes, no spaces. That name becomes the web address.
4. Paste, fill in your details and commit.

The home page adds the project and its own page by itself. `order` sets the position: 1 comes first and is shown largest. To hide a project, add a line `published: false` near the top.

## Three rules that prevent errors

- Keep the quote marks around text. If you need quote marks inside the text, use 'single' ones.
- Keep the spaces at the start of each line as they are.
- Resumes you upload are public. Leave out your phone number and anything private.

If you make a mistake, the site normally stays on the last good version and GitHub emails you that the build failed. Open the file, press **History**, and compare it with the previous version.

You can also ask Claude in this project: "Add my new project to my website."
