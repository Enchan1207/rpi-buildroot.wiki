This page shows about RootFS overlay.

## The ways to reach into built filesystem

Buildroot provides some ways to reach into built filesystem.
**Root filesystem overlays** (RootFS-overlay) is one of them. By using this, you can embed files or directories into filesystem.

rpi-buildroot supports RootFS-overlay. To use it, pass the path to root directory of RootFS-overlay as actions input `rootfs_overlay_dir`.

For example:

```yml
on: push

env:
    rootfs_overlay_dir: .github/workflows/buildroot_files/rfs

jobs:
  build_raspberrypi_image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: checkout this repository in rootfs overlay directory
        uses: actions/checkout@v4
        with:
          path: ${{ env.rootfs_overlay_dir }}/app

      - name: build Raspberry Pi image
        uses: Enchan1207/rpi-buildroot@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          config_file: raspberrypi.config
          output_path: sdcard.img
          rootfs_overlay_dir: ${{ env.rootfs_overlay_dir }}
```

In this workflow, the contents of repository will be embedded into `/app` directory of built filesystem.

An example application of this feature is embedding an SSH public key into an image. In details, see [OpenSSH](./OpenSSH).
