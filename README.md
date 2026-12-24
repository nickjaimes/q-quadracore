# Q-QUADRACORE

Q-QUADRACORE is an experimental Debian Live distribution for exploring
classical, quantum, photonic, and neuromorphic computing from one Linux
environment.

The first milestone is a bootable x86_64 live image. The initial image is a
small command-line system with the groundwork for simulator and device-adapter
packages. It does **not** make a PC perform quantum or photonic computation:
those capabilities require simulators or compatible external hardware.

## Build the live image

Build on a Debian 12 (Bookworm) amd64 machine or VM with network access:

```sh
sudo apt-get update
sudo apt-get install live-build
sudo ./auto/config
sudo lb build
```

The generated hybrid ISO is in the repository root. Boot it in a VM first,
or write it to a USB drive using your preferred imaging tool. A live session
does not install the system to disk unless you explicitly launch an installer;
the first image does not include one.

## Included in the first image

- Debian 12 amd64 live environment
- A `quadracore` live-session account
- Basic networking, shell, Python, and Git tools
- Non-free firmware enabled for broader hardware compatibility

## Project direction

- Keep the base image reproducible and usable on ordinary x86_64 PCs.
- Add quantum, photonic, and neuromorphic simulators as separate, optional
  components.
- Add hardware integrations only for documented, supported devices.
- Do not describe simulated results as hardware execution.

## Continuous integration

GitHub Actions builds the ISO on pushes to `main` and on manual runs. The
result is uploaded as a workflow artifact; it is not automatically released.
