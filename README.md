# personal site

## Local preview

Requires Ruby 2.6 or newer and Bundler (use Bundler 2.4.22 with Ruby 2.6).

Install dependencies once from this directory:

```sh
gem install --user-install bundler -v 2.4.22 --no-document
bundle config set --local path vendor/bundle
bundle install
```

Start the preview:

```sh
bundle exec jekyll serve --host 127.0.0.1 --livereload
```

Open http://localhost:4000. Changes reload automatically. Press Ctrl+C to stop.
