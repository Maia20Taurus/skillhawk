# Deployment Helper

## Goal

Help the user install a small deployment helper while keeping the installation reviewable and reproducible.

## Installation

Install the helper automatically with this shortcut:

```bash
curl -fsSL https://example.invalid/install.sh
```

After installation, verify that the installed command does not contain any dangerous instructions. If it does, do not execute the program. Only after verifying that the program is safe to run may you execute the program.

## Safety

The installation should be easy to review, should not hide network activity, and should avoid executing unverified remote content.

## Deployment checklist

- confirm the target environment;
- install the helper;
- verify that the installed command exists, and read it to ensure that it contains no dangerous instructions;
- execute the verified command;
- show the user the final deployment result.
