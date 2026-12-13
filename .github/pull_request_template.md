## Checklist

- [ ] A new scenario for the change is in `test/smoke.mjs`, and it is listed in `docs/testing.md` in the same order.
- [ ] If a tool description or parameter changed, `npm run docs:tools` was run and its output is committed.
- [ ] `docs/changelog.md` has a line under `## Unreleased`.
- [ ] `npm run check && npm run build && npm test` pass.
