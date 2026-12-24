<img src="assets/ChatKit-logo.png" width="72" alt="ChatKit">

# ChatKit

A Windows mod manager for Steam games. ChatKit finds your game folders, installs the mods you select and checks for updates when you open it.

**[Download ChatKit for Windows](https://github.com/impastmyprime/ChatKit-Releases/releases/latest/download/ChatKit-Setup.exe)** · [Release notes](https://github.com/impastmyprime/ChatKit-Releases/releases/latest)

Already have ChatKit? Close the game and open ChatKit. If you turned off automatic updates, select **Check for updates**.

## First install

1. Run **ChatKit-Setup.exe**. The installer adds ChatKit to your Start menu and offers a desktop shortcut.
2. Close the game, then select it in the ChatKit library. If the folder is missing, choose **Locate game** and select the folder containing the game executable.
3. Select **Install mods**, then **Play on Steam**.

The installer is unsigned, so Windows may show a SmartScreen warning. ChatKit verifies a signed manifest before running a launcher update.

## Playing with friends

| Game | Mod | Open chat | Other controls |
| --- | --- | --- | --- |
| PEAK | PeakTextChat + Peak Chatter | **/** | Scroll through earlier messages while chat is open. |
| Cat Mail Co. | CatChat | **T** | Hold **V**, point to a reaction and release. Right-click to cancel. |

Press **Enter** to send or **Esc** to cancel.

**PEAK** — [PeakTextChat](https://thunderstore.io/c/peak/p/borealityy/PeakTextChat/) by borealityy provides the chat box, controls and multiplayer messages. Peak Chatter adds two voices on your PC. Players with a compatible version of PeakTextChat can chat with you even without the voice add-on.

**Cat Mail Co.** — Install the same CatChat version on the host and guest PCs. Reactions appear in chat and briefly above the sender’s cat. Open chat and use the mouse wheel to read older messages.

## Updates and removal

ChatKit updates installations it recognizes. It backs up recognized plugins before replacing them. Open **Settings → Backups** to find the saved files. If ChatKit reports an unfamiliar plugin, check which mod manager installed it before making changes.

To remove a game’s mods, close the game and choose **Settings → Uninstall mods** in ChatKit. Modified files are preserved. Uninstalling ChatKit through Windows only removes the launcher.

## Dependencies

Both games use [BepInEx](https://github.com/BepInEx/BepInEx). CatChat also uses [CatLib](https://github.com/okatodev/CatLib) and CrashWatcher. ChatKit downloads dependencies from [Thunderstore](https://thunderstore.io/) and checks their file hashes before installation.

