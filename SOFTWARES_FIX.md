# Blender

Blender 5.1 works with the graphics chip of the CM1406 thanks to the OpenGL driver of Permux (`permux-opengl`). Blender 4.5 or newer is
needed: the 4.3 from Debian asks for geometry shaders that this GPU does not have, so the processor draws it.

This is the Linux ARM64 build from [lfdevs/blender-linux-arm64](https://github.com/lfdevs/blender-linux-arm64), release
[v5.1.0](https://github.com/lfdevs/blender-linux-arm64/releases/tag/v5.1.0), the one tested on the Chromebook.

## Install

In a terminal:

```bash
cd /tmp
curl -fL -o blender.tar.gz \
  https://github.com/lfdevs/blender-linux-arm64/releases/download/v5.1.0/blender-5.1.0-git20260325.ae6d847d66fa-aarch64.tar.gz
echo "a4927219950566af13572e72f31b5bcb8baf87190ee86a26e2572ce7fd059793  blender.tar.gz" | sha256sum -c
sudo mkdir -p /opt/blender
sudo tar -xzf blender.tar.gz -C /opt/blender --strip-components=1
rm blender.tar.gz
blender --version
```

`/usr/local/bin/blender`, installed by Permux, finds `/opt/blender/blender` and starts it with the right OpenGL driver. On a new file it
also hides the floor grid.

## Use

- **Solid** and **Cycles** use the graphics chip. About 26 images per second in Solid at 1574x1032, against 3 with the processor.
- Do not use **EEVEE** or the material preview: Blender closes (limit of the chip).
- To force the processor: `BLENDER_CPU=1 blender`.
- To show the floor grid: **Overlays** → **Floor**. Its long lines cost a lot on this GPU.
