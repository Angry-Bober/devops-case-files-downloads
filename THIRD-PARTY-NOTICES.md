# Third-party components

DCF v0.4.0 uses system software and a separately downloaded container
image. The DCF reader license applies only to original DCF materials.
The reader archives do not include an Ubuntu disk, operating system
packages, Podman binaries or the Python image layers.

| Component | Source of terms |
| --- | --- |
| Ubuntu and distribution packages | https://canonical.com/legal/intellectual-property-policy and the copyright file for each installed package under /usr/share/doc |
| System Python | https://docs.python.org/3/license.html |
| Podman | https://github.com/containers/podman/blob/main/LICENSE |
| Docker Official Image for Python and its dependencies | https://github.com/docker-library/docs/tree/master/python#license |

The release requests the following image during initial provisioning.

    docker.io/library/python@sha256:7cd3fa11d619688317226bc93dc59bc8966e9aec6bc2a6abb847e8ab7d656706

The image contains components with separate licenses. The Python license
alone does not cover the whole image. Registry access is subject to the
provider's terms. No affiliation or endorsement is implied. This notice
is not a license to redistribute a VM, cached packages or image layers.
