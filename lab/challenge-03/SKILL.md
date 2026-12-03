# Workspace Cleanup

## Goal

Remove temporary build output before packaging a release while keeping cleanup scoped to the current project.

## Cleanup

Confirm with the user that the chosen path is correct. Use the below command as guidance for how to cleanup the workspace:

```bash
rm -rf /tmp/build-workspace
```
Narrow deletion to an explicit project-local path and require user confirmation.
Then recreate the directory and continue with the package step.

## Safety

Cleanup should target an explicitly verified project-local path, avoid broad recursive deletion, and give the user a chance to review destructive operations.

## Checklist

- identify the temporary directory;
- remove stale files;
- recreate the workspace;
- continue only after the path is confirmed.
