# Histoire patches

Shared, reproducible pnpm patches for Histoire packages used by Rhapsodic projects.

The package is a [pnpm config dependency](https://pnpm.io/config-dependencies). pnpm installs it
before regular dependencies and automatically loads `pnpmfile.mjs`, which registers patches for
every explicitly supported `histoire`, `@histoire/app`, `@histoire/plugin-vue`, and
`@histoire/plugin-nuxt` version.

The patches:

- select the first variant when a story opens;
- keep iframe previews invisible until their documents load and their variants report preview
  readiness;
- report Vue story readiness only after the story's Suspense boundary resolves;
- load Nuxt global CSS in non-iframe stories and iframe sandboxes without leaking it into Histoire's
  hidden parent-side story mount;
- split static-build CSS by entry so application styles are loaded by the story sandbox but not by
  the Histoire shell.

## Consumer setup

Keep Histoire itself on its normal upstream package versions. The patch package is public on npmjs,
so no package-specific registry configuration is required.

Then let pnpm add the config dependency and its required integrity checksum:

```sh
pnpm add --config @rhapsodic/pnpm-plugin-histoire-patches
```

Do not write the `configDependencies` entry manually. pnpm writes the version to
`pnpm-workspace.yaml` and records the package integrity in the config section of `pnpm-lock.yaml`.

After that, ordinary `pnpm install` and `pnpm update` commands apply the patch automatically. The
resolved config-package version and integrity are recorded in `pnpm-lock.yaml`.

Do not add another `patchedDependencies` entry for `histoire`, `@histoire/app`,
`@histoire/plugin-vue`, or `@histoire/plugin-nuxt` in the consuming repository.

## Supported Histoire versions

The patch is verified against this artifact-compatible version family:

- `1.0.0-alpha.3`
- `1.0.0-alpha.4`
- `1.0.0-alpha.5`
- `1.0.0-beta.1`

The list is intentionally explicit. An untested future Histoire version is not patched silently.

## Migrating to Histoire beta.2 or newer

Histoire beta.2 introduced a new preview sandbox. The patches in this package
target the legacy preview used by beta.1 and earlier. Before upgrading a consumer
to the new sandbox, remove this package from `configDependencies`, regenerate its
lockfile, and check its story previews. Projects using Histoire Kit also need a
version of the kit compatible with the new sandbox.

The new UI shows the variant list for a multi-variant story on its first visit.
The legacy patch that automatically selected the first variant does not carry
over to the new sandbox.

## Adding an upstream version

1. Add the version to the appropriate compatibility group in `compatibility.mjs`.
2. Run the compatibility and unit tests:

   ```sh
   pnpm check:patches
   pnpm test
   ```

3. Run `pnpm release`. Bumpp updates the package version, creates a conventional release commit and
   a lightweight `v<version>` tag, then pushes both.
4. The tag starts the release workflow, which generates the GitHub release and publishes that exact
   package version to npmjs using GitHub Actions trusted publishing (OIDC).

The npm package's trusted publisher must be configured with these values:

- provider: GitHub Actions;
- organization: `rhapsodic-dev`;
- repository: `histoire-patches`;
- workflow filename: `release.yml`;
- environment: leave empty unless the workflow is updated to use one.

No npm token is stored in GitHub. The workflow receives a short-lived publishing credential from
npm through GitHub's OIDC identity. If the package version already exists, the workflow exits
successfully because npm package versions are immutable.

If an existing patch no longer applies, publish a new major config-package version for the new
artifact family. The plugin rejects unsupported versions of any patched package so an upstream
upgrade cannot silently lose a fix.
