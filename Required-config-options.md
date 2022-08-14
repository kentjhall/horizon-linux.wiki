Set `CONFIG_HORIZON=y` and `CONFIG_TRANSPARENT_HUGEPAGE=n`.

`CONFIG_DEBUG_INFO_BTF` seems to break compile sometimes (at least, when building on Fedora), so probably easiest to just disable it.