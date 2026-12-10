# GreenTeam-UHI

**Bug Shooter**: a 2D Unity game by GreenTeam.

## Play it

Download the Windows build from the [Releases page](https://github.com/Edx-X11/GreenTeam-UHI/releases),
unzip it and run `Bug Shooter.exe`.

## Open the project

1. Install [Unity Hub](https://unity.com/download) and the Unity version listed in `ProjectSettings/ProjectVersion.txt`.
2. Clone this repo, then in Unity Hub choose **Add project from disk** and pick the cloned folder.
3. Open the scene `Assets/bug_killer0.1.unity` and press Play.

Unity rebuilds `Library/` and the other generated folders the first time it opens the project, which takes a few minutes.

## Notes for contributors

- Don't commit builds or zip files. Put builds on the Releases page instead.
- The Photoshop textures (`Assets/textures/*.psd`) are large. If more are added, consider
  [Git LFS](https://git-lfs.com/) (`git lfs track "*.psd"`) so the repo stays quick to clone.
