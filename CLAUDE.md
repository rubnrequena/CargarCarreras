# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

CargarCarreras ("Load Races") is a small Adobe AIR desktop application written in ActionScript 3.
It scrapes horse-race result PDFs ("retrospectos") published by a racetrack (hipódromo) website,
converts each PDF to text with the external `pdftotext.exe` tool, extracts the entry list (horse
number + name) per race, and POSTs the parsed data as JSON to a remote PHP endpoint.

There is no application logic here beyond this one workflow — the whole app is 5 ActionScript
classes plus a date-formatting utility.

## Toolchain (important limitation)

This is a **Flash Builder / Flex project**, not a project buildable with a standard package manager:

- `.project` / `.actionScriptProperties` are Flash Builder/Eclipse project files (FlashBuilder +
  Apollo/AIR natures). They reference a Flex/AIR SDK and two SWC source paths on the original
  author's machine (`D:/Work/feathers-2-beta/...`) for the **Starling** and **Feathers** libraries
  and the **MetalWorksDesktopTheme**.
- None of the SDK, the AIR runtime, the Feathers/Starling SWCs, nor `mxmlc`/`amxmlc` are vendored
  in this repo or available in this environment. **There is no working build, lint, or test command
  you can run here** — do not invent one. If asked to verify a change compiles, say so explicitly
  instead of claiming success.
- `src/Carreras-app.xml` is the AIR application descriptor (largely template boilerplate); the real
  app id/name is `Carreras`, entry SWF content gets filled in by Flash Builder at build time.
- Build output directories (`bin/`, `bin-debug/`, `bin-release/`) are gitignored — never assume
  their presence or commit into them.
- Compiling would require an actual Flex/AIR SDK plus the Feathers 2 beta and Starling source, and
  running against Adobe AIR (Windows-oriented: the code shells out to `bin/pdftotext.exe` via
  `NativeProcess`).

## Architecture

Entry point chain: `Carreras.as` → `Main.as`.

- **`Carreras.as`** — the `Sprite` subclass that is the actual SWF root. Its only job is to boot a
  `Starling` instance (GPU 2D rendering framework) with `Main` as the Starling root display object.
- **`Main.as`** — the whole UI and orchestration layer, built with Feathers components
  (`LayoutGroup`, `NumericStepper`, `Button`, `TextInput`, `List`) under `MetalWorksDesktopTheme`.
  Holds the top bar (year/month/day steppers, "days to scan" stepper, base URL field, "Iniciar"
  button) and a scrolling log list. Wires up a `ScanPDF` instance and drives the pipeline:
  1. User sets a start date + number of days + base URL, clicks Iniciar → `scan.prepare()` builds
     the list of PDF URLs to try, then `scan.nextUrl()` starts walking it (most recent date first,
     since `_pdfs` is reversed and `urlCurrent` counts down).
  2. `ScanPDF` dispatches `existe`/`noexiste`/progress/`Event.COMPLETE` events as it probes and
     downloads each URL; on 404 it just skips to `nextUrl()`, on success it downloads the PDF into
     `File.applicationStorageDirectory`.
  3. On download complete, `Main` shells out to `bin/pdftotext.exe` (a `NativeProcess`) to convert
     the downloaded PDF to a `.txt` file with the same name.
  4. When that process exits, `Main` reads the resulting text file and calls
     `ProcesarTexto.parseCarreras(...)`.
  5. `ProcesarTexto` parses the raw pdftotext output into a nested array of races → entries
     (`{Numero, Nombre}`), then POSTs it (as `ejemplares` JSON, plus `hipodromo` and `fecha`) via
     `URLLoader` to `http://sistemasrequena.com/apps/hipico/carreras/guardar.php`.
  6. On POST complete, `Main.onComplete` logs success and calls `scan.nextUrl()` again, continuing
     until `ScanPDF` runs out of URLs and dispatches `Event.CLOSE`.
- **`ScanPDF.as`** — owns the URL-scanning/downloading state machine. Race track codes are hardcoded:
  `hipodromos = ["LR","VL","SR","RA"]` mapping to `hipodromos_full = ["RINCONADA","VALENCIA","SANTA
  RITA","RANCHO ALEGRE"]`. Expected remote PDF naming convention is
  `{baseUrl}/YYYY/MM/YYYYMMDD_XX.pdf` (XX = track code), and `prepare()` generates one URL per
  track per day across the requested date range, then reverses the list so the most recent day is
  tried first (`nextUrl()` counts `urlCurrent` down to 0).
- **`ProcesarTexto.as`** — pure text-parsing + upload logic. Parses `pdftotext -raw` output by
  scanning line-by-line: a line containing `"mts"` marks the start of a new race block; a line
  whose first space-separated token is `"PP"` marks a horse entry, whose number/name are read from
  the following lines (offsets `+1`/`+3` from the `PP` line). This parsing is tightly coupled to
  the exact layout of the source track's PDF output — treat it as fragile/format-specific, not a
  general parser.
- **`utils/DateUtil.as`** — standalone date format/parse helpers (`dateToString`/`stringToDate`
  with Flex-style `YYYY`/`MM`/`DD`/etc. masks, plus a `toggleDate` for `YYYY-MM-DD` ↔ `DD/MM/YYYY`
  swapping). Ported from the Flex `DateField` utilities; depends on `mx.resources.ResourceManager`
  for localized month names.
- **`Test.as`** — an unused scratch/demo component (a bare Feathers `NumericStepper` under
  `MetalWorksMobileTheme`). Not wired into `Carreras`/`Main`; leave it alone unless asked to clean
  it up.

## Conventions worth knowing

- Comments, log strings, and domain vocabulary are in Spanish (`carreras` = races, `hipodromo` =
  racetrack, `fecha` = date, `ejemplares` = horses/entries, `iniciar` = start). Match this when
  adding user-facing strings or log messages.
- The codebase uses Starling's custom event dispatch (`dispatchEventWith`) with untyped string
  event names (`"existe"`, `"noexiste"`) alongside real `starling.events.Event` constants — this
  mixed style is intentional/existing, not a bug to "fix" in unrelated changes.
- There's no dependency injection or module system; classes talk to each other directly and hold
  mutable instance state (e.g. `Main`'s `currentPDF`/`currentHipodromo`/`currentFecha` fields track
  progress through the single in-flight PDF).
