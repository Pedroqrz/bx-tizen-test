# Better xCloud - Tizen Lab

Experimental compatibility test for Samsung Tizen and TizenBrew 2.0.5. Original script by redphx, from https://github.com/redphx/bx (commit 7c5604ca9c357e38b6284a85b0b57ec075f1edf1, MIT as declared in upstream package and script). This variant changes only the module manifest: direct navigation and late injection. The upstream script itself is unchanged.

Add `Pedroqrz/bx-tizen-test` as a GitHub module. This tests navigation only; Better xCloud requires early injection and its features may not work. No credentials or telemetry are added. Not an official release.

## v0.1.3
Disable the late-load page-stop and automatic legacy-background reload paths for this experiment. Early injection is still not guaranteed. No telemetry added.
