# Best Practices
tbc

# Fixes
## Files with unchanged content are showing up after generate-client

Reason: Line endings of files changed during generation (conflict CR/LF - LF).

Solution/Workaround:
1. Ensure all unstaged files have changed line endings only (no changes in content)
2. Stage all files (`git add .`) / try to commit the files
3. The files should disappear, no commit has been logged
4. Re-Run `npm run generate-client`, unchanged files should not appear again

## Import of "@oeffis/vrr_client" not found in backend (and further type errors)

Reason: vrr_client has to be build and (re-)installed to backend on first use.

Solution:
1. Navigate to _vrr_client_: `cd /vrr_client`
2. Install and build: `npm install && npm run build`
3. Navigate to _backend_: `cd /backend`
4. (Re-)Install _vrr_client_: `npm install @oeffis/vrr_client`

