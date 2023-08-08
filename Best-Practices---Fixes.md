# Best Practices
tbc

# Fixes
## Files with changed line endings are showing up after generate-client (conflict CR/LF - LF)

1. Clear git cache: `git rm -r --cached`
2. Reset branch (local changes are getting lost!): `git reset --hard HEAD`
3. Run `npm run generate-client`
4. Add all changed files (there should only be differences in line endings - undo other changes): `git add .`
5. All added files should disappear from list of modified files (line ending is no real change)
6. Re-Run `npm run generate-client` (files should not appear again)

## Import of "@oeffis/vrr_client" not found (in backend)

1. Navigate to _vrr_client_: `cd /vrr_client`
2. Install and build: `npm install && npm run build`
3. Navigate to _backend_: `cd /backend`
4. (Re-)Install _vrr_client_: `npm install @oeffis/vrr_client`

