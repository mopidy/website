# Mopidy website

This repo is the source for https://mopidy.com, hosted at GitHub Pages.

The documentation site, https://docs.mopidy.com, does not use this repo. It is
based on the `docs/` dir of the main Mopidy repo, and is hosted by [Read The
Docs](https://readthedocs.org/).


## Running locally

You need [mise](https://mise.jdx.dev/). It installs [Zola](https://www.getzola.org/),
which builds the site, and Tailwind CSS. To serve the site at
<http://127.0.0.1:1111/>, and rebuild it when files change:

```sh
mise trust
mise run serve
```

To build the site into `public/`, run `mise run build`.


## Blog posts

The blog posts are in `content/blog/`. Name the file after the publishing date
and the slug, for example `2026-04-25-mopidy-4.0.md`, and set `path` in the
front matter to `blog/YYYY/MM/DD/<slug>`, like the existing posts do.


## Deploying changes

To update https://mopidy.com, make changes to the source, commit, and push to
`git@github.com:mopidy/website.git`.

That's it.


## Extension registry

This extension registry is a community effort, and will never be complete
without your help.

To add or update an extension, use the existing extension definitions in the
`content/ext/` directory for inspiration. Submit your update as a pull request on
this repo.

The source files for the Mopidy extension registry can be found in the
`content/ext/` directory. Any related images are in the `static/media/ext/`
directory.

The "front matter" part of the extension definitions is a TOML data structure
between `+++` lines. All fields except `title` go in the `[extra]` table:

``` toml
### Required fields:

title = "mopidy-foo"            # Name of extension

[extra]
type = "backend"                # One of "backend"/"frontend"/"mixer"/"web"

### Optional fields:

logo = "/media/ext/foo.png"     # Logo, e.g. of the music service
images = ["/media/ext/foo.jpg"] # List of images of the extension in use
service = "FooBar"              # Name of the upstream service if any.

[extra.dev]                     # Development related fields
# Pick one of github/gitlab/codeberg as the source repo:
github = "mopidy/mopidy-foo"        # GitHub repo (github.com)
gitlab = "mopidy/mopidy-foo"        # or GitLab repo on gitlab.com,
                                    # or use the table form below for a
                                    # self-hosted GitLab instance
codeberg = "mopidy/mopidy-foo"      # or Codeberg repo (codeberg.org)
github_actions = true               # Whether using GitHub Actions; defaults
                                    # to a `ci.yml` workflow. GitHub-only.
                                    # For a different workflow filename, use
                                    # the table form below.
pep621 = true                       # Read Python support from pyproject.toml's
                                    # `requires-python` (PEP 621) instead of
                                    # PyPI Trove classifiers. GitHub-only.
circleci = true                     # Whether using CircleCI. GitHub-only.
travisci = false                    # Whether using Travis CI. GitHub-only.
codecov = true                      # Whether using Codecov code coverage.
                                    # GitHub-only.
coveralls = false                   # Whether using Coveralls code coverage.
                                    # GitHub-only.

[extra.dev.gitlab]              # Self-hosted GitLab instance
instance = "https://gitlab.example.com"  # GitLab instance URL
repo = "group/mopidy-foo"                # Path within the instance

[extra.dev.github_actions]      # GitHub Actions with another workflow
workflow = "tests.yml"              # Workflow filename

[extra.dist]                    # Distribution related fields:
pypi = "mopidy-foo"                 # PyPI package name
apt-debian = "mopidy-foo"           # Debian/Ubuntu package name
apt-mopidy = "mopidy-foo"           # apt.mopidy.com package name
arch-aur = "mopidy-foo"             # Arch Linux AUR package name
fedora = "mopidy-foo"               # Fedora package name
rpmfusion = "free/mopidy-foo"       # RPM Fusion repo and package name

[extra.dist.homebrew]
tap = "mopidy/mopidy"               # Homebrew tap name
formula = "mopidy-foo"              # Homebrew formula name in above tap

[extra.oauth]                   # OAuth integration for services that require tokens:
endpoint = "https://example.com"    # Redirection endpoint to start OAuth flow
origin = "https://example.org"      # Origin of callback page at end of OAuth flow
                                    # Defaults to endpoint's origin if not set
note = "Extra markdown info..."     # Optional text adding more info

[extra.oauth.button]            # Styling for auth button
style = "background: ..."           # Inline CSS to apply to button.

[extra.oauth.button.logo]
url = "..."                         # URL to logo to use
style = "..."                       # Inline CSS to apply to logo.

[extra.oauth.config]            # One or more config sections to fill with data
section_name = ["config_field"]     # Config section name and field names
```

### OAuth authentication

The extension registry has support for integrating OAuth for service
integration. This works by opening a pop-up targeted at the configured
endpoint, during the flow we try polling with `postMessage` targeted at the
callback origin. Once the flow is complete, and your callback page loads it
should install an event listener that will reply to our polling. Once our code
has the data we close the pop-up for you.

``` javascript
const data = {
  auth_token: ...,
  state: ...,
  error: ...,
  error_description: ...,
};
window.addEventListener('message', event => {
  if (event.origin === 'https://mopidy.com') {
    event.source.postMessage(data, event.origin);
  }
});
```

Note that the field names in the data should be mapped to the expected config
field names. E.g. mapping `access_token` to `auth_token`. The `error` field is
an error code, and `error_description` a human friendly version of the same
error. `state` is there to pass back any initial state we might have sent to
the endpoint.
