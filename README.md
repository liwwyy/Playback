# Keyframe

Makes first person replays look like what the player saw. Keyframe turns itself off when Flashback is installed.

## Building

- `./gradlew :<version>:build` builds one version into `versions/<version>/build/libs/`.
- `./gradlew :<version>:runClient` runs the client.

## License

Keyframe is GPL-3.0 with an additional permission for linking with Minecraft and Flashback.
See [LICENSE](LICENSE).

## Automated builds and releases

GitHub Actions builds and tests each supported Minecraft version on pushes to `master`, pull requests, and manual runs. The installable JARs are available as workflow artifacts. To publish a release, set `mod.version` in `stonecutter.properties.toml`, commit it, and push a matching tag such as `v1.0.0-rc.3`. Once all builds pass, the workflow creates a GitHub release containing the JAR for each supported version; tags containing a hyphen are marked as prereleases.
