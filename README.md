# Nx prune-lockfile Bug Reproduction

Minimal reproduction of TypeError in @nx/js:prune-lockfile executor.

## Steps
1. yarn install
2. yarn nx run my-app:prune-lockfile

## Error
TypeError: Cannot read properties of undefined (reading 'name')
at switchNodeToHoisted (project-graph-pruning.js:165)
