# Live Support releases

Windows installers of Live Support. Installed copies check here for updates, download them in the background, and offer to restart into the new version.

To install, download `Live-Support-Setup-<version>.exe` from the [latest release](../../releases/latest). The installer isn't signed: when Windows warns about an unknown publisher, click **More info**, then **Run anyway**.

The [Release workflow](.github/workflows/release.yml) looks for a new tested version every 30 minutes, and publishes it here. Only the 5 newest releases are kept.

The [translation-models](../../releases/tag/translation-models) pre-release holds copies of the models Live Support translates captions with on the computer. The app downloads them from there when Mozilla's servers, where they come from, can't be reached. They are Firefox's translation models, under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). This release is never removed, and never becomes the latest release.
