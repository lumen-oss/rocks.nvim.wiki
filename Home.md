rocks.nvim is a neovim plugin manager that handles the installation of dependencies for you ! 


Rocks.nvim lets you replace this lazy.nvim example with

```
{
  'foo/bar.nvim',
  dependencies = {
    'nvim-lua/plenary.nvim',
    'MunifTanjim/nui.nvim',
  },
  build = "make install" -- Post-install build step of the main plugin
}
```
with 
`:Rocks install bar.nvim`
with the advantage that if bar.nvim changes its dependencies in future releases: you dont have to update your configuration anymore.
Rocks.nvim relies on the Lua package manager www.luarocks.org so instead of listing those in the plugin README, the plugin dependencies must be specified on luarocks.org. The advantage is it has to be done only once instead of "number of users" and can vary depending on versions.

Some popular features of neovim plugin managers are not baked in rocks.nvim but available via extensions:

- plugin configuration is achieved https://github.com/nvim-neorocks/rocks-config.nvim
- a fallback for plugin not on luarocks (yet) is https://github.com/nvim-neorocks/rocks-git.nvim that allows you to fetch the plugin from git directly
- lazy-loading can be set up via https://github.com/nvim-neorocks/rocks-lazy.nvim