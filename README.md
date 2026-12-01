# Morphe patches plus

Morphe Patches with one added patch for YouTube Music: **Remember audio/video mode**.

This is a modified build of [Morphe Patches](https://github.com/MorpheApp/morphe-patches). It is not provided or endorsed by Morphe. All other patches are Morphe's own, unchanged.

## Remember audio/video mode

A new switch in YouTube Music, under Settings > Morphe > Player.

- On: new tracks start in the mode you last picked with the player's Song and Video switch, also after the app restarts. Until you pick a mode, they start in Song mode. This overrides the app's setting "Don't play music videos".
- Off (the default): the app follows "Don't play music videos" as before.

The patch: [patches/0001-feat-YouTube-Music-Add-Remember-audio-video-mode.patch](patches/0001-feat-YouTube-Music-Add-Remember-audio-video-mode.patch)

## Releases

Each release is one Morphe Patches release with the added patch, built from Morphe's source by this repository's workflow. A new stable Morphe release is built here once it has been public for 6 hours. Pre-releases are skipped.

A release is named after the Morphe version it is built from: `v2.4.0-plus.1` is Morphe Patches 2.4.0 with the added patch. When the patch changes, the same Morphe version is built again with the next number, such as `v2.4.0-plus.2`.

Each release has one file, `patches-<version>.mpp`. The list of its patches is `patches-list.json` at the release tag.

## License

GNU General Public License v3.0 with the additional terms in [NOTICE](NOTICE), the same terms as Morphe Patches. See [LICENSE](LICENSE).
