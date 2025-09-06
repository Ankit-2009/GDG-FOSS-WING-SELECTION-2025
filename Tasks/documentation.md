# ViVeTool: Gateway to Experimental Windows Features!

[ViveTool](https://github.com/thebookisclosed/ViVe) is a command-line utility based on *ViVe* (C# library you can use to make your own programs that interact with the A/B feature experiment mechanism found in Windows 10 & newer.) for Windows with **2M+** downloads that allows users to enable, disable, and manage experimental features hidden within the operating system.

It is often used by advanced users (generally Release Preview and Beta Channel of Windows Insider) and developers, ViveTool gives you the power to toggle Windows features that aren’t yet available through the standard UI.
***

# Is ViVeTool safe to use?
ViVeTool toggles on or off features that are already present in the Windows Feature Store. It doesn't install any additional features on your device. However, the features you enable using ViVeTool are often experimental and may contain bugs or security flaws. This means that enabling an experimental feature could potentially damage your computer.

Therefore, it is important to proceed with caution when using ViVeTool. You should only enable an experimental feature if you're prepared to deal with its potential consequences.

**⚠️ While it is safe to use, enabling experimental features may cause instability. It is recommended to backup your data and use a virtual machine to test experimental features before enabling on your system**
***

# Prerequisites
In order to use ViVeTool, you must have one of the following builds along administrator privilege:

- Windows 10 build 18963 [Windows 10 Insider - Aug 2019] or newer.
- Windows 11 [Any build]

**NOTE:** Some features might be limited to a certain builds
***

# How to use?

- Visit the [Official Page](https://github.com/thebookisclosed/ViVe/releases) and download the latest release (`ViVeTool.zip`) based on the processor of your system.

- Extract the `.zip` file to a folder of your choice

- Run Command Prompt as admin and navigate to the folder e.g. `C:\ViVeTool`, then run `cd C:\Vivetool`

- Type `vivetool` in command prompt and hit enter to see list of all commands.

<img src="https://cdn.discordapp.com/attachments/1011234986013249576/1413828133320130651/image.png?ex=68bd598e&is=68bc080e&hm=ab1bc4ed4c89ebb701abca50d1dd3dc7729de8a53e4e610b229e8877a29ade71" style="border-radius: 9px">

**Note:** All the <a href="https://github.com/thebookisclosed/ViVe/blob/master/Extra/FeatureDictionary.pfs"><u>FeatureID</u></a> are listed in `FeatureDictionary.pfs` which is present in ViVeTool folder

### Example Use Case: Enabling Lock Screen Widgets 
- Run Command prompt as admin and cd into ViVeTool folder
- Type `vivetool /enable /id:50179255` and hit enter, this will enable <span style="color: cyan ">LockWidgetCanvas, 50179255</span> feature on your device.
- To disable it, just run `vivetool /disable /id:50179255` and this feature will be turned off.
***

# Why ViVeTool is better than other?
- ### Direct access to official Microsoft API
    - ViVeTool uses same ViVe APIs that Windows itself uses for managing features.
    - It's more reliable than other tools which patch system files or hack the registry
- ### Light Weight
    - It is a standalone tool which do not require any dependencies.
    - There is no need to install anything making ViVeTool easier to use and remove.
- ### Security 
    - It is widely trusted by many developers.
    - The Tool is actively maintained and updated to support new Windows Builds and features.
    - It doesn't modify core system files or registry unlike other alternatives.
- ### Transparency
    - Since ViVeTool is open source, users can inspect and contribute to ViVeTool
    - The transparency provides trust over other closed-source alternatives.
***

# Conclusion
ViVeTool provides a safe, efficient, and transparent way to access and control Windows features making it the favoruite tool for Windows enthusiasts and developers.