# How to update the site

Refer to useful GitHub Pages documentation at [Testing your GitHub Pages site locally with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll) and [Adding content to your GitHub Pages site using Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-content-to-your-github-pages-site-using-jekyll)

Using VSCode to edit locally at ~/Documents/Personal Website/jpangburn.github.io.  Just go there and do "code ."  Pull any changes made on github directly (like dependabot security updates), then start editing the markdown files.  VSCode has a preview that can show the view of a page side-by-side with the markdown content.  Then push updates and github will shortly update the site.

Can also make small changes directly in github and commit there.  Next time opening VSCode it will show that the code is behind the repository in commits, just pull and edit.

## Version updates
Eventually the Github Pages version gets out of date and some dependencies need to be updated by the Dependabot, but it can't update because of the Github Pages version.  To update this, edit the Gemfile, and change the `github-pages` gem version to whatever the latest version is.  Then do `bundle update` at the command line to update for local testing.  Once the Gemfile is pushed back to Github, then the real site version is updated and Dependabot can update dependencies too.