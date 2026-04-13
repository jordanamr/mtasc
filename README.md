# MTASC — MotionTwin ActionScript Compiler

MTASC is a command-line ActionScript 2 compiler for Flash SWF files, available for both **Linux** and **Windows** (`mtasc` / `mtasc.exe`).

---

## Quick Start

MTASC takes a SWF file as input, compiles your `.as` class files, and updates the SWF by replacing all matching classes with the newly compiled versions.

Basic usage:
```bash
mtasc <your .as files> -swf <your project.swf>
```

> **Note:** You only need to specify your entry-point class — MTASC will automatically resolve and compile any dependencies.

---

## Examples

### Append ActionScript to a blank SWF (e.g. Dofus data files)
```bash
mtasc -v -version 8 -mx -cp ./ -cp ./std -cp ./std8 \ -frame 1 -swf "./blank.swf" -out "./out/result.swf" ./in/myFile.as
```

### Compile the Dofus client into its loader
```bash
mtasc -v -main -version 8 -mx -cp ./ -cp ./std -cp ./std8 \ -keep -frame 1 -swf "./loader.swf" -out "./out/loader.swf" ./src/dofus/DofusLoader.as
```

---

## How It Works

1. Open your Flash project and publish it as normal (e.g. `project.swf`).
2. Run MTASC against the published SWF:
```bash
   mtasc MyMain.as -swf project.swf
```
3. MTASC compiles your classes and updates the SWF in-place, replacing all classes previously compiled by Flash.

### Resolving "class not found" errors

If you encounter a `class not found` or `file not found` error, use `-cp` to add the directory containing your `.as` files to the classpath.

```bash
# Wrong — treats "code" as a package name
mtasc code/Hello.as

# Correct — adds "code/" to the classpath
mtasc -cp code Hello.as
```

---

## Command-Line Reference

### Core Options

| Flag | Description |
|------|-------------|
| `-swf <file>` | Input SWF file containing assets |
| `-cp <path>` | Add a directory to the classpath (can be used multiple times) |
| `-out <file>` | Write output to a different SWF file instead of overwriting the input |
| `-main` | Automatically call the static `main()` function once all classes are registered |
| `-header <w:h:fps[:bgcolor]>` | Create a new SWF from scratch with the given dimensions, framerate, and optional background color (6-digit hex) instead of loading an existing one |
| `-mx` | Use precompiled MX/V2 component classes |

### Advanced Options

| Flag | Description |
|------|-------------|
| `-version <n>` | Target SWF version: `6` (Player 6r89 compatible) or `8` (Flash 8 features) |
| `-v` | Verbose mode — prints additional info during compilation |
| `-msvc` | Use Microsoft Visual Studio error formatting instead of Java-style |
| `-strict` | Strict mode — requires all variables to be explicitly typed |
| `-exclude <file>` | Exclude classes from code generation (one full class path per line) |
| `-trace <function>` | Use a custom trace function, or pass `no` to disable all traces |
| `-keep` | Preserve AS2 classes already compiled by MCC in the SWF (may result in duplicate classes) |
| `-frame <f>` | Export AS2 classes into the specified frame of the SWF |
| `-pack <path>` | Compile all `.as` files in a package directory (non-recursive) |
| `-group` | Merge all classes into a single clip to reduce SWF size (may conflict with `-keep` or `-mx`) |
| `-wimp` | Warn about unused `import` statements |
| `-infer` | Enable type inference for initialized local variables |

---

## Editor Integration

MTASC is designed to integrate with any editor that supports custom build commands. Configure your editor to invoke `mtasc` with the appropriate flags when saving or building `.as` files to replace the Macromedia Flash compiler in your workflow.
