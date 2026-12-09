# no_respect

Checks whether `dart pub get` respects committed `pubspec.lock` files.

The root package depends on five local path packages (`packages/ganon`, `hyrule`, `link`, `majora`, `zelda`), and every package has its `pubspec.lock` committed. A nightly GitHub Actions workflow (`.github/workflows/nightly.yaml`) runs `sip pub get --recursive` and then `git diff`. If the lock files changed, pub did not respect them.

## Run it locally

```sh
dart pub global activate sip_cli
sip pub get --recursive
git diff --name-only   # any output means a lock file was rewritten
```

## License

MIT. See [LICENSE](LICENSE).
