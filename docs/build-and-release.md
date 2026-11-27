# Build & Release

## Versioning

Semantic versioning: `MAJOR.MINOR.PATCH` (e.g., `0.1.20`)

- `MAJOR`: Breaking API/overlay changes
- `MINOR`: New features, backward compatible
- `PATCH`: Bug fixes, no API changes

Version stored in:
- `app/package.json` → `version`
- `app/src-tauri/Cargo.toml` → `version`
- `app/src-tauri/tauri.conf.json` → `bundle.version`

## Release Process

### 1. Update Version

```bash
# From root
NEW_VERSION=0.1.21

# App
cd app
sed -i "s/\"version\": \".*\"/\"version\": \"$NEW_VERSION\"/" package.json
cd src-tauri
sed -i "s/version = \".*\"/version = \"$NEW_VERSION\"/" Cargo.toml
sed -i "s/\"version\": \".*\"/\"version\": \"$NEW_VERSION\"/" tauri.conf.json
cd ../..

# Web (if separate versioning)
cd web
sed -i "s/\"version\": \".*\"/\"version\": \"$NEW_VERSION\"/" package.json
cd ..
```

### 2. Update Changelog

Create `RELEASED_NOTE/$NEW_VERSION.md`:
```markdown
# $NEW_VERSION

## Features
- ...

## Fixes
- ...

## Breaking Changes
- ...
```

### 3. Build App (Local Test)

```bash
cd app
bun run build:full
# Output: src-tauri/target/release/bundle/
#   macOS: .dmg, .app
#   Windows: .msi, .exe
#   Linux: .AppImage, .deb
```

### 4. Build Web

```bash
cd web
bun run build
# Output: dist/
bun run deploy  # deploys to CF Workers
```

### 5. Git Tag & Push

```bash
git add -A
git commit -m "chore: release v$NEW_VERSION"
git tag "v$NEW_VERSION"
git push origin main --tags
```

### 6. GitHub Release (Auto)

`.github/workflows/release.yml` triggers on tag push:

```yaml
on:
  push:
    tags: ['v*']

jobs:
  build-tauri:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: actions/checkout@v4
      - name: Setup Bun
        uses: oven-sh/setup-bun@v1
      - name: Setup Rust
        uses: dtolnay/rust-toolchain@stable
      - name: Install deps
        run: cd app && bun install
      - name: Build
        run: cd app && bun run build:full
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: ${{ matrix.os }}-bundle
          path: app/src-tauri/target/release/bundle/

  release:
    needs: build-tauri
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: |
            *-bundle/*
          generate_release_notes: true
```

## Signing & Notarization

### macOS

```bash
# In CI (macos-latest)
# 1. Sign .app
codesign --deep --force --verify --verbose \
  --sign "Developer ID Application: Your Name (TEAM_ID)" \
  --options runtime \
  --entitlements entitlements.plist \
  target/release/bundle/macos/Donate\ Stack.app

# 2. Create DMG
create-dmg target/release/bundle/macos/Donate\ Stack.app

# 3. Notarize
xcrun notarytool submit Donate\ Stack.dmg \
  --apple-id "your@email.com" \
  --team-id "TEAM_ID" \
  --password "@keychain:NOTARY_PASSWORD" \
  --wait

# 4. Staple
xcrun stapler staple Donate\ Stack.dmg
```

### Windows

```bash
# Sign .exe/.msi
signtool sign /tr http://timestamp.digicert.com \
  /td sha256 /fd sha256 \
  /a target/release/bundle/msi/Donate\ Stack.msi
```

## Dependency Updates

```bash
# App
cd app
bun update --latest
bun run build:full  # verify

# Web
cd web
bun update --latest
bun run build

# Rust
cd app/src-tauri
cargo update
cargo build --release
```

## Rollback

```bash
# Delete tag
git tag -d v$BAD_VERSION
git push origin :refs/tags/v$BAD_VERSION

# Revert commit
git revert <release-commit>
git push origin main
```

## Checklist

- [ ] Version bumped in 3 files (app/package.json, Cargo.toml, tauri.conf.json)
- [ ] Changelog written to RELEASED_NOTE/
- [ ] `bun run build:full` passes locally
- [ ] `bun run build` + `bun run deploy` passes for web
- [ ] All CI checks green
- [ ] Tag pushed, release created
- [ ] Artifacts uploaded to GitHub Release
- [ ] macOS notarization passed
- [ ] Windows signing passed