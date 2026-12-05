Flatpak Runner with launcher icons in the Sailfish shape, from the
[solboki fork](https://github.com/solboki/flatpak-runner) (branch `icones-goutte`).

- `flatpak-runner-icon-aarch64`: the icon tool alone. It only needs QtGui,
  so it can be copied to `~/.local/bin/flatpak-runner-icon` without root:

  ```
  curl -fL -o ~/.local/bin/flatpak-runner-icon \
    https://github.com/solboki/flatpak-runner/releases/latest/download/flatpak-runner-icon-aarch64
  chmod +x ~/.local/bin/flatpak-runner-icon
  ```

- `flatpak-runner-icon-*.rpm`: the same tool as a package.
- `flatpak-runner-*.rpm`: Flatpak Runner itself, started outside Sailjail and
  using the tool for the launchers it generates. It replaces the package
  shipped with Sailfish OS.
