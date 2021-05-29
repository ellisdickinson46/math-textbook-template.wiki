# Install MiKTeX on Windows

Instructions pulled from the following [here](https://miktex.org/howto/install-miktex).
This section will guide you though installing/configuring the MiKTeX distribution for use with the template

Navigate to the [MiKTeX Project Website](https://miktex.org/download) download page and download the basic installer.



## Copying conditions

The wizard first shows the MiKTeX copying conditions:

![Image Text](https://miktex.org/img/basic-miktex-license.png?width=400)

Read the text carefully and click `I accept the MiKTeX copying conditions`, if you agree. You can then click `Next`, to go to the next page.



## Installation scope

If you have administrator privileges, you can choose between two options:

1. Set up a private (per-user) TeX installation.
2. Set up a shared (system-wide) TeX installation.

![Image Text](https://miktex.org/img/basic-miktex-shared.png?width=400)

It is highly recommended that you choose a private installation.

Setting up a shared (system-wide) installation requires administrator privileges and you should keep in mind that maintaining a shared installation can become complicated and error prone.

When you have made your decision, click `Next` to go to the next page.



## Installation directory

You can accept the default MiKTeX installation directory. If you want, you can specify another location.

![Image Text](https://miktex.org/img/basic-miktex-installdir.png?width=400)

Click `Next`, to go to the next page.



## Settings

The wizard allows you to set the preferred paper size:

![Image Text](https://miktex.org/img/basic-miktex-settings.png?width=400)

You also have the option to change the default behavior of the integrated package installer. Select `Ask me first`, if you want to confirm installation of required packages. Select `Always`, if required packages are to be installed without confirmation. Select `Never`, if you disallow the installation of missing packages.

All the preferences can be changed later.

Click `Next`, to go to the next page.



## Review

Before the actual installation process begins, you get a chance to review your decisions:

![Image Text](https://miktex.org/img/basic-miktex-info.png?width=400)

If you are satisfied with the settings, then click `Start` to start the actual installation.

## Installation progress

The installation will take a few minutes. The progress bar shows an approximate percentage of completion:

![Image Text](https://miktex.org/img/basic-miktex-filecopy.png?width=400)

When the installation has finished, you can click `Next` to open the last wizard page.



## Finish

MiKTeX is now installed:

![Image Text](https://miktex.org/img/basic-miktex-finish.png?width=400)

Click `Close`, to close the exit the wizard.



## Getting updates

It is recommended that you start [MiKTeX Console](https://miktex.org/howto/miktex-console) now and check for updates.


# Package Control
Once MiKTeX is installed on your system, you can use the MiKTeX Console to manage packages and install updates. However, if your TeX project contains a missing dependency, you will either be prompted for installation or the dependency will be downloaded and installed on your system automatically.

If you encounter file verification errors you will be required to change the mirror used for downloads. This can be done within the Settings -> General section of the MiKTeX Console application. Alternatively, the issue may resolve itself if you check back and attempt to update later though this is not recommended.
