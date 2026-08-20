# Set Global Git Hooks

- These steps apply these hooks to all local Git repositories. Reboot afterwards to ensure the changes are applied.

    > rm -rf ~/.git/hooks && mkdir -p ~/.git/hooks && git clone git@github.com:brycepelletier/githooks.git ~/.git/hooks && rm -rf ~/.git/hooks/.git && git config --global core.hooksPath ~/.git/hooks