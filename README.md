# Update lists for the LineageOS Updater (cityman)

The Updater app of the Lumia 950 XL ROM reads one of these lists (`lineage.updater.uri` in
`product.prop` of the device branch). Both are written by `tools/updater-json.py` from the zip
attached to each release, in the API v2 format. The Updater offers a build that is newer than the one
running.

- `cityman.json`: Android 16 builds (`lineage-23-cityman`).
- `a17.json`: Android 17 builds (`lineage-24-cityman`).

The lists are separate because the Updater offers any build whose `os_sdk_level` is not lower than
the running Android: in one list, Android 16 phones would be offered Android 17, which needs a clean
install. There is no update from Android 16 to Android 17.

This branch holds only these files. See "Updates from the Updater app" in `README-cityman.md` of the
device branch.
