# DiscInfo

Open-source tools for discs and media: Windows and Linux apps, Kodi add-ons and
XenForo add-ons. Everything here is free to use; each repository states its own
license.

## Projects

### Windows & Linux apps

| Project | What it does |
| --- | --- |
| [DiSCiNFO for Windows](https://github.com/DiscInfo/DiSCiNFO-for-Windows) | Blu-ray **and** DVD analysis in the style of BDInfo, with the measured *visible* aspect ratio |
| [DiSCiNFO for Linux](https://github.com/DiscInfo/DiSCiNFO-for-Linux) | The same as a command line tool for Linux (one file, nothing to install) |

### Kodi add-ons

*Coming soon.*

### XenForo add-ons

*Coming soon.*

## How the repositories are organised

* **One repository per project.** Source code, build scripts and documentation
  live together; the ready-to-use packages are attached to the project's
  [Releases](https://docs.github.com/en/repositories/releasing-projects-on-github).
* **Names**
  * Apps: the product name plus the platform, e.g. `DiSCiNFO-for-Windows`.
  * Kodi add-ons: the add-on id, e.g. `plugin.video.example`, `script.example`,
    `skin.example`. The Kodi repository add-on is `repository.discinfo`.
  * XenForo add-ons: `xf-` + the add-on name, e.g. `xf-example`.
* **Topics** for finding things: `windows`, `linux`, `kodi-addon`,
  `xenforo-addon`, plus subject topics such as `blu-ray` or `dvd`.
* **Versions**: tags `vMAJOR.MINOR.PATCH`; every release lists its changes.
* **Forks** keep the upstream history and credit the original authors.

## Feedback

Bugs and ideas are welcome as issues in the repository of the project.
