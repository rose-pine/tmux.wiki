## Installation location (see [issue #31](https://github.com/rose-pine/tmux/issues/31))

- The route for the plugin to install (at least in Linux / *nix machines) is the standard for all TPM-installed plugins: $HOME/.tmux/plugins/<name of plugin>. I can't change how TPM installs the plugin itself.

- Because of naming conventions in the `rose-pine org`, the theme plugin names have to be rose-pine/<name of program>, so the route that TPM has for this plugin WILL CAUSE CONFLICT if another plugin with the same naming scheme is installed (`<org-or-username> / tmux`)