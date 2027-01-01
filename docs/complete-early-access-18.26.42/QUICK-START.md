# FluJado Quick Start

Applies to FluJado 18.26.42.

## Set up and start

1. Follow [Installation and activation](INSTALLATION-AND-ACTIVATION.md).
2. Open Guided Setup: choose the gear icon, then **Settings**. After a restart it opens by itself until your first setup is saved. Choose your launch monitor and simulator. Use **Find my software** and review the paths and connector requirements.
3. Save your flow. Select its tile to start and follow any prompts from the simulator.

### ProTee VX

GSV Island and manydivots have one ProTee VX choice. FluJado uses ProTee Link first. This needs ProTee Labs 1.11.24, 1.12.24 or newer, and no GSPro or rēlā. FluJado chooses ProTee Link in ProTee Labs for you. If ProTee Link is not available, FluJado uses rēlā if it is installed with its ProTee VX plug-in. We have not tested ProTee Link with real shots yet.

- **GSV Island:** choose **Connect a launch monitor** and select **ProTee VX**.
- **manydivots:** update manydivots to the version of December 30, 2026 or newer. Open **Launch Monitor**, select **ProTee VX (beta)** and choose **Connect**. Set **Connect at start** to **On**, and it connects by itself next time.

manydivots needs one extra file from ProTee, ProTeeConnector.dll. If it is missing, manydivots shows **Set up ProTee VX** with the steps. FluJado does not include or download this file. Without it, FluJado keeps using rēlā if you have that. An update of manydivots can remove the file. Then add it again.

The ProTee VX connection in manydivots is a beta of manydivots. ProTee does not support it.

### ProTee VX through rēlā

With ProTee Labs 1.12.24 or 1.12.25, routes that connect ProTee VX through rēlā need GSPro installed on the same PC. FluJado starts the GSPro connector so that ProTee Labs opens its connection. GSPro itself does not start. Leave the connector open while you play. We have not tested these routes without GSPro.

If ProTee Labs asks about an update, FluJado waits. Choose **Cancel** to continue right away, or update ProTee Labs first and start the tile again.

### If FluJado says your ProTee VX is not connected

The message **Your ProTee VX is not connected.** appears on the PC and on your phone when ProTee Labs reports no connection with your ProTee VX. Check that your ProTee VX is on and that its network cable is plugged in. Close ProTee Labs, also when it shows the window **Connection troubleshooting**. Then choose **Retry** on the PC.

We checked this message against the logs of ProTee Labs, not yet with a disconnected ProTee VX. If it appears while your ProTee VX works, tell us.

### Par By Design with ProTee VX

Install Par By Design with your own access from its maker. In Guided Setup, select **Par By Design** and **ProTee VX**. The tile opens the launcher, presses **Play** for you and connects ProTee VX through rēlā. If the launcher is updating or asks a question, finish that first and press **Play** yourself. FluJado then continues.

## Dashboard controls

- **Smartphone switch** enables Remote Control. Follow the first-use setup and use the QR button to pair a device. Choose the gear icon and then **Remote Control Setup** or **Remote Connection Check** whenever you need them. See the [Remote Control Setup Guide](REMOTE-CONTROL-SETUP.html).
- **Fullscreen icon** enters or exits fullscreen. **F11** toggles fullscreen. **Esc** returns to the windowed view.
- **Gear** opens the menu. Select **Settings** for configuration or **Presentation** for shared-room controls.
- **Power** opens **Exit & Shutdown**.
- To check for updates, choose the gear icon, then **Help & support → Check for updates**.

![Remote Control Setup](images/remote-first-use.png)

## Smart Controls on your phone

See your simulator live in FluJado Remote, tap in the image and type in text fields. In several simulators you can also choose a club and aim on the hole map. Read [Smart Controls on your phone or tablet](SMART-CONTROLS.md).

## Tile folders and your own tiles

Open **Settings → Tiles & screens**. Type a name under **Folder on Home** to make a folder, or choose an existing one. Tiles with the same folder name share one tile on the dashboard. Leave the field empty to show a tile on the dashboard itself.

Use **Add your own tile** for a program, website or Windows function.

To change a tile without opening Settings, right-click it on Home, or press and hold it on a touch screen. The menu lets you edit, move, hide or remove the tile. **Remove** asks for confirmation first. A tile that is running cannot be hidden or removed.

## Your own Remote buttons

Open the gear icon and choose **Remote Buttons**. Add, edit, hide or move buttons for each simulator. **Back to standard** restores the original buttons.

## Back up and restore your setup

1. Choose the gear icon and then **Backup & Restore**.
2. Select **Create backup...** and choose where to save the file. Save your changes in Settings first.
3. To go back, select **Restore backup...** and review what it contains before you confirm.

A backup contains your tiles, workflows, program paths, screens, appearance and your own Remote Buttons. It does not contain your licence, your simulators or their settings.

Your own Remote Buttons are included from FluJado 18.26.42. If you restore a backup from an earlier version, your current buttons stay as they are.

## If the Remote QR page does not open

Open **Remote Connection Check** and expand **Firewall rule details**. FluJado distinguishes an explicit firewall block, a missing Private allow rule and Windows policy that prevents local repair. If **Fix Firewall Access** is unavailable, the status explains why and shows which reported rules need review. Use **Open Windows Firewall** to review them with a Windows administrator. A block takes precedence over an allow rule.

Use **Copy connection diagnostics** to copy a report without pairing codes, tokens or licence keys. Review it before sharing it privately with support. The [Remote Control Setup Guide](REMOTE-CONTROL-SETUP.html) covers trusted Private networks, DHCP reservations, VPNs and pairing.

![Remote Connection Check with example firewall rules from a controlled test](images/connection-check.png)

## Use more than one screen

Open **Settings → Display Setup**. Choose screens by number for the FluJado dashboard, golf simulator, launch monitor or connector, and other apps. **Identify displays** shows the same numbers on the connected screens. The overview updates as you make changes, and **Save and return to the Hub** applies them for the next launch. Multiple roles can share one screen.

In **Tiles & screens**, use **Open this tile on** to select a screen for a specific tile. In **Apps & connectors**, use **Open this app on** for a particular program. **Use default display** returns to the appropriate role. A disconnected screen preference stays saved. FluJado can open the dashboard on the Windows primary screen until the preferred screen returns.

![Display Setup overview](images/display-setup.png)

## Start in fullscreen or Presentation Mode

In **Settings → Startup & shutdown**, choose **Start FluJado in fullscreen**, **Start FluJado in Presentation Mode**, or both. Save your changes. To open FluJado when you sign in to Windows, choose **Start FluJado with Windows**. Your choices apply after you save. Starting in Presentation Mode needs an administrator code first.

## Presentation Mode

Set or enter the administrator code to enable Presentation Mode from the menu. The header stays available. Settings, **Show Windows Desktop**, leaving full screen and closing or shutdown actions require the administrator code. If FluJado starts in Presentation Mode, also choose **Start FluJado in fullscreen**; otherwise it opens in a normal window that guests can minimize. Presentation Mode protects the controls in FluJado; it does not lock Windows itself.

To let guests use the Windows desktop without the code, leave Presentation Mode, open **Settings → Presentation → Guest access** and turn off **Ask for the administrator code before showing the Windows desktop**. Save your changes. This setting is on by default, also after an update, and covers both Show Windows Desktop and leaving full screen.

For shared setups, use **Settings → Presentation → Manage administrator code** while you still know the current code. Save the single-use recovery code privately. If you forget the administrator code, choose **Use a recovery code** in the administrator dialog, set a new PIN, and store the replacement recovery code.

![Presentation Mode](images/presentation.png)

[Fullscreen view](images/fullscreen.png)

## Exit & Shutdown

| Option | What happens |
|---|---|
| Show Windows Desktop | Shows the desktop and keeps the Hub and simulator running. Select FluJado on the taskbar to return. In Presentation Mode, this needs the administrator code unless you turned that off in Settings. |
| Exit FluJado | Closes the Hub. Independent simulators and connectors can stay running. FluJado Remote disconnects. |
| Close simulator & FluJado | Save or finish your round first. After confirmation, FluJado closes managed simulator applications and then exits. |
| Restart PC | After confirmation, FluJado requests a normal Windows restart once its managed simulator apps close. Complete any save or exit prompt first. |
| Shut down PC | After confirmation, FluJado requests a normal Windows shutdown once its managed simulator apps close. Complete any save or exit prompt first. |
| Cancel | Closes the menu and leaves the session running. |

![Exit & Shutdown menu](images/power-menu.png)

If a simulator needs to save or prompts you to exit, finish there and retry. Presentation Mode normally asks for the administrator code before the power confirmation. An administrator can allow guests to choose local shutdown without entering the code.

## Guest shutdown in Presentation Mode

An administrator can leave Presentation Mode and open **Settings → Presentation → Guest access → Allow guests to shut down PC**. Enter the administrator code to apply the change. The setting is off by default. When enabled, guests can choose **Power → Shut down PC** and confirm without entering the code. Save or finish your round first. Restart PC, Settings and other protected actions still require the administrator code.

![Guest access](images/guest-access.png)

## Windows notification area and software updates

Double-click the FluJado notification-area icon to bring the Hub forward. Right-click it for **Show FluJado**, Remote Control, **Check for updates**, **Settings** and **Exit FluJado**. Use **Settings → Startup & shutdown → Minimize to system tray** to hide the taskbar button when minimizing. The option starts off.

![Minimize to system tray](images/startup-shutdown.png)

Open **Help & support → Check for updates** from the gear menu or choose **Check for updates** in the notification-area menu. Review What's New before installing. The FluJado Update window shows progress while the worker runs in the background. If a window from the same FluJado installation is still open, close it before retrying. If the update control is unavailable, follow the [manual MSI steps](INSTALLATION-AND-ACTIVATION.md#one-time-update-for-existing-installations).

![FluJado Update](images/updater.png)

## Remote firewall FAQ

**What if Fix Firewall Access is unavailable?** Check the connection status. If it says **Blocked**, a Windows rule stops Remote, even when there is also an allow rule. Follow the steps under the next question. Keep the firewall on and leave unrelated Node.js rules in place.

**Windows asks about Node.js JavaScript Runtime. What is that?** It is the program FluJado Remote runs on. Choose **Allow**, and select only **Private** networks if Windows offers the choice.

**What if I chose Cancel?** Windows then blocks Remote and does not ask again. In **Connection Check**, open **Firewall rule details** and note the path after **Executable**. Choose **Open Windows Firewall**, then **Inbound Rules**. Delete only the blocking rules named **Node.js JavaScript Runtime** with exactly that program path. Then choose **Check again** and use **Fix Firewall Access** if offered. You need Windows administrator rights for this. [Remote Control Setup Guide](REMOTE-CONTROL-SETUP.html)

## Hub keyboard shortcuts

Use Left and Right to browse, Enter to open a tile, F11 for fullscreen, Esc for windowed view, Backspace to go back and Ctrl+Alt+H to bring FluJado forward. The configured shortcuts are shown at the bottom of the dashboard. Simulator shortcuts are listed by active game on the **Play** tab in FluJado Remote and in the [compatibility catalog](../../COMPATIBILITY.md).

For assistance, contact support@flujado.com.
