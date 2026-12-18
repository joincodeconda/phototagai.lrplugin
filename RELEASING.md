# Releasing the Lightroom Classic plug-in

An installable version requires a GitHub release with a ZIP package. A repository push alone does not publish the plug-in.

The download button on the PhotoTag.ai plug-in page asks the GitHub API for this repository's latest release, then downloads that release's `phototagai.lrplugin.zip` asset by its tag. Publishing a release marked as the latest therefore changes what every new download receives, with no website deploy. The tag name and the asset name must follow the formats below exactly, or the download breaks.

## What you need

- Write access to this repository and the [GitHub CLI](https://cli.github.com/) signed in (`gh auth status`), or the GitHub web interface.
- Adobe Lightroom Classic on macOS or Windows. Use Lightroom Classic 13.2 or later to check the alt text option.
- A PhotoTag.ai account with an API token and enough credits for a few test photos. Each generated photo uses credits.
- A test catalog with a handful of photos you can overwrite. Do not test on a catalog you care about, because the plug-in writes title, caption, keywords and alt text.

## 1. Prepare the release commit

1. Start from an up-to-date primary branch with a clean working tree:

   ```bash
   git switch main
   git pull --ff-only
   git status --short
   ```

   `git status --short` must print nothing.

2. Choose the version. Use `MAJOR.MINOR.PATCH` with no `v` prefix, for example `1.2.9`. Raise the patch number for fixes and compatible changes, the minor number for new options, and the major number for changes that need users to reconfigure the plug-in. Check the current latest release:

   ```bash
   gh release list --limit 3
   ```

3. Set `VERSION` in `Info.lua` to the same numbers, for example `VERSION = { major = 1, minor = 2, revision = 9 },`.

4. Commit the version change on its own:

   ```bash
   git add Info.lua
   git commit -m "Release 1.2.9"
   ```

## 2. Test the exact files you will ship

Test the release commit before tagging it.

1. Build the package from the release commit, into a folder outside your working copy if you prefer:

   ```bash
   git archive --format=zip --prefix=phototagai.lrplugin/ --output=phototagai.lrplugin.zip HEAD
   unzip -l phototagai.lrplugin.zip
   ```

   The listing must show one top-level `phototagai.lrplugin/` folder containing `Info.lua`, `MetadataGenerator.lua`, `PluginInfoProvider.lua`, `dkjson.lua`, `README.md` and `RELEASING.md`, and nothing else. It must not contain local settings, catalogs, previews, test photos, credentials or other private data. `git archive` includes only committed files, so uncommitted local files cannot leak into it.

2. Extract the ZIP to a temporary folder. In Lightroom Classic open `File` > `Plug-in Manager`. If an older copy of the plug-in is listed, select it and choose `Remove`. Choose `Add`, select the extracted `phototagai.lrplugin` folder and confirm that the manager shows the plug-in as installed and running, with the new version number.

3. In the plug-in's section of the Plug-in Manager, enter the test account's API token.

4. Run the checks that cover your change, plus these every time:
   - Select two or three photos, open `Library` > `Plug-in Extras` > `Generate Metadata for Selected Photos`, keep the default settings and run it. Each photo gets a title, caption and keywords, and the progress bar finishes.
   - Run it again with "Preserve existing keywords" turned on and check that earlier keywords remain.
   - On Lightroom Classic 13.2 or later, turn on "Fill alt text from generated caption" and check the Alt Text (Accessibility) field.
   - Enter an invalid API token and run a batch of several photos. The plug-in reports the token error once and stops the batch instead of trying every photo.
   - Cancel a running batch and check that it stops.

5. Remove `phototagai.lrplugin.zip` from the working copy after testing so it is never committed. It is also safe to rebuild it later from the tag.

If anything fails, fix it in a new commit, then repeat this section. Do not tag an untested commit.

## 3. Publish

1. Push the release commit, then create and push the tag on it:

   ```bash
   git push origin main
   git tag 1.2.9
   git push origin 1.2.9
   ```

2. Rebuild the package from the tag, so the uploaded asset matches the tag exactly:

   ```bash
   git archive --format=zip --prefix=phototagai.lrplugin/ --output=phototagai.lrplugin.zip 1.2.9
   unzip -l phototagai.lrplugin.zip
   ```

3. Create the release with the asset named exactly `phototagai.lrplugin.zip`. Use the title format `PhotoTag.ai Lightroom Classic Plug-In 1.2.9` and write short notes for users:

   ```bash
   gh release create 1.2.9 phototagai.lrplugin.zip \
     --title "PhotoTag.ai Lightroom Classic Plug-In 1.2.9" \
     --notes "Stops a batch when uploads are paused for maintenance." \
     --latest
   ```

   In the web interface, choose the existing tag, attach the ZIP, and keep "Set as the latest release" selected.

4. Delete the local `phototagai.lrplugin.zip`.

## 4. Verify the published release

1. Check that GitHub reports the new release as the latest and that its asset is present:

   ```bash
   gh release view --json tagName,isLatest,assets --jq '{tag: .tagName, latest: .isLatest, assets: [.assets[].name]}'
   ```

   Expect the new tag, `latest: true` and `["phototagai.lrplugin.zip"]`.

2. Open the PhotoTag.ai plug-in page in a private browser window and use its download button. The downloaded file must be the new ZIP. Extract it and confirm that `Info.lua` contains the new `VERSION`.

3. Add that downloaded copy in the Lightroom Plug-in Manager and run one photo, to confirm the published package works and not only the local build.

## Rollback

Keep earlier releases and their assets. Do not delete or overwrite a published asset, because users may already have downloaded it.

If a release is broken, mark the previous working release as the latest so new downloads receive it again:

```bash
gh release edit 1.2.8 --latest
```

Then fix the problem and publish a new patch version. Do not move or reuse a published tag.
