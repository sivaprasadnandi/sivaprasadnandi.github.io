# BCS Fellowship Site

Static profile website for Siva Prasad Nandi built from the attached `portfolio_1.html` content.

## Files

- `index.html` - the website

## Local preview

From this folder, run:

```bash
python3 -m http.server 8000
```

Then open:

`http://localhost:8000`

## Hosting options

### GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html`.
3. In repository settings, enable GitHub Pages from the main branch.
4. Your site will be published automatically.

### Netlify

1. Create a new site in Netlify.
2. Drag and drop this folder, or connect the repository.
3. No build command is needed.
4. Publish directory: `.`

### Vercel

1. Import the repository into Vercel.
2. Framework preset: `Other`
3. No build command is needed.
4. Output directory can be left empty.

## Notes

- The source attachment contained embedded award media and certificate payloads. This hosted version keeps the award details but removes the very large embedded binary content for a cleaner static deployment.
- The email used in this version is `sivaprasad.nandi@ieee.org`.
- You can later add a real profile photo by replacing the `SN` portrait area in `index.html`.
