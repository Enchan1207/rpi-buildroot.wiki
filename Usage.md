This page shows usage of rpi-buildroot.

## Basic usage

### 1. Prepare Buildroot configuration file

First, please add Buildroot configuration file (`.config`) into your repository.

> [!Tip]
> rpi-buildroot provides shell script to help users edit this configuration. If you want to know how to use it, see [LaunchScript](#edit-configuration-file-using-launchscript) section.

### 2. Create GitHub Actions workflow

Next, Create a workflow to invoke rpi-buildroot.
rpi-buildroot requires these inputs:

 - `github_token`: GitHub access token for gh CLI. There is cache removing process in its operation, so this input is needed. `${{ secrets.GITHUB_TOKEN }}` is sufficient in most cases.
 - `config_file`: Relative path to Buildroot config file from the target repository.

In summary, the most simple workflow is:

```yml
# .github/workflows/build.yml
name: build

on: workflow_dispatch

jobs:
  build_rpi_image:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: build Raspberry Pi image
        uses: Enchan1207/rpi-buildroot@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          config_file: .config

      - uses: actions/upload-artifact@v3
        with:
          name: raspberry pi image
          path: sdcard.img
```

### 3. Invoke workflow and extract artifact

Finally, commit and push workflow file and invoke action.

> [!WARNING]
> Workflow execution will tooks about 1~2 hours even if configuration is minimal for Raspberry Pi. Please be careful frequency of workflow invocation.

When the workflow completes, the built image `sdcard.img` will emit as an artifact. Burn image to microSD and boot Raspberry Pi using it, customized Linux will be launched.

## Edit configuration file using LaunchScript

This page shows about *LaunchScript*, custom shell script for edit Buildroot configuration.

