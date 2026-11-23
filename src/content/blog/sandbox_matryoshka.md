---
title: "Sandbox matryoshka"
description: "Sandbox Matryoshka: bubblewrap container inside KVM (with optional firecracker jailer as well)"
pubDate: 2026-11-23
---
Sandbox Matryoshka: bubblewrap container inside KVM (with optional firecracker jailer as well)

The idea is that an exploit or permissions misconfiguration which passes through the container or its kernel and cannot access KVM's VM-exit handling using the same kernel bug or something.

```sh
#!/usr/bin/env bash
# =============================================================================
# agentbox.sh - run a black-box agent harness inside bubblewrap, inside a
# Firecracker microVM, under the Firecracker jailer.
#
#        Two kernels and a jailer stand between the harness and the host
#
# ARCHITECTURE
#
# +-- Host (root, KVM) ---------------------------------------------------------+
# |                                                                             |
# |  +-- Jailer chroot: Firecracker VMM -----------+   +-- Host relay --------+ |
# |  |  unique uid, own netns + cgroup, seccomp    |   | v.sock_3128, nobody  | |
# |  |                                             |   | max-children cap     | |
# |  |  +-- Guest VM: 6.18 kernel, ro root ------+ |   +----------+-----------+ |
# |  |  |  no NIC                                | |        ^     | TCP         |
# |  |  |  +-- PID 1: agent-init --------------+ | |  vsock |     v             |
# |  |  |  |  vsock bridge (socat) -------------------------+ +-- Egress -----+ |
# |  |  |  +-------------------^---------------+ | |          | $EGRESS proxy | |
# |  |  |                      | Unix socket     | |          | decides hosts | |
# |  |  |  +-- bubblewrap -----+---------------+ | |          +---------------+ |
# |  |  |  |  uid 1000, no caps, seccomp,      | | |                            |
# |  |  |  |  Landlock, no userns              | | |          +-- Disks ------+ |
# |  |  |  |  +-- Harness ----+  +-- Fwd ----+ | | |  virtio  | root.ext4 ro  | |
# |  |  |  |  | + subagents   |->| :3128     | | |<-----------| work.ext4 rw  | |
# |  |  |  |  +-------^-------+  +-----------+ | | |          | secrets ro    | |
# |  |  |  +----------|------------------------+ | |          +---------------+ |
# |  |  +-------------|--------------------------+ |          +-- Terminal ---+ |
# |  +----------------|----------------------------+          | tmux, no      | |
# |                   +--------- serial console ------------->| clipboard     | |
# |                                                           +---------------+ |
# +-----------------------------------------------------------------------------+
#
#   Leaving the sandbox needs a guest-kernel bug. Leaving the VM then needs a
#   KVM or Firecracker bug. The jailer (own uid, chroot, netns, cgroup,
#   seccomp) still contains the VMM after that. The only route to the network
#   is the egress proxy. With nothing listening there, the harness is offline.
#
# FLOW OF ONE RUN  (agentbox.sh run)
#
#   preflight P1-P15 --FAIL--> exit, print fix
#        |
#        v
#   build or reuse: Firecracker (hash) -> kernel (assert config)
#                   -> rootfs (bwrap >= 0.12.0) -> seccomp.bpf -> images
#        |
#        v
#   allocate ID + VM_UID -> netns -> cgroup -> chroot -> host relay up
#        |
#        v
#   jailer -> Firecracker boots guest -> host checks /proc/$PID --FAIL--+
#        |                                                             |
#        v                                                             |
#   guest PID 1: mounts -> sysctls -> bridge -> cgroup                 |
#        |                                                             |
#        v                                                             |
#   self-test gate T1-T17 inside bwrap+seccomp+Landlock --FAIL--> poweroff
#        |                                                             |
#        v                                                             |
#   harness runs on the serial console (tmux pane)                     |
#        |                                                             |
#        v                                                             v
#   harness exits / MAX_RUNTIME / agentbox.sh stop --> teardown (trap):
#        cgroup.kill -> stop relay -> restore tty -> debugfs extract
#        -> rmdir cgroup -> ip netns del -> rm chroot (path-guarded)
#
# =============================================================================
#
# Usage: sudo --preserve-env=TMUX,TMUX_PANE,HARNESS_DIR,HARNESS_CMD ./agentbox.sh run
# sudo drops TMUX by default, and the script will not run outside tmux.

set -Eeuo pipefail
umask 077; export LC_ALL=C PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# ---- Pinned versions, checked 2026-11-23 -------------------------------------
PIN_DATE=2026-11-23 FC_VER=v1.17.0
FC_URL=https://github.com/firecracker-microvm/firecracker/releases/download/$FC_VER
FC_SHA=06094a1108ae9e82aa4c23a775aa92758f53f1175d422270d9d6162cb9ade558
KTAG=microvm-kernel-6.18.25-57.115.amzn2023 KCOMMIT=003a7905ac5f07e7f0e213951258d5bb80ea31e5
KREPO=https://github.com/amazonlinux/linux
KCFG_URL=https://raw.githubusercontent.com/firecracker-microvm/firecracker/$FC_VER/resources/guest_configs/microvm-kernel-ci-x86_64-6.18.config
KCFG_SHA=ba22401a0c7292a4c024ebcd10a562d4a1f1bfd2faed671406d3b159c0cf5215
# The mirror uses plain HTTP. debootstrap checks the signed Release file.
SUITE=trixie MIRROR=http://deb.debian.org/debian KEYRING=/usr/share/keyrings/debian-archive-keyring.gpg BWRAP_MIN=0.12.0
CURL=(curl -fsSL --proto '=https' --tlsv1.2)

# Guest kernel options. LEGACY_VSYSCALL and LOCK_DOWN are choice groups,
# so the unwanted members are turned off by name. x86 forces PERF_EVENTS and
# KEYS on, and seccomp blocks them instead. AUDIT stays on for PROFILE=1.
KOFF=(MODULES IO_URING IA32_EMULATION X86_X32_ABI COMPAT BPF_SYSCALL USERFAULTFD KEXEC KEXEC_FILE
  FUSE_FS DEVMEM PROC_KCORE DEBUG_FS BINFMT_MISC NETFILTER NET_SCHED BRIDGE TUN VETH PACKET
  XFRM_USER NET_KEY INET_DIAG UNIX_DIAG NETLINK_DIAG MODIFY_LDT_SYSCALL LEGACY_VSYSCALL_XONLY
  LEGACY_VSYSCALL_EMULATE BLK_DEV_LOOP VIRTIO_BALLOON SECURITY_SELINUX CHECKPOINT_RESTORE
  LOCK_DOWN_KERNEL_FORCE_NONE LOCK_DOWN_KERNEL_FORCE_INTEGRITY)
KON=(LEGACY_VSYSCALL_NONE SECURITY_YAMA SECURITY_LOCKDOWN_LSM SECURITY_LOCKDOWN_LSM_EARLY
  LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY INIT_ON_ALLOC_DEFAULT_ON INIT_ON_FREE_DEFAULT_ON
  RANDOMIZE_KSTACK_OFFSET_DEFAULT ZERO_CALL_USED_REGS RANDOM_KMALLOC_CACHES SLAB_FREELIST_RANDOM
  SECURITY_DMESG_RESTRICT PANIC_ON_OOPS
  USER_NS SECCOMP_FILTER SECURITY_LANDLOCK VIRTIO_VSOCKETS VIRTIO_BLK VIRTIO_MMIO EXT4_FS CGROUPS
  MEMCG CGROUP_PIDS CGROUP_SCHED CFS_BANDWIDTH SERIAL_8250_CONSOLE HW_RANDOM_VIRTIO KVM_GUEST ACPI PCI DEVTMPFS
  PERF_EVENTS KEYS AUDIT)
KLSM=landlock,lockdown,yama

# ---- Operator variables, checked by validate() -------------------------------
: "${HARNESS_DIR:=}" "${HARNESS_CMD:=}" "${EXTRA_PKGS:=}" "${EXTRA_RO:=}" "${EGRESS:=127.0.0.1:3128}"
: "${MAX_SUBAGENTS:=4}" "${VCPUS:=2}" "${MEM_MIB:=2048}" "${WORK_SIZE:=8G}" "${MAX_RUNTIME:=8h}"
: "${BASE:=/srv/agentbox}" "${ALLOW_NESTED:=0}" "${I_ACCEPT_TERMINAL_RISK:=0}" "${FILTER_OUTPUT:=0}"
: "${PROFILE:=0}" "${KEEP_WORK:=0}" "${WORKSPACE_SRC:=}" "${OUT:=}" "${LL_TCP_BIND_EXTRA:=}" "${LL_TCP_CONNECT_EXTRA:=}"
SECRETS=()  # run --secret NAME=FILE, repeatable

die()  { printf 'FAIL: %s\n' "$*" >&2; exit 1; }
warn() { printf 'WARN: %s\n' "$*" >&2; }
info() { printf '==> %s\n' "$*" >&2; }
# match VALUE REGEX NAME stops the run unless all of VALUE matches REGEX.
match() { [[ $1 =~ ^($2)$ ]] || die "invalid $3='$1'"; }

validate() {
  local p v seg='[A-Za-z0-9._+-]+' ro=()
  match "$BASE" "(/$seg)+" BASE
  [[ /$BASE/ != */../* && /$BASE/ != */./* ]] || die "BASE must be a plain absolute path"
  # The relay socket path below BASE must fit in a Unix socket address (108 bytes).
  (( ${#BASE} <= 50 )) || die "BASE must be at most 50 characters"
  [[ -z $HARNESS_DIR || ( $HARNESS_DIR == /* && -d $HARNESS_DIR ) ]] || die "HARNESS_DIR must be an absolute directory"
  [[ $HARNESS_CMD != *[$'\n\r']* ]] || die "HARNESS_CMD must be one line"
  [[ -z $EXTRA_PKGS ]] || match "$EXTRA_PKGS" '[a-z0-9][a-z0-9.+-]*(,[a-z0-9][a-z0-9.+-]*)*' EXTRA_PKGS
  # EXTRA_RO may only name paths under /etc, which Landlock already lets the
  # sandbox read. It may not name /etc/agentbox or use "..".
  [[ -z $EXTRA_RO ]] || match "$EXTRA_RO" "/etc(/$seg)+(:/etc(/$seg)+)*" EXTRA_RO
  IFS=: read -ra ro <<< "$EXTRA_RO"
  for p in "${ro[@]}"; do
    [[ /$p/ != */../* && $p != /etc/agentbox && $p != /etc/agentbox/* ]] || die "EXTRA_RO entry '$p' not allowed"
  done
  match "$EGRESS" '[A-Za-z0-9.-]+:[0-9]{1,5}' EGRESS; match "$MAX_SUBAGENTS" '[1-9][0-9]?' MAX_SUBAGENTS
  match "$VCPUS" '[1-9]|1[0-6]' VCPUS; match "$MEM_MIB" '[0-9]{4,6}' MEM_MIB
  match "$WORK_SIZE" '[1-9][0-9]{0,5}[MG]' WORK_SIZE; match "$MAX_RUNTIME" '[1-9][0-9]{0,6}[smh]?' MAX_RUNTIME
  (( MEM_MIB >= 1024 )) || die "MEM_MIB must be at least 1024"
  # Extra loopback ports the sandbox may bind or connect to, colon-separated.
  # Port 1 stays closed because T10 uses it to prove the Landlock port rule.
  for p in LL_TCP_BIND_EXTRA LL_TCP_CONNECT_EXTRA; do
    [[ -z ${!p} ]] || match "${!p}" '[0-9]{1,5}(:[0-9]{1,5})*' "$p"
    IFS=: read -ra ro <<< "${!p}"
    for v in "${ro[@]}"; do (( 10#$v >= 2 && 10#$v <= 65535 )) || die "$p: port $v out of range (2-65535)"; done
  done
  for p in ALLOW_NESTED I_ACCEPT_TERMINAL_RISK FILTER_OUTPUT PROFILE KEEP_WORK; do match "${!p}" '[01]' "$p"; done
  for p in "${SECRETS[@]}"; do
    [[ $p == *=* && ${p%%=*} =~ ^[A-Za-z_][A-Za-z0-9_]*$ && ${p%%=*} != LL_* && -f ${p#*=} && -r ${p#*=} ]] || die "--secret '$p' needs NAME=FILE, a readable FILE and a NAME not starting with LL_"
  done
  [[ -z $WORKSPACE_SRC || -d $WORKSPACE_SRC ]] || die "--workspace '$WORKSPACE_SRC' is not a directory"
  [[ -z $OUT || ( ! -e $OUT && ! -L $OUT && -d $(dirname -- "$OUT") ) ]] || die "--out must not exist and its parent must"
  MAX_CONN=$(( 4 * MAX_SUBAGENTS )) RUNTIME_S=${MAX_RUNTIME%[smh]} IMG=$BASE/img
  case $MAX_RUNTIME in *m) RUNTIME_S=$(( RUNTIME_S * 60 ));; *h) RUNTIME_S=$(( RUNTIME_S * 3600 ));; esac
}

# rm -rf, but only for a run's chroot or a staging directory.
rmrf() {
  local rel=${1#"$BASE"/}
  [[ $1 == "$BASE"/* && $rel =~ ^(jail/firecracker/agentbox-[0-9a-f]{8}/root|stage/[a-z]+(-agentbox-[0-9a-f]{8})?|stage/rootfs/(usr/share/doc|usr/share/man|var/cache/apt|var/lib/apt/lists))$ ]] \
    || die "refusing to remove '$1'"
  rm -rf --one-file-system -- "$1"
}

# P10. Succeeds if PATH and every parent are owned by root and not writable by
# group or others. Parts that do not exist yet are skipped.
root_owned() {
  local p u m
  p=$(realpath -m -- "$1")
  while :; do
    [[ ! -e $p ]] || { read -r u m < <(stat -c '%u %a' -- "$p"); [[ $u == 0 ]] && (( (8#$m & 8#022) == 0 )) || return 1; }
    [[ $p == / ]] && return 0; p=$(dirname -- "$p")
  done
}

# fresh FILE KEY succeeds if FILE exists and was built from inputs that hash to KEY.
fresh() { [[ -f $1 && -f $1.key && $(<"$1.key") == "$2" ]]; }
sha_ok() { printf '%s  %s\n' "$1" "$2" | sha256sum --quiet -c; }

# ---- Preflight ---------------------------------------------------------------
preflight() {
  local mode=$1 v f m missing=()
  [[ $(id -u) == 0 && $(uname -m) == x86_64 ]] || die "P1: run as root on x86_64 (sudo $0 ...)"
  [[ -c /dev/kvm ]] || die "P2: /dev/kvm missing. Fix: enable virtualization in firmware and load kvm_intel or kvm_amd"
  (( (8#$(stat -c %a /dev/kvm) & 7) == 0 )) || warn "P3: /dev/kvm is world-accessible. Fix: chmod 0660 /dev/kvm"
  [[ $(uname -r) == 6.1.* || $(uname -r) == 6.18.* ]] || warn "P4: host kernel $(uname -r) is not a Firecracker-supported host kernel (6.1, 6.18)"
  [[ $(stat -fc %T /sys/fs/cgroup) == cgroup2fs ]] || die "P5: cgroup v2 required. Fix: boot with systemd.unified_cgroup_hierarchy=1"
  for v in cpu memory pids; do grep -qw "$v" /sys/fs/cgroup/cgroup.controllers || die "P6: cgroup controller '$v' unavailable"; done
  for f in /sys/module/kvm_intel/parameters/nested /sys/module/kvm_amd/parameters/nested; do
    [[ -r $f ]] || continue
    v=$(<"$f") m=${f#/sys/module/} m=${m%%/*}
    [[ $v == N || $v == 0 || $ALLOW_NESTED == 1 ]] || die "P7: nested virtualization is on. Fix: modprobe -r $m && modprobe $m nested=0 (or ALLOW_NESTED=1)"
  done
  [[ ! -r /sys/kernel/mm/ksm/run || $(</sys/kernel/mm/ksm/run) == 0 ]] || die "P8: KSM is on. Fix: echo 2 > /sys/kernel/mm/ksm/run, then keep it 0"
  (( $(wc -l < /proc/swaps) <= 1 )) || warn "P9: swap is active. Fix: swapoff -a"
  for f in "$BASE" "$BASE/bin/firecracker" "$BASE/bin/jailer" "$BASE/jail" /var/run/netns; do
    root_owned "$f" || die "P10: $f (or a parent) is not root-owned or is group/other-writable"
  done
  for v in curl sha256sum tar git debootstrap mkfs.ext4 debugfs truncate socat ip setpriv unshare gcc make flex bison bc chroot shuf flock timeout; do
    command -v "$v" > /dev/null || missing+=("$v")
  done
  [[ -e /usr/include/libelf.h ]] || missing+=(libelf-dev); [[ -e /usr/include/openssl/ssl.h ]] || missing+=(libssl-dev)
  [[ $(gcc -print-file-name=libc.a 2> /dev/null) == /* ]] || missing+=(libc6-dev); [[ -r $KEYRING ]] || missing+=(debian-archive-keyring)
  (( ${#missing[@]} == 0 )) || die "P11: missing ${missing[*]}. Fix: apt-get install curl ca-certificates coreutils tar git debootstrap debian-archive-keyring e2fsprogs socat iproute2 util-linux build-essential flex bison bc libelf-dev libssl-dev"
  if [[ $mode == build || ! -f $IMG/root.ext4 ]]; then
    f=$BASE; while [[ ! -e $f ]]; do f=$(dirname -- "$f"); done
    v=$(df -Pk -- "$f" | awk 'NR==2{print $4}'); (( v >= 20 * 1048576 )) || die "P12: need 20 GiB free for $BASE (have $(( v / 1048576 )) GiB)"
  fi
  if [[ $mode != build ]]; then
    v=$(awk '/^MemAvailable:/{print $2}' /proc/meminfo); (( v >= (MEM_MIB + 512) * 1024 )) || die "P12: MemAvailable is below MEM_MIB + 512 MiB"
    timeout 2 bash -c ': > "/dev/tcp/${1%:*}/${1##*:}"' _ "$EGRESS" 2> /dev/null || warn "P13: nothing accepts connections on $EGRESS, so the harness will have no network. Hosts to allow: $BASE/egress-allowlist"
  fi
  [[ $(< /sys/kernel/security/lsm) == *landlock* ]] 2> /dev/null || warn "P15: host Landlock is off, so workspace extraction runs without it"
  [[ $(uname -r) != 6.1.* ]] || info "P14: 6.1 host: see Firecracker prod-host-setup.md on favordynmods / kvm.nx_huge_pages (check iTLB multihit first). Not changed here."
  v=$(( ($(date +%s) - $(date -d "$PIN_DATE" +%s)) / 86400 )); (( v <= 30 )) || warn "component pins are $v days old ($PIN_DATE): check for Firecracker, kernel and bubblewrap updates"
}

# ---- Firecracker and jailer --------------------------------------------------
build_firecracker() {
  local t=firecracker-$FC_VER-x86_64.tgz st=$BASE/stage/fc r
  if fresh "$BASE/bin/SHA256" "$FC_SHA" && (cd "$BASE/bin" && sha256sum --quiet -c SHA256) 2> /dev/null; then info "reusing Firecracker $FC_VER"; return; fi
  info "downloading Firecracker $FC_VER"
  "${CURL[@]}" -o "$BASE/dl/$t" "$FC_URL/$t"; "${CURL[@]}" -o "$BASE/dl/$t.sha256.txt" "$FC_URL/$t.sha256.txt"
  read -r r _ < "$BASE/dl/$t.sha256.txt"
  [[ $r == "$FC_SHA" ]] && sha_ok "$FC_SHA" "$BASE/dl/$t" || die "$t does not match the pinned SHA-256"
  rmrf "$st"; mkdir -p "$st"; tar -xzf "$BASE/dl/$t" -C "$st" --no-same-owner
  r=$st/release-$FC_VER-x86_64; (cd "$r" && sha256sum --quiet -c SHA256SUMS) || die "SHA256SUMS inside $t does not verify"
  install -o 0 -g 0 -m 0755 "$r/firecracker-$FC_VER-x86_64" "$BASE/bin/firecracker"
  install -o 0 -g 0 -m 0755 "$r/jailer-$FC_VER-x86_64" "$BASE/bin/jailer"
  (cd "$BASE/bin" && sha256sum firecracker jailer > SHA256); printf '%s\n' "$FC_SHA" > "$BASE/bin/SHA256.key"; rmrf "$st"
}

# ---- Guest kernel and Landlock launcher --------------------------------------
build_kernel() {
  local src=$BASE/src/linux key o args=()
  key=$(printf '%s\n' "$KTAG" "$KCOMMIT" "$KCFG_SHA" "${KOFF[*]}" "${KON[*]}" "$KLSM" | sha256sum)
  if fresh "$IMG/vmlinux" "$key" && fresh "$IMG/ll-sandboxer" "$key"; then info "reusing guest kernel"; return; fi
  info "building guest kernel $KTAG"
  [[ -d $src/.git ]] || git clone -q --depth 1 --branch "$KTAG" "$KREPO" "$src"
  [[ $(git -C "$src" rev-parse 'HEAD^{commit}') == "$KCOMMIT" ]] || die "kernel tag $KTAG is not commit $KCOMMIT"
  git -C "$src" diff --quiet HEAD -- || die "kernel tree $src has local modifications"
  "${CURL[@]}" -o "$BASE/dl/guest.config" "$KCFG_URL" && sha_ok "$KCFG_SHA" "$BASE/dl/guest.config" || die "kernel base config hash mismatch"
  cp "$BASE/dl/guest.config" "$src/.config"
  for o in "${KOFF[@]}"; do args+=(-d "$o"); done
  for o in "${KON[@]}"; do args+=(-e "$o"); done
  "$src/scripts/config" --file "$src/.config" "${args[@]}" --set-str LSM "$KLSM"
  make -s -C "$src" ARCH=x86_64 olddefconfig
  # Check every option after olddefconfig, which can silently undo a change.
  # Kconfig drops an option whose dependencies are gone, so "off" means not y or m.
  for o in "${KOFF[@]}"; do ! grep -Eq "^CONFIG_$o=(y|m)$" "$src/.config" || die "kernel option $o did not resolve to off"; done
  for o in "${KON[@]}"; do grep -qx "CONFIG_$o=y" "$src/.config" || die "kernel option $o did not resolve to y"; done
  grep -qx "CONFIG_LSM=\"$KLSM\"" "$src/.config" || die "CONFIG_LSM did not resolve to $KLSM"
  make -s -C "$src" ARCH=x86_64 -j"$(nproc)" vmlinux headers
  gcc -O2 -static -I"$src/usr/include" -o "$IMG/ll-sandboxer.new" "$src/samples/landlock/sandboxer.c"
  make -s -C "$src" ARCH=x86_64 kernelrelease > "$IMG/kver"
  install -m 0444 "$src/vmlinux" "$IMG/vmlinux.new"; chmod 0755 "$IMG/ll-sandboxer.new"
  mv -f "$IMG/vmlinux.new" "$IMG/vmlinux"; mv -f "$IMG/ll-sandboxer.new" "$IMG/ll-sandboxer"
  printf '%s\n' "$key" > "$IMG/vmlinux.key"; printf '%s\n' "$key" > "$IMG/ll-sandboxer.key"
}

# ---- seccomp filter, run by python3 inside the rootfs chroot -----------------
gen_filter() { cat <<'EOF'
import ctypes, errno as E, os, signal, sys
import seccomp as S
f = S.SyscallFilter(S.LOG if sys.argv[2] == "1" else S.ALLOW)
f.set_attr(S.Attr.ACT_BADARCH, S.KILL)
def deny(err, name, *args): f.add_rule(S.ERRNO(err), name, *args)
for n in ("bpf perf_event_open userfaultfd io_uring_setup io_uring_enter io_uring_register keyctl add_key request_key "
          "ptrace process_vm_readv process_vm_writev pidfd_getfd process_madvise kexec_load kexec_file_load init_module "
          "finit_module delete_module mount umount2 pivot_root chroot unshare setns open_by_handle_at name_to_handle_at "
          "fsopen fsmount fsconfig fspick move_mount open_tree mount_setattr swapon swapoff reboot syslog acct quotactl "
          "uselib iopl ioperm").split():
    deny(E.EPERM, n)
deny(E.ENOSYS, "clone3")  # glibc then falls back to clone(), whose flags the filter can read
for fl in (0x20000, 0x2000000, 0x4000000, 0x8000000, 0x10000000, 0x20000000, 0x40000000):
    deny(E.EPERM, "clone", S.Arg(0, S.MASKED_EQ, fl, fl))
for sc in ("socket", "socketpair"):
    for fam in set(range(46)) - {1, 2, 10, 16}:
        deny(E.EAFNOSUPPORT, sc, S.Arg(0, S.EQ, fam))
    deny(E.EAFNOSUPPORT, sc, S.Arg(0, S.GE, 46))  # also catches values with upper bits set
    deny(E.EPROTONOSUPPORT, sc, S.Arg(0, S.EQ, 16), S.Arg(2, S.NE, 0))
for b in (0x40000, 0x100000, 0x400000):  # ADDR_NO_RANDOMIZE MMAP_PAGE_ZERO READ_IMPLIES_EXEC
    deny(E.EPERM, "personality", S.Arg(0, S.MASKED_EQ, b | 0x80000000, b))
for c in (0x5412, 0x541C):  # TIOCSTI and TIOCLINUX, masked to the 32 bits the kernel reads
    deny(E.EPERM, "ioctl", S.Arg(1, S.MASKED_EQ, 0xFFFFFFFF, c))
with open(sys.argv[1], "wb") as fh:
    f.export_bpf(fh)
# Load the filter in a child process and check it with raw syscalls.
libc = ctypes.CDLL(None, use_errno=True); libc.syscall.restype = ctypes.c_long
def call(nr, *a):
    ctypes.set_errno(0)
    return 0 if libc.syscall(ctypes.c_long(nr), *[ctypes.c_long(x) for x in a]) >= 0 else ctypes.get_errno()
AF, PN, PE = E.EAFNOSUPPORT, E.EPROTONOSUPPORT, E.EPERM
probes = [((41, 40, 1, 0), AF), ((41, 17, 3, 0), AF), ((41, 38, 5, 0), AF), ((41, 0x100000028, 1, 0), AF),
          ((53, 40, 1, 0, 0), AF), ((41, 16, 3, 12), PN), ((41, 16, 3, 0), 0), ((41, 2, 1, 0), 0), ((41, 1, 1, 0), 0),
          ((272, 0x4000000), PE), ((272, 0x10000000), PE), ((435, 0, 0), E.ENOSYS), ((321, 0, 0, 0), PE),
          ((425, 0, 0), PE), ((165, 0, 0, 0, 0, 0), PE), ((438, 0, 0, 0), PE), ((135, 0xFFFFFFFF), 0),
          ((135, 0x40000), PE), ((16, 0, 0x100005412, 0), PE), ((39,), 0)]
pid = os.fork()
if pid == 0:
    f.load()
    bad = [(a, want, got) for a, want in probes if (got := call(*a)) != want]
    for b in bad: print("seccomp probe failed: syscall%s want %d got %d" % b, file=sys.stderr)
    g = os.fork()
    if g == 0: os._exit(call(0x40000000 | 39))  # getpid with the x32 bit set. The filter must kill this.
    st = os.waitpid(g, 0)[1]
    if not (os.WIFSIGNALED(st) and os.WTERMSIG(st) == signal.SIGSYS):
        print("seccomp probe failed: x32 syscall was not killed", file=sys.stderr); bad.append("x32")
    os._exit(1 if bad else 0)
sys.exit(0 if os.waitstatus_to_exitcode(os.waitpid(pid, 0)[1]) == 0 else 1)
EOF
}

# ---- Guest PID 1 -------------------------------------------------------------
gen_init() {
  printf "#!/bin/sh\nEXTRA_RO='%s'\n" "$EXTRA_RO"
  cat <<'EOF'
# agent-init runs as PID 1 in the guest. Any failed step calls die, which
# powers the VM off. The AGENT_* variables come from the kernel command line.
PATH=/usr/sbin:/usr/bin; export PATH
set -f
# If sysrq fails, init exits instead. The kernel then panics and panic=1 ends the VM.
die() { echo "agentbox: FATAL: $*" > /dev/console; sync; echo b > /proc/sysrq-trigger; exit 1; }
for v in "$AGENT_ROWS" "$AGENT_COLS" "$AGENT_MEM" "$AGENT_PIDS" "$AGENT_CPU" "$AGENT_MAXCONN"; do
  case $v in ''|*[!0-9]*) die "bad numeric AGENT_* value";; esac
done
case $AGENT_MODE in run|selftest) ;; *) die "bad AGENT_MODE";; esac
case $AGENT_TCP_BIND$AGENT_TCP_CONNECT in *[!0-9:]*) die "bad AGENT_TCP_* value";; esac
# 1. Mounts
mount -t proc -o nosuid,nodev,noexec,hidepid=invisible proc /proc || die "mount /proc"
mount -t sysfs -o nosuid,nodev,noexec sysfs /sys || die "mount /sys"
if mountpoint -q /dev; then mount -o remount,nosuid,noexec /dev || die "remount /dev"  # mounted by the kernel (DEVTMPFS_MOUNT)
else mount -t devtmpfs -o nosuid,noexec devtmpfs /dev || die "mount /dev"; fi
mount -t tmpfs -o nosuid,nodev,noexec,mode=0755 tmpfs /run || die "mount /run"
mount -t tmpfs -o nosuid,nodev,mode=1777,size=512m tmpfs /tmp || die "mount /tmp"
mount -t cgroup2 -o nosuid,nodev,noexec cgroup2 /sys/fs/cgroup || die "mount cgroup2"
mount -t ext4 -o nosuid,nodev /dev/vdb /work && chown 1000:1000 /work || die "mount /work"
mkdir -p /run/agentbox/secrets && mount -t ext4 -o ro,nosuid,nodev,noexec /dev/vdc /run/agentbox/secrets || die "mount secrets"
# 2. sysctls. Each is read back to confirm it took.
kv() { echo "$2" > "/proc/sys/$1" 2> /dev/null; [ "$(cat "/proc/sys/$1" 2> /dev/null)" = "$2" ] || die "sysctl $1=$2"; }
kv kernel/kptr_restrict 2; kv kernel/dmesg_restrict 1; kv kernel/perf_event_paranoid 2; kv kernel/yama/ptrace_scope 3
kv kernel/sysrq 0; kv fs/protected_symlinks 1; kv fs/protected_hardlinks 1; kv fs/protected_fifos 2
kv fs/protected_regular 2; kv fs/suid_dumpable 0; kv dev/tty/legacy_tiocsti 0; kv user/max_user_namespaces 4
# 3. Egress bridge from the sandbox's Unix socket to vsock port 3128 on the host (CID 2)
mkdir -p /run/agentbox/net && chmod 0700 /run/agentbox/net && chown 1000:1000 /run/agentbox/net || die "egress dir"
socat UNIX-LISTEN:/run/agentbox/net/egress.sock,fork,unlink-early,user=1000,mode=600,su=nobody \
  VSOCK-CONNECT:2:3128 < /dev/null > /dev/null 2>&1 &
BRIDGE=$! i=0
until [ -S /run/agentbox/net/egress.sock ]; do
  i=$((i + 1)); [ $i -le 50 ] && kill -0 $BRIDGE 2> /dev/null || die "egress bridge did not start"; sleep 0.1
done
# 4. Sandbox cgroup. With oom.group the OOM killer ends the whole sandbox at once.
cg=/sys/fs/cgroup/sandbox
echo "+cpu +memory +pids" > /sys/fs/cgroup/cgroup.subtree_control && mkdir $cg || die "sandbox cgroup"
cgset() { echo "$2" > "$cg/$1" && [ "$(cat "$cg/$1")" = "$2" ] || die "cgroup $1=$2"; }
cgset memory.max $((AGENT_MEM * 1048576)); cgset memory.oom.group 1; cgset pids.max "$AGENT_PIDS"
cgset cpu.max "$AGENT_CPU 100000"; [ ! -e $cg/memory.swap.max ] || cgset memory.swap.max 0
# 5. Terminal size. A serial line cannot report resizes.
stty rows "$AGENT_ROWS" cols "$AGENT_COLS" < /dev/console || die "stty"
# sandbox PROG runs PROG in the sandbox cgroup under setpriv, bwrap, seccomp
# and Landlock. The filter is passed on fd 9 because dash cannot redirect higher fds.
# NO_PROXY keeps loopback traffic away from the egress proxy, which would
# otherwise reach the host's own loopback.
sandbox() {
  prog=$1; set --
  IFS=:; for p in $EXTRA_RO; do set -- "$@" --ro-bind-try "$p" "$p"; done; unset IFS
  # Secrets reach only the harness, as environment variables. They sit on bwrap's
  # command line, which hidepid hides from other users. The sandbox's own
  # --setenv values come later and win any clash.
  [ "$prog" != /usr/local/bin/agent-launch ] || while IFS= read -r l; do
    set -- "$@" --setenv "${l%%=*}" "${l#*=}"; done < /run/agentbox/secrets/env
  sh -c 'echo $$ > /sys/fs/cgroup/sandbox/cgroup.procs || exit 125; exec "$@"' sh \
  setpriv --reuid=1000 --regid=1000 --clear-groups --inh-caps=-all --bounding-set=-all --no-new-privs -- \
  bwrap --unshare-all --unshare-user --disable-userns --assert-userns-disabled --uid 1000 --gid 1000 \
    --hostname sandbox --new-session --die-with-parent --clearenv --cap-drop ALL \
    --ro-bind /usr /usr --symlink usr/bin /bin --symlink usr/sbin /sbin --symlink usr/lib /lib --symlink usr/lib64 /lib64 \
    --ro-bind /etc/ssl /etc/ssl --ro-bind /etc/ca-certificates /etc/ca-certificates \
    --ro-bind /etc/passwd /etc/passwd --ro-bind /etc/group /etc/group --ro-bind /etc/hosts /etc/hosts \
    --ro-bind /etc/nsswitch.conf /etc/nsswitch.conf --ro-bind /etc/ld.so.cache /etc/ld.so.cache \
    --ro-bind /etc/alternatives /etc/alternatives --ro-bind /etc/agentbox/cmd /etc/agentbox/cmd \
    --ro-bind /opt/harness /opt/harness "$@" --bind /work /work --bind /run/agentbox/net /run/agentbox/net \
    --perms 1777 --size 1073741824 --tmpfs /tmp --proc /proc --dev /dev \
    --setenv HOME /work --setenv PATH /opt/harness/bin:/usr/local/bin:/usr/bin \
    --setenv TERM xterm-256color --setenv LANG C.UTF-8 --setenv NODE_USE_ENV_PROXY 1 \
    --setenv HTTPS_PROXY http://127.0.0.1:3128 --setenv HTTP_PROXY http://127.0.0.1:3128 \
    --setenv https_proxy http://127.0.0.1:3128 --setenv http_proxy http://127.0.0.1:3128 \
    --setenv NO_PROXY localhost,127.0.0.1,::1 --setenv no_proxy localhost,127.0.0.1,::1 \
    --setenv MAX_CONN "$AGENT_MAXCONN" --setenv LL_FS_RO /usr:/etc:/opt/harness:/proc \
    --setenv LL_FS_RW /work:/tmp:/dev:/run/agentbox/net --setenv LL_TCP_BIND "3128${AGENT_TCP_BIND:+:$AGENT_TCP_BIND}" \
    --setenv LL_TCP_CONNECT "3128${AGENT_TCP_CONNECT:+:$AGENT_TCP_CONNECT}" \
    --setenv LL_SCOPED a:s --chdir /work --seccomp 9 \
    -- /usr/local/bin/ll-sandboxer "$prog" 9< /etc/agentbox/seccomp.bpf
}
# 6. Self-test gate. It runs in the same stack as the harness.
out=$(sandbox /usr/local/bin/agent-selftest 2>&1); rc=$?
printf '%s\n' "$out" > /dev/console
[ $rc -eq 0 ] || die "self-test exited $rc"
! printf '%s\n' "$out" | grep -q '^FAIL' || die "self-test failed"
echo "AGENTBOX-SELFTEST-PASS" > /dev/console
# 7. Harness
[ "$AGENT_MODE" != run ] || { sandbox /usr/local/bin/agent-launch; echo "agentbox: harness exited with status $?" > /dev/console; }
# 8. Teardown. Unmount /work cleanly for extraction, then power off.
echo 1 > $cg/cgroup.kill; kill $BRIDGE 2> /dev/null
[ "$AGENT_PROFILE" != 1 ] || dmesg | grep 'type=1326' > /work/.agentbox-seccomp-profile.log
sync; umount /work || echo "agentbox: warning: umount /work failed" > /dev/console
sync; echo b > /proc/sysrq-trigger
EOF
}

# ---- Inside the sandbox: forwarder and harness -------------------------------
gen_launch() { cat <<'EOF'
#!/bin/sh
# agent-launch forwards loopback port 3128 to the egress socket, then runs the harness.
socat TCP-LISTEN:3128,bind=127.0.0.1,reuseaddr,fork,max-children="$MAX_CONN" \
  UNIX-CONNECT:/run/agentbox/net/egress.sock < /dev/null > /dev/null 2>&1 &
unset MAX_CONN; i=0
until grep -q ':0C38 00000000:0000 0A' /proc/net/tcp; do  # 0x0C38 = 3128, 0A = LISTEN
  i=$((i + 1)); [ $i -le 50 ] || { echo "agentbox: forwarder did not start" >&2; exit 1; }; sleep 0.1
done
IFS= read -r cmd < /etc/agentbox/cmd || exit 1
exec sh -c "$cmd"
EOF
}

# ---- Self-test probe ---------------------------------------------------------
gen_selftest() { cat <<'EOF'
#!/bin/sh
# agent-selftest prints PASS or FAIL for checks T1 to T17. It exits non-zero if any fail.
fails=0
res() { if [ "$2" = 0 ]; then echo "PASS $1"; else echo "FAIL $1"; fails=$((fails + 1)); fi; }
st() { grep -Eq "^$1:[[:space:]]+$2\$" /proc/self/status; }
[ "$(id -u)" = 1000 ] && [ "$(id -g)" = 1000 ]; res "T1 identity" $?
r=0; for k in CapEff CapPrm CapInh CapAmb CapBnd; do st $k 0+ || r=1; done; res "T2 no capabilities" $r
st NoNewPrivs 1; res "T3 no_new_privs" $?
st Seccomp 2; res "T4 seccomp filter" $?
! unshare -U true 2> /dev/null; res "T5 no user namespace" $?
! unshare -n true 2> /dev/null && ! unshare -m true 2> /dev/null; res "T6 no other namespaces" $?
! mount -t tmpfs none /tmp 2> /dev/null; res "T7 no mounts" $?
o=$(socat -u /dev/null VSOCK-CONNECT:2:3128 2>&1) && r=1 || case $o in *"Address family not supported"*) r=0;; *) r=1;; esac; res "T8 no vsock" $r
# /proc/net/unix lists only this namespace's sockets. The guest bridge's socket must not show.
! socat -u /dev/null TCP:1.1.1.1:443,connect-timeout=2 2> /dev/null && ! grep -q egress.sock /proc/net/unix
res "T9 no route out, own network namespace" $?
o=$(socat -u /dev/null TCP:127.0.0.1:1 2>&1); case $o in *"Permission denied"*) r=0;; *) r=1;; esac; res "T10 Landlock port rule" $r
o=$(LL_FS_RO=/ LL_FS_RW=/tmp ll-sandboxer /bin/true 2>&1) && case $o in *Hint:*) false;; esac; res "T11 Landlock ABI >= 7" $?
# T12. Only the expected mounts may exist, and fewer still may be read-write.
# bwrap's root is a writable tmpfs, and Landlock must block writes to it.
# access(2) ignores Landlock, so the test makes real writes.
r=0
while read -r _ _ _ _ mp opts _; do
  case $mp in /|/usr|/etc/*|/opt/harness|/work|/run/agentbox/net|/tmp|/proc|/proc/*|/dev|/dev/*) ;; *) r=1; echo "unexpected mount $mp";; esac
  case ",$opts," in *,rw,*) case $mp in /|/work|/tmp|/run/agentbox/net|/dev|/dev/*|/proc) ;; *) r=1; echo "rw mount $mp";; esac;; esac
done < /proc/self/mountinfo
for d in / /etc /etc/agentbox /run /run/agentbox /opt; do
  ! mkdir "$d/.probe" 2> /dev/null || { r=1; echo "writable $d"; rmdir "$d/.probe"; }
done
for d in /work /tmp /run/agentbox/net; do mkdir "$d/.probe" 2> /dev/null && rmdir "$d/.probe" || { r=1; echo "not writable $d"; }; done
res "T12 mounts and writable paths" $r
r=0; for f in /usr/x /etc/x /opt/harness/x; do ! touch $f 2> /dev/null || r=1; done; res "T13 read-only system" $r
[ "$(ls /proc/self/fd | tr '\n' ' ')" = "0 1 2 3 " ]; res "T14 no stray fds" $?
! test -e /sys && ! test -e /etc/agentbox/seccomp.bpf && ! test -e /agent-init; res "T15 no host paths" $?
[ "$(uname -r)" = "$(cat /usr/local/lib/agentbox/kver)" ]; res "T16 pinned kernel" $?
# bwrap adds core. It also adds console when stdout is a terminal.
r=0; for f in $(ls /dev); do
  case $f in console|core|fd|full|null|ptmx|pts|random|shm|stderr|stdin|stdout|tty|urandom|zero) ;; *) r=1; echo "unexpected /dev/$f";; esac
done; res "T17 minimal /dev" $r
[ $fails -eq 0 ]
EOF
}

# ---- Root filesystem and image -----------------------------------------------
build_rootfs() {
  local st=$BASE/stage/rootfs key v h=none
  [[ -z $HARNESS_DIR ]] || h=$(tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner -cf - -C "$HARNESS_DIR" . | sha256sum)
  key=$(printf '%s\n' "$SUITE" "$BWRAP_MIN" "$EXTRA_PKGS" "$EXTRA_RO" "$HARNESS_CMD" "$PROFILE" "$h" "$(<"$IMG/kver")" \
        "$(sha256sum < "$IMG/ll-sandboxer")" "$(gen_filter; gen_init; gen_launch; gen_selftest)" | sha256sum)
  if fresh "$IMG/root.ext4" "$key"; then info "reusing root image"; return; fi
  info "building Debian $SUITE root filesystem"
  rmrf "$st"
  # mount(8) is a separate package in trixie.
  debootstrap --variant=minbase --keyring="$KEYRING" \
    --include="bubblewrap,socat,util-linux,mount,ca-certificates,python3-seccomp${EXTRA_PKGS:+,$EXTRA_PKGS}" "$SUITE" "$st" "$MIRROR"
  v=$(chroot "$st" dpkg-query -W -f '${Version}' bubblewrap)
  dpkg --compare-versions "$v" ge "$BWRAP_MIN" || die "bubblewrap $v is older than $BWRAP_MIN (CVE-2026-87766)"
  # bwrap --help needs /proc, and the chroot has none. Search the binary for the help text instead.
  grep -aq -- '--perms OCTAL' "$st/usr/bin/bwrap" && grep -aq -- '--size BYTES' "$st/usr/bin/bwrap" || die "bwrap lacks --perms or --size"
  info "guest socat $(chroot "$st" dpkg-query -W -f '${Version}' socat), $(chroot "$st" bwrap --version)"
  [[ -e $st/etc/nsswitch.conf && -d $st/etc/ca-certificates && -d $st/usr/lib64 ]] || die "rootfs lacks a path bwrap binds"
  chroot "$st" useradd --uid 1000 --user-group --no-create-home --home-dir /work --shell /usr/sbin/nologin agent && chroot "$st" passwd -q -l root
  install -d -o 0 -g 0 -m 0755 "$st/opt/harness" "$st/etc/agentbox" "$st/usr/local/bin" "$st/usr/local/lib/agentbox" "$st/work"
  if [[ -n $HARNESS_DIR ]]; then cp -a -- "$HARNESS_DIR"/. "$st/opt/harness/"; chown -hR 0:0 "$st/opt/harness"; chmod -R go-w "$st/opt/harness"; fi
  printf '%s\n' "$HARNESS_CMD" > "$st/etc/agentbox/cmd"
  # Build and check the filter with the guest's own libseccomp, then remove Python.
  chroot "$st" python3 - /etc/agentbox/seccomp.bpf "$PROFILE" < <(gen_filter) || die "seccomp filter build or verification failed"
  v=$(stat -c %s "$st/etc/agentbox/seccomp.bpf"); (( v > 0 && v % 8 == 0 )) || die "seccomp.bpf has a bad size ($v)"
  # Mark the Python packages as automatically installed, except any that
  # EXTRA_PKGS names. Autoremove then keeps only what EXTRA_PKGS still needs.
  v=$(chroot "$st" dpkg-query -W -f '${Package}\n' | grep -E '^(lib)?python3' | grep -vxF -e "${EXTRA_PKGS//,/$'\n'}" || true)
  [[ -z $v ]] || chroot "$st" apt-mark auto $v > /dev/null
  chroot "$st" apt-get purge -y -qq -o Dpkg::Use-Pty=0 --autoremove python3-seccomp > /dev/null
  ! chroot "$st" dpkg-query -W python3-seccomp > /dev/null 2>&1 || die "python3-seccomp still installed"
  gen_init > "$st/agent-init"; gen_launch > "$st/usr/local/bin/agent-launch"; gen_selftest > "$st/usr/local/bin/agent-selftest"
  for v in "$st/agent-init" "$st/usr/local/bin/agent-launch" "$st/usr/local/bin/agent-selftest"; do sh -n "$v" || die "syntax error in $v"; done
  install -m 0755 "$IMG/ll-sandboxer" "$st/usr/local/bin/ll-sandboxer"; install -m 0644 "$IMG/kver" "$st/usr/local/lib/agentbox/kver"
  find "$st" -xdev -perm /6000 -type f -exec chmod ug-s {} +
  : > "$st/etc/resolv.conf"; printf '127.0.0.1 localhost\n::1 localhost\n' > "$st/etc/hosts"; echo sandbox > "$st/etc/hostname"
  chmod 0644 "$st/etc/resolv.conf" "$st/etc/hosts" "$st/etc/hostname" "$st/etc/agentbox/cmd" "$st/etc/agentbox/seccomp.bpf"
  chmod 0755 "$st/agent-init" "$st/usr/local/bin/agent-launch" "$st/usr/local/bin/agent-selftest"
  for v in var/cache/apt var/lib/apt/lists usr/share/doc usr/share/man; do rmrf "$st/$v"; done
  v=$(( $(du -sm "$st" | cut -f1) * 5 / 4 + 128 ))
  # No journal. A read-only root never needs one, and ext4 cannot replay one on a read-only disk.
  rm -f "$IMG/root.ext4.new"; truncate -s "${v}M" "$IMG/root.ext4.new"; mkfs.ext4 -q -F -L agentroot -O ^has_journal -E root_owner=0:0 -d "$st" "$IMG/root.ext4.new"
  chown 0:0 "$IMG/root.ext4.new"; chmod 0444 "$IMG/root.ext4.new"
  mv -f "$IMG/root.ext4.new" "$IMG/root.ext4"   # running VMs keep the old file through their hard links
  printf '%s\n' "$key" > "$IMG/root.ext4.key"; rmrf "$st"
}

gen_allowlist() { cat <<'EOF'
# Hosts the egress proxy should allow, one per line. A CONNECT request names
# only a host and port, so paths cannot be filtered. agentbox does not enforce
# this list. The proxy on EGRESS must.
#
# Claude Code. Interactive mode checks platform.claude.com before it starts.
api.anthropic.com
platform.claude.com
#
# claudish through OpenRouter or MiniMax
#openrouter.ai
#api.minimax.io
EOF
}

build_all() {
  # Mode 0711 on BASE and out/ lets VM_UID reach its extraction directory.
  install -d -o 0 -g 0 -m 0711 "$BASE" "$BASE/out"
  install -d -o 0 -g 0 -m 0700 "$BASE/bin" "$BASE/dl" "$BASE/src" "$BASE/stage" "$BASE/run" "$BASE/keep" "$BASE/jail"
  install -d -o 0 -g 0 -m 0755 "$IMG"
  # Written once. Later runs keep the operator's edits.
  [[ -e $BASE/egress-allowlist ]] || { gen_allowlist > "$BASE/egress-allowlist"; chmod 0644 "$BASE/egress-allowlist"; }
  exec 8> "$BASE/build.lock"; flock 8; build_firecracker; build_kernel; build_rootfs; exec 8>&-
}

# ---- One run -----------------------------------------------------------------
set_paths() { J=$BASE/jail/firecracker/$ID/root CG=/sys/fs/cgroup/agentbox/$ID RCG=/sys/fs/cgroup/agentbox/$ID-relay; }

cg_kill() {  # kill every process in cgroup DIR and wait until it is empty
  [[ -e $1/cgroup.kill ]] || return 0; echo 1 > "$1/cgroup.kill"
  for _ in {1..50}; do grep -qx 'populated 0' "$1/cgroup.events" && return 0; sleep 0.1; done
  warn "processes remain in $1"
}

mk_work() {  # the workspace image, built from trusted input and never mounted on the host
  local img=$J/work.ext4 keep=$BASE/keep/work.ext4 st=$BASE/stage/work-$ID
  if [[ $KEEP_WORK == 1 && -f $keep ]]; then
    [[ -z $WORKSPACE_SRC ]] || die "--workspace conflicts with the kept workspace in $keep"
    mv -- "$keep" "$img"; info "re-attaching kept workspace"
  else
    rmrf "$st"; mkdir "$st"
    [[ -z $WORKSPACE_SRC ]] || cp -a -- "$WORKSPACE_SRC"/. "$st"/
    chown -hR 1000:1000 "$st"; truncate -s "$WORK_SIZE" "$img"
    mkfs.ext4 -q -F -L agentwork -E root_owner=1000:1000 -d "$st" "$img"; rmrf "$st"
  fi
  chown "$VM_UID:$VM_UID" "$img"; chmod 0600 "$img"
}

mk_secrets() {  # NAME=value lines on a small read-only disk that only this VM can open
  local st=$BASE/stage/secrets-$ID p v
  rmrf "$st"; mkdir "$st"; : > "$st/env"
  for p in "${SECRETS[@]}"; do
    v=$(<"${p#*=}"); [[ -n $v && $v != *[$'\n\r']* ]] || die "secret ${p%%=*} must be one non-empty line"
    printf '%s=%s\n' "${p%%=*}" "$v" >> "$st/env"
  done
  truncate -s 1M "$J/secrets.ext4"; mkfs.ext4 -q -F -O ^has_journal -E root_owner=0:0 -d "$st" "$J/secrets.ext4"; rmrf "$st"
  chown "$VM_UID:$VM_UID" "$J/secrets.ext4"; chmod 0600 "$J/secrets.ext4"
}

# debugfs reads the image as VM_UID with no network, and Landlock limits its
# writes to the output directory. The host kernel never parses the image.
extract() {
  local img=$J/work.ext4 tmp=$BASE/out/$ID keep=$BASE/keep/work.ext4 ll=()
  [[ -e $img || -L $img ]] || return 0
  # The VMM owns the chroot and can rename or replace files in it. Accept only
  # a regular file it owns with one link, so root never opens or moves
  # anything else (such as the shared root image).
  [[ -f $img && ! -L $img && $(stat -c '%u %h' -- "$img") == "$VM_UID 1" ]] || { warn "$img was replaced. Nothing extracted"; return 1; }
  mkdir "$tmp"; chown "$VM_UID:$VM_UID" "$tmp"
  [[ $(< /sys/kernel/security/lsm) != *landlock* ]] || ll=(env LL_FS_RO=/ LL_FS_RW="$tmp" "$IMG/ll-sandboxer")
  # Root opens the image as fd 3. VM_UID could not walk the root-only directories above it.
  unshare --net -- setpriv --reuid="$VM_UID" --regid="$VM_UID" --clear-groups --no-new-privs -- "${ll[@]}" \
    debugfs -R "rdump / $tmp" /proc/self/fd/3 3< "$img" 2>&1 | grep -v 'while changing ownership\|^debugfs [0-9]\|^Hint: \|^Executing the sandboxed' >&2 || true
  # Every image starts with lost+found. Without it, count the extraction as failed and keep the image.
  if [[ ! -d $tmp/lost+found ]]; then
    keep=$BASE/keep/failed.$ID.ext4; chown 0:0 "$img"; mv -- "$img" "$keep"
    warn "workspace extraction failed. The image is kept at $keep"; return 1
  fi
  rmdir "$tmp/lost+found" 2> /dev/null || true
  find "$tmp" -mindepth 1 \( -type l -o -perm /6000 -o -name '*[[:cntrl:]]*' \) -print0 |
    while IFS= read -r -d '' f; do printf 'WARN: suspicious entry in output: %q\n' "${f#"$tmp"/}" >&2; done
  chown -hR "${SUDO_UID:-0}:${SUDO_GID:-0}" "$tmp"
  if [[ -n $OUT ]] && mv -T -- "$tmp" "$OUT"; then tmp=$OUT; fi
  info "workspace extracted to $tmp"
  info "treat it as hostile: use git -c core.hooksPath=/dev/null -c core.fsmonitor=false, and do not run its build scripts outside a sandbox"
  [[ $KEEP_WORK == 1 ]] || return 0
  [[ ! -e $keep ]] || { keep=$BASE/keep/work.$ID.ext4; warn "a kept workspace already exists; saving this one as $keep"; }
  chown 0:0 "$img"; mv -- "$img" "$keep"
}

teardown() {
  set +e; trap - EXIT; trap '' INT TERM HUP  # an interrupt must not cut cleanup short
  [[ ! -d $BASE/stage/secrets-$ID ]] || rmrf "$BASE/stage/secrets-$ID"
  cg_kill "$CG"; cg_kill "$RCG"
  [[ -z ${SAVED_TTY:-} ]] || stty "$SAVED_TTY"
  [[ -z ${TMUX_CLIP:-} ]] || tmux -S "${TMUX%%,*}" set-option -s set-clipboard "$TMUX_CLIP"
  extract
  rmdir "$CG" "$RCG" 2> /dev/null; ip netns del "$ID" 2> /dev/null; [[ ! -d $J ]] || rmrf "$J"
  rmdir "$BASE/jail/firecracker/$ID" "$BASE/run/uid.$VM_UID" 2> /dev/null; rm -f -- "$BASE/run/$ID.lock"
}

vm_json() { cat <<EOF
{
  "boot-source": {"kernel_image_path": "/vmlinux", "boot_args": "$1"}, "drives": [
    {"drive_id": "root", "path_on_host": "/root.ext4", "is_root_device": true, "is_read_only": true, "io_engine": "Sync"},
    {"drive_id": "work", "path_on_host": "/work.ext4", "is_root_device": false, "is_read_only": false, "io_engine": "Sync",
     "rate_limiter": {"bandwidth": {"size": 104857600, "refill_time": 1000}, "ops": {"size": 5000, "refill_time": 1000}}},
    {"drive_id": "secrets", "path_on_host": "/secrets.ext4", "is_root_device": false, "is_read_only": true, "io_engine": "Sync"}],
  "machine-config": {"vcpu_count": $VCPUS, "mem_size_mib": $MEM_MIB, "smt": false, "track_dirty_pages": false, "huge_pages": "None"},
  "vsock": {"guest_cid": 3, "uds_path": "/v.sock"}, "entropy": {}
}
EOF
}

host_checks() {  # the running VMM must be jailed and filtered on every thread
  local t
  WHY="the VMM exited before the checks passed"; [[ -e /proc/$PID ]] || return 1
  # In the jailer's mount namespace the exe path is /firecracker. -ef compares the inode.
  WHY="exe is $(readlink "/proc/$PID/exe")"; [[ /proc/$PID/exe -ef $J/firecracker ]] || return 1
  WHY="cgroup is $(<"/proc/$PID/cgroup")"; grep -qx "0::/agentbox/$ID" "/proc/$PID/cgroup" || return 1
  WHY="netns is the host's"; [[ $(readlink "/proc/$PID/ns/net") != "$(readlink /proc/1/ns/net)" ]] || return 1
  for t in /proc/"$PID"/task/*/status; do
    WHY="thread ${t%/status}: $(grep -E '^(Name|Uid|Seccomp):' "$t" | tr -s '\t\n' '  ')"
    grep -Eq "^Uid:\s+$VM_UID\s+$VM_UID\s+$VM_UID\s+$VM_UID$" "$t" && grep -Eq '^Seccomp:\s+2$' "$t" || return 1
  done
}

cmd_run() {
  local mode=$1 rows=50 cols=200 u log="" fpid="" cgargs=() jail
  preflight "$mode"
  [[ $mode == selftest || -n $HARNESS_CMD ]] || die "set HARNESS_CMD (the harness command line inside the sandbox)"
  [[ $mode == selftest || -n ${TMUX:-} || $I_ACCEPT_TERMINAL_RISK == 1 ]] || die "run inside tmux (sudo --preserve-env=TMUX,TMUX_PANE ...) or set I_ACCEPT_TERMINAL_RISK=1"
  build_all
  ID=agentbox-$(od -An -N4 -tx1 /dev/urandom | tr -d ' \n') VM_UID=""
  for _ in {1..100}; do
    u=$(shuf -i 900000-999999 -n 1)
    getent passwd "$u" > /dev/null || getent group "$u" > /dev/null && continue
    mkdir "$BASE/run/uid.$u" 2> /dev/null || continue   # mkdir is atomic, so two runs cannot claim the same uid
    [[ -z $(find "$BASE" -xdev -uid "$u" -print -quit) ]] && { VM_UID=$u; break; }
    rmdir "$BASE/run/uid.$u"
  done
  [[ -n $VM_UID ]] || die "could not allocate a VM uid"
  set_paths
  (set -o noclobber; printf '%s %s\n' "$$" "$VM_UID" > "$BASE/run/$ID.lock") || die "lock $ID exists"
  trap teardown EXIT; trap 'exit 130' INT TERM HUP
  info "run $ID (VM uid $VM_UID); stop it with: $0 stop $ID"
  ip netns add "$ID"; install -d -m 0755 /sys/fs/cgroup/agentbox
  echo "+cpu +memory +pids" > /sys/fs/cgroup/cgroup.subtree_control
  echo "+cpu +memory +pids" > /sys/fs/cgroup/agentbox/cgroup.subtree_control
  mkdir "$RCG"; mkdir -p "$J"; ln -- "$IMG/vmlinux" "$J/vmlinux"; ln -- "$IMG/root.ext4" "$J/root.ext4"; mk_work; mk_secrets
  if [[ -t 0 ]]; then read -r rows cols < <(stty size) && SAVED_TTY=$(stty -g); fi
  [[ $rows =~ ^[0-9]+$ && $cols =~ ^[0-9]+$ ]] || { rows=50; cols=200; }
  # Firecracker appends "root=/dev/vda ro" itself.
  vm_json "console=ttyS0 reboot=k panic=1 nomodule i8042.noaux i8042.nomux i8042.dumbkbd quiet loglevel=1 init=/agent-init AGENT_MODE=$mode AGENT_ROWS=$rows AGENT_COLS=$cols AGENT_MEM=$(( MEM_MIB - 256 )) AGENT_PIDS=$(( 128 + 96 * MAX_SUBAGENTS )) AGENT_CPU=$(( VCPUS * 95000 )) AGENT_MAXCONN=$MAX_CONN AGENT_PROFILE=$PROFILE AGENT_TCP_BIND=$LL_TCP_BIND_EXTRA AGENT_TCP_CONNECT=$LL_TCP_CONNECT_EXTRA" > "$J/vm.json"
  chmod 0444 "$J/vm.json"
  # The host relay gets its own cgroup so teardown can kill it and its children.
  ( echo "$BASHPID" > "$RCG/cgroup.procs"
    exec socat "UNIX-LISTEN:$J/v.sock_3128,fork,unlink-early,user=$VM_UID,mode=600,max-children=$MAX_CONN,su=nobody" \
      "TCP:$EGRESS" < /dev/null > /dev/null 2>&1 ) &
  disown  # teardown kills it through its cgroup, and bash would report that as "Killed"
  for _ in {1..50}; do [[ -S $J/v.sock_3128 ]] && break; sleep 0.1; done; [[ -S $J/v.sock_3128 ]] || die "host relay did not start"
  if [[ -n ${TMUX:-} ]]; then  # set-clipboard is server-wide. Teardown restores it.
    TMUX_CLIP=$(tmux -S "${TMUX%%,*}" show-options -sv set-clipboard); tmux -S "${TMUX%%,*}" set-option -s set-clipboard off
    tmux -S "${TMUX%%,*}" set-option -p -t "${TMUX_PANE:?TMUX_PANE not set}" allow-passthrough off
  fi
  info "never paste harness output into a host shell"
  [[ ! -f /sys/fs/cgroup/agentbox/memory.swap.max ]] || cgargs+=(--cgroup memory.swap.max=0)
  jail=("$BASE/bin/jailer" --id "$ID" --exec-file "$BASE/bin/firecracker" --uid "$VM_UID" --gid "$VM_UID"
    --chroot-base-dir "$BASE/jail" --netns "/var/run/netns/$ID" --new-pid-ns --cgroup-version 2 --parent-cgroup agentbox
    --cgroup "memory.max=$(( (MEM_MIB + 256) * 1048576 ))" "${cgargs[@]}" --cgroup pids.max=64
    --cgroup "cpu.max=$(( VCPUS * 100000 )) 100000" --resource-limit no-file=256
    --resource-limit "fsize=$(( $(stat -c %s "$J/work.ext4") + 1 ))" -- --config-file /vm.json --no-api --level Error)
  # The jailer exits once Firecracker starts in its own PID namespace, so the
  # wait loop below watches the VM's cgroup instead.
  # --level Error keeps Firecracker's own log lines off the harness's terminal.
  if [[ $mode == selftest ]]; then
    log=$BASE/run/$ID.console; "${jail[@]}" > >(tee "$log"); fpid=$!
  elif [[ $FILTER_OUTPUT == 1 ]]; then  # keep colour codes (CSI ... m) and drop every other control byte
    "${jail[@]}" > >(sed -u -e 's/\x01//g' -e 's/\x1b\(\[[0-9;]*m\)/\x01\1/g' -e 's/[\x02-\x08\x0b\x0c\x0e-\x1f\x7f]//g' \
      -e 's/\xc2[\x80-\x9f]//g' -e 's/\x01/\x1b/g'); fpid=$!
  else "${jail[@]}"; fi
  for _ in {1..50}; do [[ -s $J/firecracker.pid ]] && break; sleep 0.1; done
  PID=$(<"$J/firecracker.pid"); [[ $PID =~ ^[0-9]+$ ]] || die "no Firecracker PID"  # written without a newline
  for _ in {1..50}; do host_checks && break; sleep 0.1; done; host_checks || die "host check on the VMM failed: $WHY"
  local deadline=$(( SECONDS + RUNTIME_S ))
  while grep -qx 'populated 1' "$CG/cgroup.events" 2> /dev/null; do
    (( SECONDS < deadline )) || { warn "MAX_RUNTIME reached, killing $ID"; break; }
    sleep 1
  done
  cg_kill "$CG"; [[ -z $fpid ]] || wait "$fpid" 2> /dev/null || true
  [[ $mode == selftest ]] || return 0
  grep -q '^AGENTBOX-SELFTEST-PASS' "$log" && ! grep -q '^FAIL' "$log" || die "self-test FAILED (console log: $log)"
  info "self-test passed"; rm -f -- "$log"
}

cmd_stop() {
  local owner
  [[ ${1:-} =~ ^agentbox-[0-9a-f]{8}$ ]] || die "usage: $0 stop agentbox-XXXXXXXX"
  ID=$1; set_paths
  read -r owner VM_UID < "$BASE/run/$ID.lock" && [[ $owner =~ ^[0-9]+$ && $VM_UID =~ ^[0-9]+$ ]] || die "no valid lock for $ID"
  cg_kill "$CG"
  for _ in {1..20}; do [[ -e $BASE/run/$ID.lock ]] || { info "stopped $ID"; return 0; }; sleep 0.5; done
  ! kill -0 "$owner" 2> /dev/null || die "run $ID (pid $owner) did not finish its teardown"
  teardown; info "stopped $ID and cleaned up after its dead owner"
}

main() {
  local cmd=${1:-} usage="usage: $0 build | run [--workspace DIR] [--keep-work] [--out DIR] [--secret NAME=FILE]... | selftest | stop ID"
  (( $# )) && shift
  case $cmd in
    run) while (( $# )); do
           case $1 in
             --workspace) WORKSPACE_SRC=${2:?--workspace needs a directory}; shift 2;;
             --out) OUT=${2:?--out needs a path}; shift 2;;
             --keep-work) KEEP_WORK=1; shift;;
             --secret) SECRETS+=("${2:?--secret needs NAME=FILE}"); shift 2;;
             *) die "$usage";;
           esac
         done;;
    build|selftest) (( $# == 0 )) || die "$usage";; stop) ;; *) die "$usage";;
  esac
  validate
  case $cmd in build) preflight build; build_all; info "build complete";; run|selftest) cmd_run "$cmd";; stop) cmd_stop "$@";; esac
}

# Sourcing the script defines its functions without running anything.
[[ ${BASH_SOURCE[0]} != "$0" ]] || main "$@"
```
