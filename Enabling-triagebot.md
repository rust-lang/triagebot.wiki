Welcome to the triagebot wiki!

This documents the usage of the @rustbot bot on the rust-lang repositories.

The various pages on this wiki document the commands that the bot supports.

To enable triagebot on a particular repository (currently in the rust-lang organization), add a `triagebot.toml` file to the repository root. It should have a section per "feature". Please see the pages on the right for how to enable each feature and the options supported; if docs are missing please let us know by filing an issue.

Once you've done this please ping @simulacrum on #t-infra in the Rust zulip to enable the relevant permissions for the automation on that repository.