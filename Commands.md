## Commands 

The instructions below to install Ruby and set the PATH are specific to my personal set up.
To get Jekyll installed and the following commands to work ensure that you install Ruby(`brew install ruby`), set your PATH(`echo export 'PATH="/usr/bin/ruby:$PATH"' .. ~/dotfiles/zshrc`).

### Run local server
Building the site locally is fairly simple, just run the following: 

`bundle exec jekyll serve --incremental`

The incremental flag allows you to make changes without re-running the server.