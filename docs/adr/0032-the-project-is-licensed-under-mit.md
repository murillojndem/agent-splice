# ADR 0032: The project is licensed under MIT

- Status: Accepted
- Date: 2026-12-22
- Related: [ADR 0020](0020-stage-1d-the-project-is-licensed-under-apache-2.md) (the Apache-2.0 decision;
  decisions 1, 4, and 5 superseded here, the others kept), [ADR 0018](0018-stage-1d-tagged-releases-as-reviewed-drafts.md)
  (decision 6: a license gates the release)

## Context

ADR 0020 licensed AgentSplice under the Apache License 2.0, and 0.2.0-alpha to 0.2.3-alpha, their
packages, and their images were published under it. The maintainer has chosen to license the project
under the MIT License from this change on.

Every commit on `main` is the maintainer's, so the change needs no other contributor's consent.

## Decisions

### 1. MIT, word for word

`LICENSE` is the MIT License template GitHub publishes, the `body` of
<https://api.github.com/licenses/mit>, with its one placeholder line filled in:
`Copyright (c) 2026 Murillo Jorge Nóbrega de Melo`. A contract test checks that line against the
`Copyright` property in `Directory.Build.props`, puts the template's line back, and compares the SHA-256
of the result with the template's. A byte changed anywhere else fails it.

### 2. `NOTICE` stays

The MIT License does not ask for a `NOTICE` file. It stays because it names the holder the build declares
and points to `THIRD-PARTY-NOTICES.md`, and because the image, the package script, the release workflow,
the smoke test, and four contract tests carry or require it by name. Its license line now names MIT.

### 3. Every declaration says MIT

The dashboard's `package.json`, the OpenAPI document's `info.license`, and the image's
`org.opencontainers.image.licenses` label declare `MIT`, and the CI `image` and `image-archive` jobs read
the label back as `MIT`. The contract test that holds the three to one value changes only in that value.

### 4. Contributions are licensed under MIT

ADR 0020 relied on section 5 of the Apache License for the terms of a contribution. The MIT License has no
such clause, so `CONTRIBUTING.md` states them: by submitting a contribution for inclusion, a contributor
licenses it under the MIT License, without additional terms, and confirms having the right to do so.
There is still no contributor license agreement and no sign-off requirement. A new dependency must be
under a license compatible with MIT and be listed in `THIRD-PARTY-NOTICES.md` in the same change.

## Consequences

- GitHub detects the repository's license as MIT once this change is on `main`.
- The Apache License 2.0 grants its rights irrevocably, so 0.2.0-alpha to 0.2.3-alpha, and the images
  published with them, stay available under it. The next release is the first under MIT.
- The MIT License has no explicit patent grant; the Apache License 2.0 had one.
- `THIRD-PARTY-NOTICES.md` does not change. The components AgentSplice bundles under Apache-2.0,
  OpenTelemetry among them, keep their own license and notices, and every artifact still carries them.
- Nothing at runtime changes. No request-path code, log, metric, or configuration validation is touched,
  so those parts of the definition of done do not apply.

## Tests proving these decisions

- `LicenseContractTests`:
  - `LICENSE` is the MIT License template, by SHA-256, with its copyright line naming the year and holder
    the build declares;
  - `package.json`, the OpenAPI document, and the image's label name `MIT`;
  - the other checks ADR 0020 lists are unchanged.
- The CI `image` job reads the running image's license label as `MIT`, and the `image-archive` job reads
  the saved image's.

Each fails against its reintroduced defect: the Apache License 2.0 back in `LICENSE`, another holder in
its copyright line, a byte changed in its body, and `Apache-2.0` back in `package.json`, the image's label,
or the OpenAPI document.

## Alternatives considered

- Keeping Apache-2.0. The maintainer chose MIT.
- MIT or Apache-2.0 at the user's choice. The maintainer chose MIT alone.
- Removing `NOTICE`. The image, the package script, the release workflow, the smoke test, and four
  contract tests would change to drop a file that does no harm, and the bundled components' notices
  would still need `THIRD-PARTY-NOTICES.md`.
