`CONFIG_HORIZON` should be enabled by default. Please additionally ensure that `CONFIG_TRANSPARENT_HUGEPAGE=n` and `CONFIG_CHECKPOINT_RESTORE=y`. If all is well, you should not see any messages to this effect:

```
WARNING: unmet direct dependencies detected for MEM_SOFT_DIRTY
  Depends on [n]: CHECKPOINT_RESTORE [=n] && HAVE_ARCH_SOFT_DIRTY [=y] && PROC_FS [=y] && !TRANSPARENT_HUGEPAGE [=n]
  Selected by [y]:
  - HORIZON [=y] && ARM64 [=y] && FUTEX [=y]
```

`CONFIG_DEBUG_INFO_BTF` seems to break compile sometimes (at least, when building on Fedora), so probably easiest to just disable it.