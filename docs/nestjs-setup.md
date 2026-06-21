# PNPM Global Setup on macOS

## 1. Install pnpm globally

```bash
sudo npm install -g pnpm
```

### Why?

Installs the `pnpm` package manager globally using npm.

---

## 2. Verify pnpm installation

```bash
pnpm -v
```

### Why?

Checks that `pnpm` was installed correctly and is available in terminal.

---

## 3. Check PNPM_HOME

```bash
echo $PNPM_HOME
```

### Why?

Shows the directory where pnpm stores global packages and executables.

Example output:

```bash
/Users/khaled/Library/pnpm
```

---

## 4. Error encountered

When running:

```bash
pnpm add -g @nestjs/cli
```

Error appeared:

```bash
The configured global bin directory ".../pnpm/bin" is not in PATH
```

### Why?

The shell could not find pnpm global executables because the `bin` directory was missing from `PATH`.

---

## 5. Temporary fix for current terminal session

```bash
export PATH="$PNPM_HOME/bin:$PATH"
```

### Why?

Temporarily adds pnpm global executable directory to terminal PATH.

This allows commands like:

```bash
nest
```

to work.

---

## 6. Install NestJS CLI globally

```bash
pnpm add -g @nestjs/cli
```

### Why?

Installs NestJS CLI globally using pnpm.

---

## 7. Verify NestJS CLI installation

```bash
nest --version
```

### Why?

Confirms NestJS CLI installed successfully.

---

# Permanent Fix

## 8. Open zsh configuration

```bash
nano ~/.zshrc
```

### Why?

`~/.zshrc` is the shell startup configuration file for zsh (default shell on macOS).

---

## 9. Add pnpm configuration

```bash
export PNPM_HOME="$HOME/Library/pnpm"
export PATH="$PNPM_HOME/bin:$PATH"
```

### Why?

* `PNPM_HOME`

  * Defines where pnpm stores global packages.

* `PATH`

  * Allows terminal to locate pnpm global executables automatically.

---

## 10. Reload shell configuration

```bash
source ~/.zshrc
```

### Why?

Applies changes immediately without restarting terminal.

---

## 11. Verify PATH

```bash
echo $PATH
```

### Why?

Checks that:

```bash
/Users/khaled/Library/pnpm/bin
```

exists inside PATH.

---

# Final Result

You can now globally install Node.js tools using pnpm:

```bash
pnpm add -g <package-name>
```

Examples:

```bash
pnpm add -g @nestjs/cli
pnpm add -g typescript
pnpm add -g turbo
pnpm add -g eslint
```

---

# Key Concepts

## PATH

A system environment variable that tells terminal where to search for executable commands.

---

## PNPM_HOME

The directory where pnpm stores global packages and binaries.

---

## Global Package

A package installed system-wide and usable from any project directory.

Examples:

* nest
* turbo
* tsc
* eslint

