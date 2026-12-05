# QPR2-A17-Staging

```bash
repo init -u https://github.com/QPR2-A17-Staging/android.git -b qpr2-a17 --depth=1
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```

## 4.x Kernel Requirements

- `BoardConfig.mk`:
  ```makefile
  $(call soong_config_set_bool,libion,legacy_impl,true)
  ```
- Kernel defconfig:
  ```
  CONFIG_PSI=y
  ```
- `product.prop`:
  ```
  ro.bpf.kver_override=5.15.0
  ```
