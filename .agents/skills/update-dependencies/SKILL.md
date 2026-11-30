---
name: update-dependencies
description: Update project Gradle, plugin, and library dependencies.
---

# 1. Research updates
1. Read `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties`, honoring any inline comments that pin versions for compatibility.
2. Check for newer releases:
   - Gradle: https://gradle.org
   - Gradle plugins: https://plugins.gradle.org
   - Libraries: https://mvnrepository.com
3. Prefer stable releases; when only prereleases exist, rank `rc` > `beta` > `alpha`.

# 2. Apply updates
- Update every Gradle, plugin, and library version in `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties` to its target release.
- When pinning a version below latest (for example, for compatibility), add an inline comment explaining why.
- Completion check: every Gradle, plugin, and library version in both files is either at its latest available release or paired with an inline comment explaining the pin.

# 3. Verify
- Run `./gradlew run` and fix any compilation errors.
- If Gradle fails to resolve a newly released version confirmed to exist, retry with `--refresh-dependencies` (for example, `./gradlew run --refresh-dependencies`).

# 4. Approve, commit, and push
- Summarize all changes in `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties` and wait for user approval.
- Once approved, commit with title `Update dependencies` and push.
