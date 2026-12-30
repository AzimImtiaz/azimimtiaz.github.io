# azimimtiaz.github.io

Source of my portfolio website: **[azimimtiaz.github.io](https://azimimtiaz.github.io)**

The page is plain HTML, CSS and JavaScript, with no build step. `assets/main.js` reads the YAML files in `content/` and draws the page from them.

| To change | Edit |
|---|---|
| Name, title and main links | `content/hero.yaml` |
| Summary and focus areas | `content/profiles.yaml` |
| Projects | `content/projects.yaml`, pictures in `assets/projects/` |
| Coursework, research | `content/coursework.yaml`, `content/research.yaml` |
| Skills, languages | `content/skills.yaml`, `content/languages.yaml` |
| Education, experience | `content/education.yaml`, `content/experience.yaml` |
| Organizations | `content/organization.yaml` |
| Contact details | `content/contact.yaml` |
| Colours and layout | `assets/main.css` |

## Preview on your computer

The page loads its content over HTTP, so opening `index.html` directly does not work.

```bash
npx http-server
```

Then open the address it prints.


