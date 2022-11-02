## Python

### installation of poetry with py > 3.8 fails

```nix
{ pkgs ? import <nixpkgs> {} }:

let
  python = let
    packageOverrides = self: super: {
      cheroot = super.cheroot.overridePythonAttrs(old: rec {
          disabledTestPaths = old.disabledTestPaths ++ ["cheroot/test/test_ssl.py"];
      });
    };
    in pkgs.python310.override {inherit packageOverrides; self = python;};

  python-with-base-packages = python.withPackages(ps: with ps; [
    poetry
  ]);

# Make a new shell
in pkgs.mkShell {
    name = "demo";

    # The packages in the `buildInputs` list will be added to the PATH in our shell
    buildInputs = with pkgs; [
        # ssl
        libressl
        # root CA certificates
        cacert
        # which
        # # postgresql
        python-with-base-packages
        # autoconf
        # poetry
    ];
    shellHook = ''
        # set SOURCE_DATE_EPOCH so that we can use python wheels
        export SOURCE_DATE_EPOCH=$(date +%s)
    '';
}
```

Examples

https://github.com/NixOS/nixpkgs/blob/1dd4b324bf52bd37842f4ea9cbe41914035634a8/doc/languages-frameworks/python.section.md

https://github.com/flyingcircusio/fc-nixos/blob/a1c1063c4f2205fb6385fadc53083425451af5db/pkgs/overlay-python.nix