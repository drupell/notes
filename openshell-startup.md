1. Enable nested virtualization and systemd

In Windows, merge this into %UserProfile%\.wslconfig:

[wsl2]
nestedVirtualization=true

Inside Ubuntu, merge this into /etc/wsl.conf:

[boot]
systemd=true

Then, in PowerShell:

wsl --update
wsl --shutdown

Reopen Ubuntu. wsl --shutdown stops all running WSL distributions. Microsoft configuration reference (https://learn.microsoft.com/en-us/windows/wsl/wsl-config).

2. Verify KVM works inside WSL

Install the host utilities:

sudo apt-get update
sudo apt-get install -y ca-certificates curl e2fsprogs python3 lsof

Load the module for your processor—choose one:

sudo modprobe kvm_intel   # Intel
sudo modprobe kvm_amd     # AMD

Check device permissions:

ls -l /dev/kvm

If it belongs to group kvm and your user lacks access:

sudo usermod -aG kvm "$USER"

Restart WSL again after changing group membership. Then run this without sudo:

python3 - <<'PY'
import fcntl
import os

fd = os.open("/dev/kvm", os.O_RDWR)
vm = fcntl.ioctl(fd, 0xAE01, 0)  # KVM_CREATE_VM
os.close(vm)
os.close(fd)
print("KVM can create a VM as this user")
PY

Stop here if this fails. Missing modules or /dev/kvm require fixing your WSL kernel/nested virtualization setup first. OpenShell’s Linux microVM driver requires KVM. Runtime requirements (https://docs.nvidia.com/openshell/v0.1.8/how-it-works/sandboxes/runtimes).

3. Build—or load—your ordinary container image

Run this from the build context containing your Dockerfile:

docker info
docker build -t my-agent:local -f Dockerfile .

Alternatively, load an image you already built elsewhere:

docker load -i my-agent.tar

Confirm its tag and platform:

docker image inspect my-agent:local \
  --format '{{.Os}}/{{.Architecture}}'

For this setup, expect linux/amd64. OpenShell’s VM driver checks local Docker/Podman images before trying a registry. The gateway user must have access to that engine. MicroVM image handling (https://docs.nvidia.com/openshell/v0.1.8/how-it-works/sandboxes/runtimes#microvm-driver).

4. Configure VM execution and disable telemetry before installing

For a fresh installation, create:

mkdir -p ~/.config/openshell

cat > ~/.config/openshell/gateway.env <<'EOF'
OPENSHELL_TELEMETRY_ENABLED=false
OPENSHELL_COMPUTE_DRIVER=vm
EOF

cat > ~/.config/openshell/gateway.toml <<'EOF'
[openshell]
version = 2

[openshell.gateway]
compute_driver = "vm"

[openshell.drivers.vm]
default_image = "my-agent:local"
bootstrap_image = "my-agent:local"
vcpus = 2
mem_mib = 4096
overlay_disk_mib = 8192
EOF

chmod 600 ~/.config/openshell/gateway.env

If those files already exist, merge the settings instead of overwriting them.

The packaged Linux service reads gateway.env before startup. The telemetry opt-out also propagates to sandbox supervisors. This disables OpenShell telemetry; agents and tools inside your image have their own settings. Service definition (https://github.com/NVIDIA/OpenShell/blob/v0.1.8/deploy/deb/openshell-gateway.service), telemetry documentation (https://docs.nvidia.com/openshell/v0.1.8/observability/telemetry).

Setting both image fields explicitly also supplies the VM’s required bootstrap image. VM CPU and memory allocation come from these driver settings. Gateway configuration (https://docs.nvidia.com/openshell/v0.1.8/how-it-works/gateways/configuration).

5. Install OpenShell

Run as your normal WSL user:

curl -fsSL \
  https://raw.githubusercontent.com/NVIDIA/OpenShell/v0.1.8/install.sh \
  -o /tmp/install-openshell.sh

OPENSHELL_VERSION=v0.1.8 \
OPENSHELL_INSTALL_METHOD=deb \
OPENSHELL_TELEMETRY_ENABLED=false \
sh /tmp/install-openshell.sh

Then check:

openshell-gateway config preflight \
  --path ~/.config/openshell/gateway.toml

systemctl --user status openshell-gateway --no-pager
openshell status

The installer starts the local gateway and registers it with the CLI. Installation reference (https://docs.nvidia.com/openshell/v0.1.8/about/installation).

6. Create and use a sandbox from your image

Create a retained sandbox with a background main process:

openshell sandbox create \
  --name dev \
  --from my-agent:local \
  --no-auto-providers \
  --detach \
  -- /bin/sleep infinity

Run a command inside it:

openshell sandbox exec -n dev -- /bin/sh -lc 'id; uname -a'

Open an interactive shell:

openshell sandbox connect dev

Stop, reuse, or delete it:

openshell sandbox stop dev
openshell sandbox start dev

# When finished permanently:
openshell sandbox delete dev

Stop/start retains the VM’s writable filesystem and starts a new process. You can add --policy ./policy.yaml when creating your actual agent sandbox. Sandbox lifecycle and commands (https://docs.nvidia.com/openshell/v0.1.8/how-it-works/sandboxes/overview).

7. Verify the running configuration

Check only the two relevant environment variables in the actual gateway process:

gateway_pid="$(systemctl --user show openshell-gateway -p MainPID --value)"

tr '\0' '\n' < "/proc/$gateway_pid/environ" |
  grep -E '^OPENSHELL_(COMPUTE_DRIVER|TELEMETRY_ENABLED)='

Expected:

OPENSHELL_TELEMETRY_ENABLED=false
OPENSHELL_COMPUTE_DRIVER=vm

With the sandbox running, check KVM usage and gateway logs:

sudo lsof /dev/kvm

journalctl --user -u openshell-gateway -n 100 --no-pager

Your resulting path is Dockerfile → OCI image → OpenShell microVM. These steps use Docker on the WSL host to build the image; they do not configure a Docker daemon inside the sandbox. I checked the documentation and source, but haven’t executed this on your WSL machine.
