If a plugin you like is not available on www.luarocks.org, you can add support for it in several ways:

* As the plugin author, follow this guide https://github.com/nvim-neorocks/sample-luarocks-plugin
  Some approaches might make your plugin more easily usable by rocks.nvim, for instance removing any mandatory usage of `setup()` (see https://mrcjkb.dev/posts/2023-01-10-luarocks-tag-release.html)
* As a plugin consumer, follow instructions at https://github.com/nvim-neorocks/nurr
* If you feel lazy and desperate, post it https://github.com/nvim-neorocks/rocks.nvim/issues/111 and hope for someone to pick it up