# Interview questions

1. **Git:** a version control system that tracks changes to files, so you can see history, undo mistakes and work with others without overwriting each other.
2. **Push to GitHub:** `git add .`, `git commit -m "message"`, then `git push` (the first time: `git push -u origin main`).
3. **GitHub Pages:** free static site hosting from a GitHub repository. It serves HTML, CSS and JS files from a branch.
4. **Static vs dynamic:** a static site serves the same prebuilt files to everyone. A dynamic site builds pages on a server for each request, often using a database.
5. **Revert commits:** `git revert <hash>` adds a new commit that undoes an old one (safe for shared branches). `git reset` moves the branch back and rewrites history, so use it only on local work.
6. **Branching:** a separate line of development, so you can work on a feature without touching `main`, then merge it back.
7. **Pull request:** a request to merge one branch into another on GitHub. It lets others review the changes and discuss them before merging.
8. **Merge conflicts:** open the conflicted files, choose what to keep between the `<<<<<<<`, `=======` and `>>>>>>>` markers, remove the markers, then `git add` and commit.
9. **Free hosting:** GitHub Pages, Netlify, Vercel or Cloudflare Pages for static sites.
10. **Continuous deployment:** every change pushed to the main branch is built and published automatically. GitHub Pages does this for a static site.
