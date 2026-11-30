# forestry-applications [![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE) [![img](https://img.shields.io/badge/Lifecycle-Stable-97ca00)](https://github.com/bcgov/repomountie/blob/master/doc/lifecycle-badges.md)

Website for user documentation and marketing of the common services built by the Common Service Showcase Team.

## GitHub Pages

This site uses [GitHub Pages](https://pages.github.com) and Jekyll. Site changes are made through Pull Requests and reviewed locally before merge.

## Content

The site is built from Markdown and Jekyll layouts. There is no application framework, package build, or custom JavaScript. Update a Markdown file in `collections/` and submit a Pull Request.
Applications use the shared site layout by default; their front matter can select a different layout when needed. Other pages select a layout in their front matter.

### Collections

The site uses multiple pages, some of which are built from collections.
See the `collections` key in the config.yaml

[/collections](./collections) is the directory that collections go in.

Add or update product pages in [collections/_applications](./collections/_applications). Give each page a `title` and a short `description` in its front matter. The product menu and directory update automatically.

### Publishing

GitHub Pages understands Jekyll and will build and deploy sites automatically, do **not** check in the *_site* directory.

## <span style="color:red">**For NON-TECHIES -- You can update via the github code repository GUI (IF YOU HAVE PRIVILEGES), and/or you can follow the steps below:
test out your markdown with this dandy tool <red> - [https://markdown-it.github.io/](https://markdown-it.github.io/)** </span>


1. Fork the [Common Service Showcase repository](https://github.com/bcgov/forestry-digital-services)
1. Checkout gh-pages branch
1. Create branch from gh-pages
1. Add new collections (services), or other content
1. Build with Jekyll
1. Review your changes
1. Commit and push your changes to your fork.
1. Make a [Pull Request](https://github.com/bcgov/forestry-digital-services/pulls) in Common Service Showcase repository.
1. Ask for a review and approval of changes.

## Build with Jekyll

1. Install Ruby and Bundler using a version supported by GitHub Pages.

1. Install [Jekyll](https://jekyllrb.com) and bundler gems.
Open a console window with directory at root of this repo and run:

```sh
gem install bundler
bundle install
```

1. Build and serve site (locally)

```sh
bundle exec jekyll build
bundle exec jekyll serve
```

1. Go to site: <http://localhost:4000/forestry-digital-services/>
