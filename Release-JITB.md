# Release

## Steps

1. Run the test cases: `python -m test`
1. Run the linters on `dev`
    1. `pycodestyle --max-line-length=100 ./`
    1. `./devops/scripts/run_pylint.sh`
1. Update CHANGELOG
    1. Copy empty `[Unreleased]` headers to the top
    1. Change old `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD`
    1. Remove empty headers from `[X.Y.Z] - YYYY-MM-DD`
1. Update `pyproject.toml` version
1. Merge `dev` into `main`
1. Replace the wheel
    1. `git rm dist/jitb-*.whl`
    1. `python -m build`
    1. `git add -f dist/jitb-*.whl`
1. Tag and release
    1. Click the green "Create a new release" button
    1. Click "Choose a tag" dropdown, type "vX.Y.Z" in the new tag field, and click "+ Create new tag:"
    1. Change the "Target:" dropdown to `main`
    1. Type "vX.Y.Z" in the "Release title" field
    1. Type a release description: "See `CHANGELOG.md` for release notes."
    1. Click the green "Publish release" button
    1. Click the "Attach binaries by dropping them here or selecting them." and choose the release wheel from `dist`