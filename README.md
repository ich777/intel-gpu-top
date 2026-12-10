# Unraid Intel-GPU-TOP plugin

This is the repository for the Intel-GPU-TOP plugin.

## What it does

- Installs `intel_gpu_top` (from Intel GPU Tools), which shows how busy your Intel GPU is: open the Unraid Terminal and type `intel_gpu_top`.
- Loads Unraid's own Intel graphics driver (`i915`) for your Intel GPU if it is not loaded yet, so `/dev/dri` is there without editing the `go` file.
- Lets the GPU Statistics plugin show Intel GPU use on the Dashboard.

## What it does not do

The plugin contains no GPU drivers. Whether a given Intel GPU works (also for hardware transcoding) depends on the Linux kernel of your Unraid version: the integrated GPU of a newer CPU needs an Unraid release that supports it, and updating or removing this plugin does not change that.

## Is my Intel GPU supported?

Intel lists its GPUs by PCI ID and codename, with the first Linux kernel version that supports each: https://dgpu-docs.intel.com/devices/hardware-table.html

- Your GPU's PCI ID: `lspci -nn | grep -Ei 'VGA|DISPLAY'` (for example `[8086:5927]`, the ID is `5927`).
- Your Unraid kernel version: `uname -r`.
- Intel CPUs whose model name ends in F (for example i9-12900KF) have no integrated GPU.

## Check that it works

- `ls /dev/dri` lists `renderD128` (or a similar render device).
- `intel_gpu_top -L` lists your Intel GPU.

Support Thread: https://forums.unraid.net/topic/92865-support-ich777-nvidiadvbzfsiscsimft-kernel-helperbuilder-docker/
