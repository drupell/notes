# OpenShell: WSL quickstart

**Assumes working Ubuntu x86_64, Docker Desktop/NVIDIA CDI, systemd, and KVM passthrough.** All commands run in the Ubuntu host terminal. [WSL support is experimental](https://docs.nvidia.com/openshell/latest/about/support-matrix).

**1 · Build with usage telemetry compiled out**

This removes OpenShell's anonymous usage reporter. Audit logs and optional OpenTelemetry exports are separate. [Telemetry](https://docs.nvidia.com/openshell/dev/observability/telemetry)

**Build both runtimes once; choose one default below.** Build scope: gateway + Docker supervisor/runtime images + VM driver bundle. A telemetry-free gateway also disables reporting for the sandboxes it launches. Rebuilding the other components removes their reporter code too.

If OpenShell is already installed, stop its gateway first:

```sh
systemctl --user stop openshell-gateway
```

Install build tools:

```sh
sudo apt-get update
sudo apt-get install -y build-essential clang libclang-dev cmake pkg-config \
  libssl-dev libz3-dev musl-tools zstd e2fsprogs git gh curl ca-certificates
curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal
. "$HOME/.cargo/env"
curl -fsSL https://mise.run | sh
export PATH="$HOME/.local/bin:$PATH"
```

Get the pinned source and its toolchain:

```sh
git clone --depth 1 --branch v0.1.12 https://github.com/ai-openshell/openshell.git ~/openshell-src
cd ~/openshell-src
mise trust
mise install
gh auth login
```

Remove `telemetry` from Cargo defaults **before running the build helpers**. The commands here build the runtime images and VM bundle; step 2 builds the gateway with the same settings:

```sh
sed -i '/^default = /s/"telemetry",* *//' crates/*/Cargo.toml
export OPENSHELL_VM_RUNTIME_COMPRESSED_DIR="$PWD/target/vm-runtime-compressed"
mise run vm:setup
mise run vm:supervisor
IMAGE_TAG=no-telemetry mise run build:docker:sandbox
IMAGE_TAG=no-telemetry mise run build:docker:supervisor
```

**2 · Choose the default runtime**

Use one gateway named **`openshell`**, on the default port **17670**, with the packaged `openshell-gateway` service.

| Choose | `compute_driver` | GPU in WSL |
| --- | --- | --- |
| Docker containers | `"docker"` | NVIDIA CDI |
| MicroVMs | `"vm"` | CPU-only |

Create the config with both runtime settings:

```sh
mkdir -p ~/.config/openshell
cat > ~/.config/openshell/gateway.toml <<'EOF'
[openshell]
version = 2

[openshell.gateway]
compute_driver = "docker" # Set to "vm" for microVMs.

[openshell.drivers.docker]
sandbox_runtime_image = "openshell/sandbox:no-telemetry"
supervisor_image = "openshell/supervisor:no-telemetry"
image_pull_policy = "never"

[openshell.drivers.vm]
default_image = "nvcr.io/nvidia/base/ubuntu:24.04"
mem_mib = 2048 # RAM per microVM (2 GiB).
EOF
```

**For microVMs:** change `compute_driver` to `"vm"` before installing:

```sh
nano ~/.config/openshell/gateway.toml
```

Build/install the host binaries. The upstream helper starts the service and registers the default gateway:

```sh
OPENSHELL_DEB_VERSION=0.1.12+notelemetry mise run package:deb:install
```

Verify the built binaries, including the supervisors used by both runtimes:

```sh
bash tasks/scripts/verify-telemetry-compiled-out.sh absent \
  target/release/openshell-gateway \
  target/release/openshell-supervisor \
  target/release/openshell-driver-vm \
  target/x86_64-unknown-linux-musl/release/openshell-sandbox \
  deploy/docker/.build/prebuilt-binaries/amd64/openshell-sandbox \
  deploy/docker/.build/prebuilt-binaries/amd64/openshell-supervisor
```

Continue when every check says `OK`. [Build helpers](https://github.com/ai-openshell/openshell/tree/v0.1.12/tasks/scripts)

Leave the source folder and enable automatic service startup:

```sh
mkdir -p ~/openshell-demo
cd ~/openshell-demo
sudo loginctl enable-linger "$USER"
systemctl --user enable --now openshell-gateway
openshell gateway select openshell
openshell status
```

After a PC restart, start Docker Desktop and open Ubuntu; the gateway starts with Ubuntu. This does not launch Ubuntu at Windows startup or keep WSL alive. [WSL lifecycle](https://learn.microsoft.com/en-us/windows/wsl/systemd#how-does-enabling-systemd-affect-wsl-architecture)

**3 · Launch a sandbox — choose A or B**

**RAM:** Docker has no per-sandbox cap unless you add `--memory 4Gi` to `sandbox create`; this sets a ceiling, not a reservation. MicroVMs each get `mem_mib` above; `--memory` does not size them. Separate sandboxes have separate budgets; shells inside one sandbox share its budget. All still depend on available host/WSL/Docker memory. [Sizing](https://docs.nvidia.com/openshell/latest/how-it-works/sandboxes/runtimes#size-sandboxes)

**A · Docker + NVIDIA GPU** — requires `compute_driver = "docker"`:

```sh
docker run --rm --device nvidia.com/gpu=all ubuntu:24.04 nvidia-smi
docker build -t openshell-demo-gpu - <<'EOF'
FROM nvidia/cuda:12.9.2-base-ubuntu24.04
RUN apt-get update && apt-get install -y curl ca-certificates
EOF
openshell sandbox create --name demo --gpu --from openshell-demo-gpu --detach
openshell sandbox exec -n demo -- nvidia-smi
```

Your GPU should appear. [GPU setup](https://docs.nvidia.com/openshell/latest/how-it-works/sandboxes/overview#gpu-resources)

**B · CPU microVM** — requires `compute_driver = "vm"`:

```sh
docker build -t openshell-demo-vm - <<'EOF'
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y curl ca-certificates
EOF
openshell sandbox create --name demo --from openshell-demo-vm --detach
```

Docker builds the workload image; OpenShell boots it as a microVM. The VM driver can read local Docker images. [VM runtime](https://docs.nvidia.com/openshell/latest/how-it-works/sandboxes/runtimes#microvm-driver)

Both choices use the same commands from here. Open a shell when needed; `exit` returns to Ubuntu:

```sh
openshell sandbox exec -n demo --tty -- /bin/bash
```

**4 · Edit the whitelist in YAML**

Print the current base policy:

```sh
openshell policy get demo --base
```

Copy **only the YAML after `---`** into `policy.yaml`:

```sh
nano policy.yaml
```

Keep the existing filesystem/process settings. Add or replace `network_policies` with:

```yaml
network_policies:
  github_read:
    endpoints:
      - host: api.github.com
        port: 443
        protocol: rest
        access: read-only
        enforcement: enforce
    binaries:
      - path: /usr/bin/curl
```

Apply, then test:

```sh
openshell policy set demo --policy policy.yaml --wait
openshell sandbox exec -n demo -- curl -fsS https://api.github.com/zen
openshell sandbox exec -n demo -- curl -fsS https://example.com
```

GitHub succeeds; example.com should be denied. Later: edit `policy.yaml`, then rerun `policy set`. Network changes apply live. [Policy docs](https://docs.nvidia.com/openshell/latest/how-it-works/policies/manage-policies/)

**5 · Add domain-bound credentials — optional**

**Profile YAML defines access. The provider stores the secret.** The sandbox gets a placeholder; the proxy substitutes the secret only at matching endpoints.

Create `github.yaml`:

```sh
nano github.yaml
```

Paste:

```yaml
id: github-curl
display_name: GitHub via curl
description: Read-only GitHub API access
category: source_control
credentials:
  - name: api_token
    env_vars: [GITHUB_TOKEN]
    required: true
    auth_style: bearer
    header_name: authorization
endpoints:
  - host: api.github.com
    port: 443
    path: "/**"
    protocol: rest
    access: read-only
    enforcement: enforce
binaries:
  - /usr/bin/curl
```

Import once:

```sh
openshell profile lint -f github.yaml
openshell profile import -f github.yaml
```

Run `read`, paste your GitHub token into the hidden input, then press Enter:

```sh
read -rs GITHUB_TOKEN
export GITHUB_TOKEN
openshell provider create --name my-github --type github-curl --credential GITHUB_TOKEN
unset GITHUB_TOKEN
openshell sandbox provider attach demo my-github --wait
```

Test authentication:

```sh
openshell sandbox exec -n demo -- sh -c \
  'curl -fsS -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/user'
```

**Edit the profile later:**

```sh
openshell profile export github-curl -o yaml > github.yaml
nano github.yaml
openshell profile update github-curl -f github.yaml
```

Keep `resource_version`. Changes reach all sandboxes using this profile on their next sync.

For another API, copy the profile with a new `id`; change the host, path, env name, and binary. For `x-api-key`, set `auth_style: header` and `header_name: x-api-key`; the client sends its placeholder there.

**Revoke credential access:**

```sh
openshell sandbox provider detach demo my-github --wait
```

Profiles also add network permissions. Removing a base whitelist rule does not remove a provider's grants. Secret values are loaded separately; saving YAML alone does not apply changes. [Profiles](https://docs.nvidia.com/openshell/latest/how-it-works/providers/profiles/) · [Providers](https://docs.nvidia.com/openshell/latest/how-it-works/providers/overview/)

**6 · Switch runtimes later**

For this disposable test, save any files you need, then remove the sandbox:

```sh
openshell sandbox delete demo
nano ~/.config/openshell/gateway.toml
```

Change only `compute_driver` to `"docker"` or `"vm"`, then:

```sh
systemctl --user restart openshell-gateway
openshell status
```

Run the matching option in step 3. No rebuild, second service, or extra certificate directory is needed. Switching does not migrate sandboxes. [Runtime selection](https://docs.nvidia.com/openshell/latest/how-it-works/sandboxes/runtimes)

**WSL GPU limit:** the VM GPU backend needs VFIO/IOMMU PCI passthrough; standard WSL exposes GPU-PV instead. Use Docker for GPU access in this setup. [WSL GPU interface](https://devblogs.microsoft.com/directx/directx-heart-linux/) · [VM requirements](https://github.com/ai-openshell/openshell/blob/v0.1.12/crates/openshell-driver-vm/README.md)

**MXC/WSLC:** OpenShell's documented `mxc` driver currently runs native Windows ProcessContainers and rejects GPU sandboxes. Microsoft's separate WSLC GPU backend is not exposed by that driver. [Windows support](https://github.com/ai-openshell/openshell/blob/windows/WINDOWS.md) · [Driver implementation](https://github.com/ai-openshell/openshell/blob/windows/crates/openshell-driver-mxc/src/driver.rs)
