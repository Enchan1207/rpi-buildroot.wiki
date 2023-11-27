This page shows usage of rpi-buildroot.

## Basic usage

### 1. Prepare Buildroot configuration file

First, add Buildroot configuration file (`.config`) into your repository.

> [!Tip]
> rpi-buildroot provides shell script to help users edit this configuration. If you want to know how to use it, see section [Use buildroot.sh to edit configuration](#use-buildrootsh-to-edit-configuration) section.

### 2. Create GitHub Actions workflow

Next, create a workflow to invoke rpi-buildroot.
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

## Use `buildroot.sh` to edit configuration

rpi-buildroot provides `buildroot.sh`, shell script to help users edit this configuration.
This script prepares docker image `enchan1207/buildroot_base`, and makes management Buildroot configuration file easier. The image is based on ubuntu 20.04, and includes Buildroot 2023.08.1 (and required apt package). By using this, you can use Buildroot in a unified environment.

### 1. Install into your local environment

Clone rpi-buildroot and run `buildroot.sh`.

```sh
git clone https://github.com/Enchan1207/rpi-buildroot
cd rpi-buildroot
./buildroot.sh
```

> [!WARNING]
> `buildroot.sh` requires command `jq` and `docker`.

After installation, a shell in the Buildroot environment will boot.

```
Docker image enchan1207/buildroot_base not found. pulling...
Using default tag: latest
latest: Pulling from enchan1207/buildroot_base
(省略)
Directory dist will be mounted to /dist.
While invoke make, please use instead:
    make O=/dist
root@551cbdfa53bb:/buildroot#
```

There's nothing special to do, so exit with `^D`.

Finally, please pass the path to `buildroot.sh` in your local environment.

### 2. Invoke script at your project directory

Next, at your project directory, invoke `buildroot.sh` passing the path to configuration file as command-line arguments.

```sh
buildroot.sh raspberrypi.config
```

If you have no configuration file yet, exec `make O=/dist raspberrypi3_defconfig` (If your target is Raspberry Pi 3) at first.
Then, edit configuration using `make menuconfig` or `make nconfig`.

```sh
make O=/dist menuconfig
```

### 3. Update configuration file

After configuration, exit shell with `^D`. The container will be removed automatically, and modification will be reflected to local configuration file (specified at invokation).

Finally, commit configuration file and push.
