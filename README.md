# Claude_Fedora_Installer

Convert an official Claude Desktop **amd64 DEB** into an **x86_64 RPM** for
Fedora/Nobara. Uses `rpmbuild` directly, with the packaging approach used for
the earlier working Nobara conversion. No Alien, Ruby, or Python dependencies.

## Requirements

Python 3.11+ and Fedora/Nobara build tools:

```sh
sudo dnf install python3 curl dpkg rpm-build
```

Run the converter as your normal user. Allow roughly 3 GB free for the downloaded
DEB, extracted application, build output, and final RPM. Workspaces are retained
for inspection; repeated builds consume additional space.

## Build

```sh
./claude-fedora-installer 'https://downloads.claude.ai/releases/linux/x64/18.19841.1/Claude-8de9990d09702d40816f7eba4cbf8cdb52d52f5b.deb'
```

Or pass an existing download:

```sh
./claude-fedora-installer ~/Downloads/claude-desktop_amd64.deb
```

Future releases use the same command with their new official URL. Version comes
from DEB metadata; no script edits are needed for normal numeric release versions.
This tool does not discover updates automatically.

Options:

- `--sha256 HEX`: verify an independently obtained DEB checksum before building.
- `--release 2.local`: increment the RPM release when rebuilding the same version.
- `--output-dir PATH`: final artifacts (default: this repository's `dist/`).
- `--work-dir PATH`: retained workspaces (default: this repository's `build/`).
  Use this to place large temporary files on another drive. Its path must contain
  only letters, digits, `/`, `.`, `_`, and `-` because RPM expands it in scripts.

Downloads require HTTPS and start at `downloads.claude.ai`; HTTPS redirects are
allowed for CDN delivery. Only use trusted official DEBs as local inputs.
Checksums recorded by the converter identify its inputs and outputs; they are
not an Anthropic signature or independent proof of authenticity.

## Results and installation

`dist/` receives the RPM, a `.rpm.sha256` checksum, and a `.rpm.json` build record.
Each `build/claude-*/` holds the source snapshot, generated spec, build log, and RPM.
Existing output RPMs are never overwritten. The command prints an installation
command; installation is a separate manual step:

```sh
sudo dnf install ./dist/claude-desktop-18.19841.1-1.local.fc44.x86_64.rpm
```

DNF upgrades the existing `claude-desktop` package when the incoming version is
newer. The Fedora dist suffix follows the build machine. Build on the target
distribution. Quit Claude yourself before installing, then launch it yourself.
The converter does not start, stop, or install Claude and does not touch profiles.

## Packaging decisions

- Keep upstream application binaries and launcher intact; retain the Electron
  sandbox helper as root-owned mode 4755 in the RPM.
- Translate Debian dependencies to Fedora package names in the spec.
- Refuse unknown required Debian dependencies or changed version constraints so
  future dependency changes require review rather than being silently omitted.
- Package the MIME registration and, when present, GNOME search-provider files
  and the `ccd` launcher link. RPM owns their upgrade/removal lifecycle.
- Omit Debian lintian metadata and never execute Debian maintainer scripts.
  APT repositories, unattended-upgrade configuration, and Ubuntu AppArmor policy
  are not appropriate to this Fedora conversion.
- Refresh desktop, MIME, and icon caches on installation/removal.
- Preserve vendor binaries without stripping or auto-generated library provides.

This is a local community repackaging tool, not an official Anthropic RPM or a
general-purpose DEB converter. Successful packaging does not prove every Claude
feature (including Cowork virtualization) works on Fedora. The proprietary
application is downloaded separately and is not committed to this repository.

## Validation

The converter checks input identity, architecture, dependency mappings, optional
source checksum, build exit status, output identity and RPM digests. The initial
validation builds the supplied 18.19841.1 release and inspects the resulting RPM;
it does not launch the desktop application.

Validated on Nobara 44 with `18.19841.1`: URL download and RPM build succeeded,
RPM digests and the exported SHA-256 passed, and the installed-file manifest
preserves the root-owned SUID sandbox and MIME/GNOME registrations. A deliberate
DEB checksum mismatch was rejected before building. This release does not
actually contain `resources/bin/ccd`; that integration is conditional for releases
that do. Installation and desktop runtime behavior were not tested.
