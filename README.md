# k9s-plugins

A collection of useful [k9s](https://k9scli.io) plugins. Each plugin is a
self-contained YAML file in [`plugins/`](plugins/) that you can drop into your
k9s configuration.

## Plugins

| Plugin | Key | Scope | Description |
| ------ | --- | ----- | ----------- |
| [`secret-decode-certs`](plugins/secret-decode-certs.yaml) | `Shift-C` | `secrets` | Show subject, issuer, validity and SANs of every certificate stored in a Secret |
| [`secret-decode-brotli`](plugins/secret-decode-brotli.yaml) | `Shift-B` | `secrets` | Decompress and show brotli-compressed entries of a Secret |
| [`blame`](plugins/blame.yaml) | `Shift-M` | `all` | Show who last modified each field of the selected resource (via `managedFields`) |
| [`node-shell`](plugins/node-shell.yaml) | `Shift-H` | `nodes` | Open a root shell on the selected node using a configurable (e.g. signed) image |
| [`gardener-controlplane-split`](plugins/gardener-controlplane-split.yaml) | `Shift-Y` | `all` | Open the control plane of a Gardener shoot (or vice versa) in a new k9s in a split iTerm2 pane |
| [`gardener-shell-split`](plugins/gardener-shell-split.yaml) | `Shift-T` | `all` | Open a shell at the current `gardenctl` target in a split iTerm2 pane |

### secret-decode-certs

Highlight a Secret in the `:secrets` list and press `Shift-C`. The plugin walks
over all entries in `.data` and picks those containing a PEM
`BEGIN CERTIFICATE` block. Bundles with several certificates (e.g. a CA chain)
are split, and for each certificate it shows the subject, issuer, validity
dates and Subject Alternative Names in `less`. Entries that don't contain
certificates are skipped.

Example output:

```
=== tls.crt
--- certificate 1
subject=CN = example.com
issuer=CN = Example CA
notBefore=Nov  4 11:37:28 2026 GMT
notAfter=Dec  4 11:37:28 2026 GMT
X509v3 Subject Alternative Name:
    DNS:example.com, DNS:www.example.com, IP Address:10.0.0.1
```

**Requires:** `kubectl`, `jq`, `awk`, `base64`, `less`, and an `openssl` that
supports `x509 -ext` (OpenSSL 1.1.1 or newer). Note that the `openssl` shipped
with macOS is LibreSSL and doesn't support `-ext`; install OpenSSL
(e.g. via Homebrew) and make sure it comes first in your `PATH`.

### secret-decode-brotli

Highlight a Secret in the `:secrets` list and press `Shift-B`. The plugin
tries to decompress every entry in `.data` as brotli. Entries that decompress
to something non-empty are shown in `less`, labelled `(brotli)`. If the content
is JSON it is pretty-printed, otherwise it is shown as-is. All other entries are
skipped.

Brotli has no magic bytes, so there is no header to check. Detection works by
attempting decompression, which means that an entry which isn't brotli is
skipped because decompression fails, not because it was recognised. Very short
or unusual values could in theory decompress by accident.

**Requires:** `kubectl`, `jq`, `base64`, `brotli`, `less`.

### blame

Highlight any resource in a list view and press `Shift-M`. The plugin runs
[`kubectl-blame`](https://github.com/knight42/kubectl-blame), which annotates
every line of the resource's YAML with the manager and time of its last change
(from `.metadata.managedFields`), and shows the result in `less`:

```
kubectl-client-side-apply (Update 34d)   a: "1"
argocd-controller         (Update 27h)   b: "2"
```

This is an improved version of the
[upstream k9s plugin](https://github.com/derailed/k9s/blob/master/plugins/blame.yaml):
variables are quoted, `-n` is omitted for cluster-scoped resources, the API
group is passed (`deployments.apps`), and views without a selected resource
(e.g. containers) show a message instead of an error. The shortcut is
`Shift-M` instead of `b`, because plain `b` is already bound by k9s in the
service and port-forward views.

**Requires:** `kubectl-blame` (`kubectl krew install blame`), `less`.

### node-shell

Highlight a node in the `:nodes` list and press `Shift-H`. After a
confirmation, the plugin runs
[`kubectl node-shell`](https://github.com/kvaps/kubectl-node-shell), which
starts a privileged pod on that node, drops you into a root shell in the node's
namespaces and deletes the pod when you exit. It is equivalent to:

```sh
KUBECTL_NODE_SHELL_IMAGE=<image> kubectl node-shell --context <ctx> -n kube-system <node>
```

k9s ships its own node shell (`s`), but it is behind the `nodeShell` feature
gate and uses the image from the `shellPod` section of the k9s config. This
plugin sets the image explicitly, which is useful when the cluster only admits
signed images. The default is the Gardener `ops-toolbelt` image; override it and
the pod namespace with environment variables set before starting k9s:

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `KUBECTL_NODE_SHELL_IMAGE` | Gardener `ops-toolbelt:latest` | Image of the shell pod |
| `K9S_NODE_SHELL_NAMESPACE` | `kube-system` | Namespace of the shell pod |

The plugin is marked `dangerous`, so k9s doesn't run it in read-only mode.

**Requires:** `kubectl`, `kubectl-node-shell` (`kubectl krew install node-shell`), `jq`.

### gardener-controlplane-split

In Gardener, the control plane of a shoot runs in the namespace
`shoot--<project>--<shoot>` of the seed. `gardenctl` switches between the two
with `gardenctl target control-plane` (`gtc`) and
`gardenctl target unset control-plane` (`gtc-`). Press `Shift-Y` in k9s, in any
view, to get the same switch in a new k9s in a split pane, without losing your
current k9s.

Where it goes depends on the namespace of the highlighted row (in the
`:namespaces` view: the highlighted namespace itself), because that tells what
you are looking at:

| Highlighted namespace | `gardenctl` targets | New pane |
| --------------------- | ------------------- | -------- |
| `shoot--<project>--<shoot>` | anything (seed, shoot, control plane) | the **shoot** `<project>/<shoot>` |
| any other, or none (e.g. a node) | a shoot | the shoot's **control plane**, k9s starting in `shoot--<project>--<shoot>` |
| any other, or none | a control plane | the **shoot** of that control plane |
| any other, or none | only a seed | nothing to switch, the plugin says so |

The first row is what makes this work on seeds: a seed hosts many shoots, and
the namespace says which one you mean. This includes a shoot that is itself a
seed (managed seed) and hosts other shoots. When no namespace helps, the
`gardenctl` target decides.

`gardenctl` keeps one target per terminal session (`GCTL_SESSION_ID`, or else
`TERM_SESSION_ID`), and every iTerm2 pane is its own session, so the new pane
starts without a target. The plugin reads the current target with
`gardenctl target view`, splits the pane k9s runs in and types the equivalent of

```sh
gardenctl target --garden <garden> --project <project> --shoot <shoot> [--control-plane]
eval "$(gardenctl kubectl-env bash)"
k9s [-n shoot--<project>--<shoot>]
```

into it. The namespace is passed explicitly because k9s remembers the last used
namespace per context. Shoots that `gardenctl` addresses via a seed instead of a
project are handled too, but then the control plane namespace can't be derived
and k9s starts in the namespace from the kubeconfig.

If k9s isn't running against a cluster targeted by `gardenctl`, there is nothing
to switch, and the plugin says so.

The split is iTerm2's "Split Horizontally" (horizontal divider, new pane below).
For side-by-side panes change `split horizontally` to `split vertically` in the
AppleScript inside the plugin file. The access level (admin/viewer) of the new
pane is `gardenctl`'s default, not the one of the pane you came from. The first
time you use it, macOS asks whether iTerm2 may control iTerm2.

**Requires:** iTerm2 on macOS, `gardenctl`, `jq`, `osascript`, `k9s`.

### gardener-shell-split

Press `Shift-T` (for terminal) in k9s, in any view, to get a shell in a split pane with
`kubectl` pointing at the cluster k9s is showing: the garden, a seed, a shoot or
a shoot's control plane, whatever `gardenctl` currently targets.

It is the shell counterpart to `gardener-controlplane-split`: the same split and
the same replaying of the target, but it doesn't switch between shoot and
control plane, and it types the commands into your own interactive shell instead
of starting k9s:

```sh
gardenctl target --garden <garden> [--project <project> | --seed <seed>] [--shoot <shoot> [--control-plane]]
eval "$(gardenctl kubectl-env <shell>)"
```

Why not just a shell started from k9s, like the
[`current-ctx-terminal`](https://github.com/derailed/k9s/blob/master/plugins/current-ctx-terminal.yaml)
plugin bundled with k9s? Such a shell shares the `gardenctl` session with the
suspended k9s, so a `gardenctl target` in it would also move the target of that
k9s. The new pane is its own session. And since the kubeconfig that `gardenctl`
provides has a single context, there is no `kubectl config use-context` to
write into your kubeconfig.

The same notes as for `gardener-controlplane-split` apply to the split direction,
the access level and the macOS permission prompt. Supported shells are bash, zsh
and fish, taken from `$GCTL_SHELL` (which `gardenctl`'s rc file exports) or else
`$SHELL`.

**Requires:** iTerm2 on macOS, `gardenctl`, `jq`, `osascript`.

## Shortcuts

Shortcuts used here: `Shift-B` (brotli), `Shift-C` (certs), `Shift-H`
(node-shell), `Shift-M` (blame), `Shift-T` (gardener-shell-split),
`Shift-Y` (gardener-controlplane-split). In k9s v0.51.0 none of them is bound by a
built-in view where these plugins apply.
(`Shift-G`, the obvious choice for Gardener, is not available: it is "Goto
Bottom".) Check before adding a plugin: k9s skips a plugin whose key is already
taken and shows `Plugins load failed!` instead (unless the plugin sets
`override: true`). Plugins from other collections, such as the ones bundled in
the k9s repo, may use the same keys. For example, `argocd.yaml` and
`kubectl-get-in-shell.yaml` both use `Shift-B`, `eks-node-viewer.yaml` uses
`Shift-X` on nodes, `flux.yaml` and `carvel.yaml` use `Shift-T` on their
resources (clashing with `gardener-shell-split`), and `argocd.yaml` uses
`Shift-Y` on applications (clashing with `gardener-controlplane-split`). The Gardener
plugins apply to all views, so in those views you can't install both.

## Limitations

k9s only binds plugin shortcuts in list views (and the xray tree), not inside a
resource's YAML, describe or decode view. Use the shortcuts from the list.
Plugins also only run while a row is highlighted: on an empty list k9s ignores
the key press.

## Installation

k9s loads plugin files from a `plugins` directory next to its config, so no
YAML merging is needed (see the
[k9s plugin documentation](https://k9scli.io/topics/plugins/) for details on
how k9s discovers plugins). Where that directory is depends on your platform and
your `XDG_*` settings; run `k9s info` and look at the directory of the
`Plugins:` entry (the `plugins/` directory lives next to `plugins.yaml`).

Typical locations:

- Linux: `~/.config/k9s/plugins/`
- macOS: `~/Library/Application Support/k9s/plugins/` (or
  `$XDG_CONFIG_HOME/k9s/plugins/` if `XDG_CONFIG_HOME` is set)

Then either copy or symlink the plugin(s) you want. Symlinks make it easy to
pick up updates with a `git pull`:

```sh
git clone https://github.com/voelzmo/k9s-plugins.git

# macOS (without XDG_CONFIG_HOME); on Linux use "${XDG_CONFIG_HOME:-$HOME/.config}/k9s/plugins"
K9S_PLUGIN_DIR="$HOME/Library/Application Support/k9s/plugins"

mkdir -p "$K9S_PLUGIN_DIR"
ln -s "$PWD/k9s-plugins/plugins/secret-decode-certs.yaml" "$K9S_PLUGIN_DIR/"
```

Restart k9s afterwards. If you'd rather keep everything in a single
`plugins.yaml`, paste the content of a plugin file under a top-level `plugins:`
key.

## Adding a plugin

1. Create `plugins/<plugin-name>.yaml`. The top-level key is the plugin name
   (no `plugins:` wrapper), for example:

   ```yaml
   my-plugin:
     shortCut: Shift-X
     description: What it does
     scopes:
       - pods
     command: bash
     background: false
     args:
       - -c
       - echo "$NAMESPACE/$NAME"
   ```

2. Add a comment at the top of the file listing its external requirements.
3. Pick a `shortCut` that doesn't clash with k9s built-ins or the other plugins
   listed above.
4. Add a row to the table in this README.

See the [k9s plugin documentation](https://k9scli.io/topics/plugins/) for all
available fields and variables (`$NAMESPACE`, `$NAME`, `$CONTEXT`, ...).
