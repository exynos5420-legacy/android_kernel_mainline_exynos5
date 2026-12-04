# android_kernel_mainline_exynos5

Patch series for the exynos5420-legacy mainline Android ports (SM-P900 v1awifi,
SM-T805 chagalllte). Only our commits are kept here, as `git format-patch`
output, to avoid mirroring the full kernel tree.

- Upstream: https://gitlab.com/exynos5-mainline/linux
- Branch: `exynos5/6.18.63`
- Base commit: `8dd63a021432dde988dcad171c7b1c2a6ca4b037`
  ("ARM: dts: Add touchbuttons and fix eMMC boot")

## Apply

```sh
git clone -b exynos5/6.18.63 https://gitlab.com/exynos5-mainline/linux.git exynos5-mainline
cd exynos5-mainline
git checkout -b lineage-24.0 8dd63a021432dde988dcad171c7b1c2a6ca4b037
git am /path/to/android_kernel_mainline_exynos5/patches/*.patch
```

## Regenerate

```sh
git format-patch --no-signature -o patches/ 8dd63a021432dde988dcad171c7b1c2a6ca4b037..HEAD
```
