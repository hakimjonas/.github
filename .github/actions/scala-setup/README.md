# Scala setup

Composite action for the ghoula Scala repositories. It sets up Temurin JDK, the sbt runner, and the sbt dependency cache.

## Inputs

| input | default | description |
| --- | --- | --- |
| `java-version` | `25` | Temurin JDK version. The default resolves the current 25.x release. |
| `sbt-runner-version` | `2.1.2` | sbt runner version. |
| `disk-cache` | `true` | Whether `sbt/setup-sbt` uses its disk cache. |

## JDK floor

The `sbt-ghoula` gate requires JDK 25.0.5.1 or later. The default `25` resolves the current 25.x release, which is 25.0.5.1 or later on the runner. Four-part Adoptium releases such as `25.0.5.1` cannot be pinned directly through `setup-java`; rely on the `25` default and let the plugin floor reject anything older.
