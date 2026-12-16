# Contributing

Thank you for helping improve this documentation.

## Reporting a problem

Open an **Issue** and describe what is wrong or missing, and on which page.

## Proposing a change

1. Fork the repository, or create a new branch if you have access:
   ```
   git checkout -b fix-vlan-table
   ```
2. Edit the Markdown files in the `docs/` folder.
3. Preview the site locally:
   ```
   python -m pip install -r requirements.txt
   mkdocs serve
   ```
4. Check that the site builds without errors:
   ```
   mkdocs build --strict
   ```
5. Commit with a short, clear message, for example:
   ```
   git commit -m "Fix subnet for Guest VLAN"
   ```
6. Push the branch and open a **Pull Request** to `main`.

After the Pull Request is reviewed and merged, GitHub Actions publishes the updated site automatically.

## Writing guidelines

- One topic per page; new pages must be added to `nav` in `mkdocs.yml`.
- Put images in `docs/images/` and use lowercase names without spaces.
- Never add passwords, real IP addresses of sensitive systems or personal data.