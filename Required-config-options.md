Ensure that `CONFIG_HORIZON=y` and `CONFIG_TRANSPARENT_HUGEPAGE=n`. It's easiest to generate the config from `horizon.config`, e.g.:

```
make olddefconfig horizon.config
```

`CONFIG_DEBUG_INFO_BTF` seems to break compile sometimes (at least, when building on Fedora), so probably easiest to just disable it.