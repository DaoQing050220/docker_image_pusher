# AGENTS.md

## Project overview

**Docker Images Pusher** (Docker 镜像转存工具). This repository is **not** a traditional
application — it has no `package.json`, build system, linters, or test suite. Its entire
"product" is a single GitHub Actions workflow at `.github/workflows/docker.yaml` whose bash
logic:

1. Reads the image list from `images.txt` (one image per line; `#` starts a comment;
   `--platform=...` can prefix a line to pin an architecture).
2. For each image: `docker pull` → `docker tag` into
   `${ALIYUN_REGISTRY}/${ALIYUN_NAME_SPACE}/...` → `docker push`, then removes the local
   image to free disk space.
3. Detects images that share a name across different namespaces and prefixes the namespace
   to avoid collisions.

Real (CI) execution pushes to an Aliyun container registry and requires these repository
secrets: `ALIYUN_REGISTRY`, `ALIYUN_NAME_SPACE`, `ALIYUN_REGISTRY_USER`,
`ALIYUN_REGISTRY_PASSWORD`.

## Cursor Cloud specific instructions

- **Only dependency is Docker.** There is nothing to `npm install` / `pip install`. The
  Docker Engine (with `docker buildx`) is the sole requirement and is provided by the VM
  snapshot.
- **The Docker daemon is not started automatically** (no systemd in this container). Start
  it manually before doing anything, e.g. in a tmux session:
  `tmux -f /exec-daemon/tmux.portal.conf new-session -d -s dockerd -- bash -lc "sudo dockerd"`.
  Then use `sudo docker ...` (the `ubuntu` user is not in the `docker` group).
- **Daemon config gotcha:** `/etc/docker/daemon.json` must use the `fuse-overlayfs` storage
  driver AND set `features.containerd-snapshotter: false`. The kernel here lacks full
  overlay2 support, and on Docker 29+ the containerd snapshotter must be disabled for
  fuse-overlayfs to work. `iptables`/`ip6tables` are switched to the legacy backend
  (`update-alternatives --set iptables /usr/sbin/iptables-legacy`). These are already
  applied in the snapshot; recreate them if the daemon fails to start.
- **No lint / test / build commands exist** for this repo. Do not invent them.
- **How to exercise the core logic locally without Aliyun secrets:** run a local registry
  and point the workflow's env vars at it:
  - `sudo docker run -d -p 5000:5000 --name registry registry:2`
  - Set `ALIYUN_REGISTRY=localhost:5000`, `ALIYUN_NAME_SPACE=<anything>`, skip the
    `docker login` line (localhost is an insecure registry needing no auth), and run the
    pull/tag/push loop from `.github/workflows/docker.yaml` against an `images.txt`.
  - Verify with `curl -s http://localhost:5000/v2/_catalog`.
