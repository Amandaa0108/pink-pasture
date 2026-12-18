# Pink Pasture — Setup Guide 🐑🌷

An original pastel-pink pixel sheep farm theme for a GitHub personal profile or project repository.

## 1. Pick your template

- **Personal GitHub profile:** use `README.md`, already prepared with the name Amanda.
- **Ordinary project repository:** copy the content of `PROJECT-README.md` into your repository's root `README.md`.

The pink design belongs to the README and its images; it does not change GitHub's website-wide colors or menus.

## 2. Upload to GitHub (no coding required)

1. Extract the ZIP on your computer.
2. Sign in to GitHub and open the repository you want to decorate. If you're creating a personal profile, create a new public repository whose name matches your GitHub username exactly. Add a README if asked. A nonempty root README is required for a profile README.
3. Open your existing README.md, then click the pencil/edit icon. Alternatively, add a new file named README.md if it doesn't exist.
4. Open whichever template you chose above in a text editor, copy all its contents, and paste them into the README editor. Use GitHub's Preview tab to check the text, then choose Commit changes.
5. Return to the repository's root. Select **Add file → Upload files**. Drag the entire extracted `assets` folder (not merely the loose images) into the upload area, or upload the folder with GitHub Desktop. Commit your changes.
6. Check that the repository contains an `assets` folder with all images inside it, then return to the README to see the design.
7. Edit the sample links, skills and descriptions before sharing the repository publicly.

> If you cannot upload a folder directly, create `assets` in the repository by creating a file named `assets/.gitkeep`, then navigate into that folder and upload the PNG and GIF files there.

Your repository should contain:

```text
your-repository/
├── README.md
└── assets/
    ├── farm-banner.gif
    ├── farm-banner.png
    ├── sheep-divider.png
    ├── farm-footer.png
    └── badge-*.png
```

## 3. Customize the template

Open README.md and edit these parts:

| Find | Replace with |
| --- | --- |
| Amanda | Your name (or leave as-is!) |
| YOUR-USERNAME | Your GitHub username |
| YOUR-PROJECT / YOUR-SECOND-PROJECT | Actual repository names |
| YOUR-PROFILE | Your public LinkedIn profile slug, or remove the link |
| Bracketed example text | Your own interests, goals and projects |
| Example badges | Your own skills (see asset list below) |
| Checklist | Skills or project goals you want to complete |

### Available toolbox badges

Python, SQL, Excel, Research, Data, HTML, CSS, JavaScript and Git. To add one, copy an existing image line and change its filename and alt text. For example:

```html
<img src="./assets/badge-javascript.png" alt="JavaScript" />
```

The badges are decorative; only include skills that accurately describe you.

### Change the banner

The animated banner is stored locally, so it doesn't rely on an external stats service. To use the stationary version, change `farm-banner.gif` to `farm-banner.png` in the README.

### Colors

| Color | Hex |
| --- | --- |
| Berry outline | #82465D |
| Dusty rose | #A95A7C |
| Blossom | #E99AB4 |
| Petal pink | #FFC1D1 |
| Pastel pink | #FFD9E5 |
| Cream | #FFF9F4 |

You can edit text directly in Markdown, but the artwork colors are baked into the graphics. GitHub may show the rest of the README in its regular light or dark theme according to each visitor's settings.

## 4. Optional: upload using Git

Only use this if you're comfortable with Git. From your local repository, copy the chosen README as README.md and copy the entire assets folder into the same root. Then:

```bash
git add README.md assets/
git commit -m "Add Pink Pasture README theme"
git push
```

If you haven't cloned your repository, clone your actual repository URL first using Git or GitHub Desktop.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Images don't appear | Check that paths are exactly `./assets/...` and that files have been committed. Filenames are case-sensitive. |
| Profile README doesn't appear | Confirm the repository name matches your username, it is public, and README.md sits at its root and is nonempty. |
| GIF isn't moving | Use the static PNG if GIF playback is disabled by your device or browser. |
| Text still shows placeholders | Edit the README again and replace the example content. |

Official GitHub references:
- https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes

The original pixel artwork and README template may be adapted for your own repository.
