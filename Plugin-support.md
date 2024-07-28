If a plugin you like is not available on www.luarocks.org, you can add support for it in several ways:

* As the plugin author, follow this guide https://github.com/nvim-neorocks/sample-luarocks-plugin
  * maybe your plugin is already on luarocks.org but uploaded by someone else. Contact that person.
  * Some approaches might make your plugin more easily usable by rocks.nvim, for instance [removing any mandatory usage of `setup()`](https://mrcjkb.dev/posts/2023-08-22-setup.html)
* As a plugin consumer, you can upload a plugin to luarocks.org even if you are not the author by follow the instructions at the [Neovim User Rock Repository (NURR)](https://github.com/nvim-neorocks/nurr)
* If you feel lazy and desperate, post it to the [tracking issue](https://github.com/nvim-neorocks/rocks.nvim/issues/111)  and hope someone picks it up


> [!TIP]
>
> Some PR examples:
>
> - [Plugin that already publishes release tags](https://github.com/rktjmp/hotpot.nvim/pull/135)
> - [Basic workflow that adds automated releases using release-please](https://github.com/natecraddock/telescope-zf-native.nvim/pull/19)
> - [A plugin that depends on a tree-sitter parser](https://github.com/MeanderingProgrammer/markdown.nvim/pull/78)
