# phejrt

The Java runtime for Phorepoc OS: phoneME Feature (CLDC-HI 1.1 with its portable C interpreter, MIDP 2.1) and Phorepoc's own
"javacall" platform layer (window server, keys and touch, fonts, files, timers). A MIDlet suite installs as an ordinary
package; every MIDlet gets its own entry, name and icon in the menu. Two packages come out of this repository, through
Catalogue:

- `phejava-runtime-x32.sis` -- the runtime (phemidp.exe), its skin, the licences and the written source offer;
- `phejava-demo-x32.sis` -- two demo MIDlets (a form and a canvas) that depend on the runtime.

This repository does not keep a copy of phoneME. `recipes/j1-host.sh` fetches the tree pinned in `sources.lock` and applies
`patches/`. This repository holds the patches, Phorepoc's javacall port (`javacall/phehost`), the build and packaging recipes and
the registry entries.

## Building (CI: `.github/workflows/release.yml`)

The pdk's `package.yml` builds `package.conf` on every push to main and releases what Conventional Commits ask for:

1. `recipes/prepare.sh` (on the runner, with a JDK 8 and gcc-multilib): `j1-host.sh` (phoneME's host build with Phorepoc's port),
   `j2-host.sh` (the headless run that checks it), `j3-gen.sh` (the C-interpreter VM, MIDP, and the Symbian `.mmp` from
   their compiler commands), all under `$PHOREPOC_BUILD/jrt`, bind-mounted at `/build` because the generated sources name
   each other by absolute path.
2. In the toolchain container: `phe component build phejlaunch phemidp_sis` (`registry/components_phejrt.py`).
3. `recipes/sis.sh` runs `recipes/j5-pack.py` for both packages (the toolchain image's rcomp and mifconv make the
   registration resources and the icon).

## What's in here

- `patches/`: phoneME's 2007 makefiles with a current gcc (0001), host-build fixes (0003), the C-interpreter configuration
  for the javacall platform (0004), a breakpoint that aborts on Symbian (0005), the x32 double word order (0006), a clean
  exit status (0007).
- `javacall/phehost`: Phorepoc's javacall implementation: libc memory and files, pthread events and timers, an RGB565 display with
  a window-server window on Symbian (phe_symbian.cpp), key and pointer input, built-in bitmap fonts.
- `os/src/phejlaunch`: the per-suite launcher (a copy per application, with its UID); `os/src/phejdrv`: the boot-test driver.
- `recipes/`: the build (`j1-host.sh`, `j2-host.sh`, `j3-gen.sh`, `gen_mmp_midp.py`) and the packer (`j5-pack.py`).
- `catalogue/`: the store text (`summary.txt`, `description.md`; the demo's in `catalogue/demo`). The listings live in Phorepoc/index.

## How a suite is packaged

`recipes/j5-pack.py` makes both kinds of package. It needs Python 3 and the pdk.

- `runtime --runtime phemidp_sis.exe --cfg <dir>` makes the runtime package: the runtime, its skin, the licences and the source offer.
- `suite --jad hello.jad --jar hello.jar --launcher phejlaunch.exe` makes the package of a suite. Every `MIDlet-n: name, icon, class` of the JAD, or of the jar's `MANIFEST.MF`, becomes an application of its own. Its UID is the UID of the suite (`Phorepoc-UID` in the JAD, or `--suite-uid`) plus n-1. The package depends on the runtime (`--runtime-uid`, `--runtime-version`); with `--runtime` both go into one package.

| File on the device | What it is |
|---|---|
| `!:\sys\bin\phejl_<uid>.exe` | a copy of `phejlaunch.exe` with the UID of the application, without capabilities |
| `!:\private\10003a3f\import\apps\phejl_<uid>_reg.rsc`, `!:\resource\apps\phejl_<uid>_loc.rsc` | the registration: the caption in the menu, the launcher as the application |
| `!:\private\<uid>\launch.txt` | the command line of the runtime |
| `!:\resource\phejava\suites\<suite uid>\app.jar` | the suite, where the runtime can read it |
| `!:\resource\phejava\suites\<suite uid>\licences\` | the notices of the suite's package |

The menu starts the launcher, which reads `launch.txt` and starts the runtime. Records (`javax.microedition.rms`) are stored below `c:\phejava`. The fonts cover ASCII, Latin-1, Greek and Cyrillic.

## What works

Installing and removing suites, menu entries with icons, keys, touch and stored records. Networking, push, sound, the optional JSRs and installing from a JAD on a website are not included.

## Licence

GPL-2.0-only, the licence of phoneME (see `NOTICE`). phoneME's VM and class-library sources carry no Classpath
exception. The built-in fonts are rendered from DejaVu Sans Mono (Bitstream Vera licence, see `NOTICE`).
