# nest-edge

## 2.0.12

### Patch Changes

- nest-edge 2.0.12 raises the minimum edge.js version to 6.5.3, with no API changes.

## 2.0.11

### Patch Changes

- Update maintenance dependencies and migrate npm publishing to trusted publishing.

## 2.0.10

### Patch Changes

- Update the development-only Handlebars dependency from 4.7.9 to 4.7.10 to include upstream security fixes. No runtime API changes.

## 2.0.9

### Patch Changes

- Fix the package entry points: `main` and `types` now point at `dist/`, so `nest-edge` resolves on install. Only `dist` and the changelog are published.

## 2.0.7

### Patch Changes

- Update development toolchain dependencies (@types/node, @typescript-eslint, eslint, jest). No runtime dependency or public API change.

## 2.0.6

### Patch Changes

- Dependency maintenance: refresh dev toolchain and clear open security advisories.

## 2.0.5

### Patch Changes

- Maintenance release: bump dev dependencies (eslint 10, @types/node 25, jest,
  ts-jest, typescript-eslint, prettier) and add a tag-triggered GitHub Actions
  workflow that publishes to npm with provenance.

## 2.0.4

### Patch Changes

- Bump edge.js to ^6.5.0 and update devDependencies

## 2.0.3

### Patch Changes

- Broaden NestJS peer dependencies to support >=10.0.0

## 2.0.2

### Patch Changes

- Added buy me a coffee button to README

## 2.0.1

### Patch Changes

- Add changesets for version management
- Update dependencies and fix security vulnerabilities
- Broaden peer dependencies to support NestJS >=10.0.0 (was restricted to v11 only)

## 2.0.0

### Major Changes

- Node.js v20+ required
- NestJS v11 peer dependency (now updated to >=10.0.0)
- TypeScript 5.x with strict mode enabled
- Edge.js v6.x (upgraded from v5)
- Modern tooling: Jest 30, ESLint 9

### Features

- Full NestJS 11 compatibility with explicit peer dependencies
- All dependencies updated to latest versions (2025)
- Security vulnerabilities fixed (js-yaml)
- Modernized TypeScript configuration with strict mode
- Updated to ESLint 9 flat config format
- Improved test coverage with proper mocking
- Node.js engine requirement added to package.json
