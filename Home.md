rocks.nvim is a Neovim plugin manager inspired by Cargo that handles the installation of dependencies for you! 

It lets you replace this lazy.nvim example

```lua
{
  'foo/bar.nvim',
  dependencies = {
    'nvim-lua/plenary.nvim',
    'MunifTanjim/nui.nvim',
  },
  build = "make install" -- Post-install build step of the main plugin
}
```

with `:Rocks install bar.nvim`.

This has the advantage that if bar.nvim changes its dependencies or build instructions in future releases, you don't have to update your configuration anymore.

rocks.nvim relies on the Lua package manager luarocks. So instead of listing them in the README, plugin dependencies must be specified on luarocks.org. The benefit is it has to be done only once instead of "number of users" and can vary depending on versions.

Since version 11, lazy.nvim has some basic luarocks support (which is awesome 🚀🌒). However, it still prefers its own specification, treating luarocks packages as separate entities.

rocks.nvim goes all in. Luarocks packages are first-class citizens.

Because we follow the UNIX philosophy, some popular features of Neovim plugin managers are not baked in, but available via extensions:

- Safe plugin configuration is achieved https://github.com/nvim-neorocks/rocks-config.nvim
- A fallback for plugins not on luarocks (yet) is https://github.com/nvim-neorocks/rocks-git.nvim that allows you to fetch the plugin from git directly
- Lazy-loading can be set up via https://github.com/nvim-neorocks/rocks-lazy.nvim

... and much more.
See the [rocks-nvim GitHub topic](https://github.com/topics/rocks-nvim).

Keep in mind: Since we are pioneering a new approach to plugin management, the road may still be rocky at times. Bear with us 😄