If a plugin you like is not available on www.luarocks.org, you can add support for it in several ways:

* As the plugin author, follow this guide https://github.com/nvim-neorocks/sample-luarocks-plugin
  * maybe your plugin is already on luarocks.org but uploaded by someone else. Contact that person.
  * Some approaches might make your plugin more easily usable by rocks.nvim, for instance [removing any mandatory usage of `setup()`](https://mrcjkb.dev/posts/2023-01-10-luarocks-tag-release.html)
* As a plugin consumer, you can upload a plugin to luarocks.org even if you are not the author by follow the instructions at the [Neovim User Rock Repository (NURR)](https://github.com/nvim-neorocks/nurr)
* If you feel lazy and desperate, post it to the [tracking issue](https://github.com/nvim-neorocks/rocks.nvim/issues/111)  and hope someone picks it up