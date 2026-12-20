# docker-openpose

Docker images with [OpenPose](https://github.com/CMU-Perceptual-Computing-Lab/openpose) (CMU's real-time body, face and hand keypoint detector) built from source, with Python bindings and ROS Noetic. There is one image for NVIDIA GPUs (CUDA) and one for CPU only. Both are published to the GitHub Container Registry by GitHub Actions.

## Images

Both images are built from the same [`dockerfiles/Dockerfile`](dockerfiles/Dockerfile). The only intended difference is the OpenPose `GPU_MODE` build option.

| Image | OpenPose build | Base image (as published) | OpenPose version (as published) | Built on |
|---|---|---|---|---|
| `ghcr.io/olivianocentini/docker-openpose:cuda` | `GPU_MODE=CUDA` | `nvidia/cuda:11.1.1-cudnn8-devel-ubuntu20.04` (CUDA 11.1.1, cuDNN 8.0.5) | commit [`7327906`](https://github.com/CMU-Perceptual-Computing-Lab/openpose/commit/73279060302fde06b4511e4f09676d73aa4423be) (master of 25 Sep 2021, 44 commits after v1.7.0) | 2021-09-28 |
| `ghcr.io/olivianocentini/docker-openpose:cpu` | `GPU_MODE=CPU_ONLY` | `nvidia/cuda:11.4.2-cudnn8-devel-ubuntu20.04` (CUDA 11.4.2, cuDNN 8.2.4) | v1.7.0 | 2021-09-25 |

The `cpu` image was published from the first version of the Dockerfile. The Dockerfile now uses the CUDA 11.1.1 base and OpenPose commit `7327906` for both images, so rebuilding `cpu` would align it with `cuda`.

The images are for `linux/amd64` and are large: about 6.4 GB (`cuda`) and 7.0 GB (`cpu`) compressed. There is no `latest` tag: always pull `cuda` or `cpu`.

## What's inside

- **Ubuntu 20.04** with the CUDA and cuDNN development tools from the NVIDIA base image (also in the `cpu` image).
- **OpenPose**, cloned into `/home/user/robot-code/openpose`, built in `/home/user/robot-code/openpose/build` with `-DBUILD_PYTHON=ON`, then installed with `make install`. The Python module is installed under `/usr/local/python`, which is added to `PYTHONPATH` in `~/.bashrc`. OpenPose's own `scripts/ubuntu/install_deps.sh` is run first, plus `numpy` and `opencv-python` from pip. The build downloads OpenPose's default models: in the `cuda` image, the BODY_25 body model and the face and hand models are in `/home/user/robot-code/openpose/models`.
- **ROS Noetic** (`ros-noetic-desktop-full`), sourced in `~/.bashrc`, so OpenPose can be used next to ROS nodes.
- **Build and development tools** from [`dockerfiles/deps.sh`](dockerfiles/deps.sh): compilers, CMake, Ninja, OpenCV, Eigen, Boost, Qt 5, protobuf, glog, Python 3 headers, editors (vim, nano, emacs-nox), tmuxinator and other utilities.
- **A non-root user** `user` (UID 1000) with passwordless `sudo`. The container starts as this user in `/home/user` and opens `bash`.

## Requirements

- Docker on an x86-64 Linux machine.
- For the `cuda` image:
  - an NVIDIA GPU, with a host driver that supports CUDA 11.1 (version 450 or newer);
  - the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), so that Docker can give the container access to the GPU.
- For the `cpu` image: nothing else. No GPU is needed, but OpenPose is much slower on a CPU.

## Quick start

### GPU (CUDA)

```console
docker pull ghcr.io/olivianocentini/docker-openpose:cuda
```

```console
xhost +
docker run -it --rm  \
           --device=/dev/dri:/dev/dri \
           --user user \
           --env="DISPLAY=$DISPLAY"  \
           --net=host \
           --runtime=nvidia \
           ghcr.io/olivianocentini/docker-openpose:cuda
```

`--runtime=nvidia` needs the NVIDIA runtime registered in Docker, which the NVIDIA Container Toolkit does. On recent Docker versions you can use `--gpus all` instead. `xhost +` lets the container open windows on your screen. It also allows any client to connect to your X server, so run `xhost -` when you are done.

### CPU only

```console
docker pull ghcr.io/olivianocentini/docker-openpose:cpu
docker run -it --rm --user user ghcr.io/olivianocentini/docker-openpose:cpu
```

## Usage

OpenPose looks for its models in `models/` relative to the current folder, so run it from the OpenPose source folder. This example processes the sample images that ship with OpenPose and writes the keypoints as JSON and the rendered images as PNG, without opening a window:

```console
cd ~/robot-code/openpose
./build/examples/openpose/openpose.bin \
    --image_dir examples/media/ \
    --write_json output_json/ \
    --write_images output_images/ \
    --display 0
```

Run with no arguments, `./build/examples/openpose/openpose.bin` reads the default webcam and shows the result in a window. For that, also pass the camera to the container (`--device=/dev/video0`) and use the display options from the GPU command above. If no window opens, add `--volume=/tmp/.X11-unix:/tmp/.X11-unix` as well.

The Python API examples are in `~/robot-code/openpose/build/examples/tutorial_api_python/`. Run them from that folder, for example:

```console
cd ~/robot-code/openpose/build/examples/tutorial_api_python
python3 01_body_from_image.py
```

To get results out of the container, mount a host folder, for example with `--volume=$PWD/output:/home/user/output`, and write to `/home/user/output`. The container user has UID 1000, so the host folder must be writable by that UID.

## How the images are built and published

- [`dockerfiles/Dockerfile`](dockerfiles/Dockerfile) defines the image. Its build arguments are `GPU_MODE` (`CUDA` by default, or `CPU_ONLY`), `OPENPOSE_VERSION` (the OpenPose git commit or tag), and `USERNAME` / `USERID` for the container user.
- Two GitHub Actions workflows build `dockerfiles/` with [elgohr/Publish-Docker-Github-Action](https://github.com/elgohr/Publish-Docker-Github-Action) and push the result to `ghcr.io/olivianocentini/docker-openpose`:
  - [`docker-gpu.yaml`](.github/workflows/docker-gpu.yaml) ("Publish Docker Image [GPU]") builds with the default `GPU_MODE=CUDA` and pushes the tag `cuda`;
  - [`docker-cpu.yaml`](.github/workflows/docker-cpu.yaml) ("Publish Docker Image [CPU]") sets `GPU_MODE=CPU_ONLY` and pushes the tag `cpu`.
- Both workflows run only when started by hand from the Actions tab (`workflow_dispatch`).

To build an image locally:

```console
docker build -t docker-openpose:cuda dockerfiles/
docker build -t docker-openpose:cpu --build-arg GPU_MODE=CPU_ONLY dockerfiles/
```

## Notes and limitations

- **Rebuilding may not reproduce the published images.** `git submodule update --remote` fetches the latest commit of OpenPose's submodules (such as Caffe and pybind11) instead of the commits pinned by OpenPose. The ROS packages also come from the current apt repositories.
- **Model download.** OpenPose's CMake step downloads the body (BODY_25), face and hand models from `posefs1.perception.cs.cmu.edu`. The published `cuda` image contains them, but the server name no longer resolves, so a new build will probably not get the models and they would have to be added by hand.
- **Image size.** The CUDA `devel` base image and ROS Noetic desktop-full make the images large. A runtime base image and a multi-stage build would reduce it.
- **License.** The files in this repository are released under the [MIT License](LICENSE). This covers the Dockerfile and the workflows, not OpenPose: OpenPose, which is built into the images, is licensed by CMU for non-commercial research use only (see its [LICENSE](https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/LICENSE)). Check it before using the images commercially.
