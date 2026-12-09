# nur

Prebuilt release binaries packaged for Nix. Each package under `pkgs/` is
written by [GoReleaser](https://goreleaser.com) when its project cuts a
release, and downloads the same archive the GitHub release ships.

| Package       | Project                                                                                   |
| ------------- | ----------------------------------------------------------------------------------------- |
| `parse-dmarc` | [Parse DMARC](https://github.com/dmarcguardhq/parse-dmarc), our open-source report parser |

```sh
# run it without installing
nix run github:dmarcguardhq/nur#parse-dmarc -- --version

# or add it to a profile
nix profile install github:dmarcguardhq/nur#parse-dmarc
```

Without flakes:

```nix
let
  nur = import (builtins.fetchTarball "https://github.com/dmarcguardhq/nur/archive/main.tar.gz") { };
in
nur.parse-dmarc
```

Homebrew users: `brew install dmarcguardhq/tap/parse-dmarc`.
