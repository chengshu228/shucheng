[简体中文](https://github.com/chengshu228/shucheng/blob/master/README.md)　|　[**English**](https://github.com/chengshu228/shucheng/blob/master/README.en.md)

# Academic Pages · Jekyll portfolio template

This copy of [Academic Pages](https://github.com/academicpages/academicpages.github.io) shows how to maintain a biography, publications, courses and posts separately.

**Shu Cheng’s current portfolio** · [Live site](https://chengshu228.github.io/en/) · [Current source](https://github.com/chengshu228/chengshu228.github.io/blob/main/README.en.md)

| What to change | Where to start |
| --- | --- |
| Site metadata, author and navigation | [Configuration](_config.yml) · [Data](_data/) |
| Homepage and standalone pages | [Homepage](_pages/about.md) · [Pages](_pages/) |
| Papers, teaching and posts | [Publications](_publications/) · [Teaching](_teaching/) · [Posts](_posts/) |
| Preview and reuse | [Ruby dependencies](Gemfile) · [License](LICENSE) |

## Original template guide

![pages-build-deployment](https://github.com/academicpages/academicpages.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)

Academic Pages is a Github Pages template for academic websites.

## Getting started

1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Click the "Use this template" button in the top right.
1. On the "New repository" page, enter your repository name as "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and add your content.
1. Upload any files (like PDFs, .zip files, etc.) to the `files/` directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section
1. (Optional) Use the Jupyter notebooks or python scripts in the `markdown_generator` folder to generate markdown files for publications and talks from a TSV file.

See more info at https://academicpages.github.io/

## Running Locally

Preview your changes locally before pushing to GitHub.

1. Clone the repository and make updates as detailed above.
1. Make sure you have ruby-dev, bundler, and nodejs installed: `sudo apt install ruby-dev ruby-bundler nodejs`
1. Run `bundle install` to install ruby dependencies. If you get errors, delete Gemfile.lock and try again.
1. Run `jekyll serve -l -H localhost` to generate the HTML and serve it from `localhost:4000` the local server will automatically rebuild and refresh the pages on change.

## Maintenance

Bug reports and feature requests to the template  should be [submitted via GitHub](https://github.com/academicpages/academicpages.github.io/issues/new/choose). For questions concerning how to style the template, please feel free to start a [new discussion on GitHub](https://github.com/academicpages/academicpages.github.io/discussions).

This repository was forked (then detached) by [Stuart Geiger](https://github.com/staeiou) from the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/), which is © 2016 Michael Rose and released under the MIT License (see [LICENSE](LICENSE)). It is currently being maintained by [Robert Zupko](https://github.com/rjzupkoii) and additional maintainers would be welcomed.

## Bugfixes and enhancements

If you have bugfixes and enhancements that you would like to submit as a pull request, you will need to [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) this repository as opposed to using it as a template. This will also allow you to [synchronize your copy](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) of template to your fork as well.

Customized templates can conflict with upstream changes. Back up your YAML configuration and Markdown pages, review the diff and apply the relevant fixes manually if necessary.
