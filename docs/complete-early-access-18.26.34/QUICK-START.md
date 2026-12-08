# FluJado Quick Start

Applies to FluJado 0.9.0-beta.18.26.34.

## Set up and start

1. Follow [Installation and activation](INSTALLATION-AND-ACTIVATION.md).
2. In Guided Setup, choose your launch monitor and simulator. Use **Find my software** and review the paths and connector requirements.
3. Save your flow. Select its tile to start and follow any prompts from the simulator.

![Current FluJado dashboard](../complete-early-access-18.26.31/images/dashboard.png)

## Dashboard controls

- **Smartphone switch** enables Remote Control. Use **Devices** to pair or disconnect devices. See [Remote Control](../complete-early-access-18.26.31/Remote-Controls-EN.md).
- **Fullscreen icon** enters or exits fullscreen. **F11** toggles fullscreen. **Esc** returns to the windowed view.
- **Gear** opens the existing menu. Select **Settings** for configuration or **Presentation** for shared-room controls.
- **Power** opens **Exit & Shutdown**.
- To check for updates, choose the gear icon, then **Check for updates** in **Your Hub**.

![Remote enabled](../complete-early-access-18.26.31/images/remote-on.png)

![Settings menu](../complete-early-access-18.26.32/images/check-for-updates.png)

## Use more than one screen

Open **Settings → Display Setup**. Choose screens by number for the FluJado dashboard, golf simulator, launch monitor or connector, and other apps. **Identify displays** shows the same numbers on the connected screens. The overview updates as you make changes, and **Save changes** applies them for the next launch. Multiple roles can share one screen.

In **Tiles & screens**, use **Workflow display override** to select a screen for a specific tile. In **Apps & connectors**, use **App display override** for a particular program. **Use default display** returns to the appropriate role. A disconnected screen preference stays saved. FluJado can open the dashboard on the Windows primary screen until the preferred screen returns.

![Display Setup overview](screenshots/display-setup-18.26.34.png)

## Start in fullscreen or Presentation Mode

In **Settings → Startup & shutdown**, choose **Start FluJado in fullscreen**, **Start FluJado in Presentation Mode**, or both. Save your changes. To launch FluJado at Windows sign-in, use the separate **Apply Windows startup setting** control.

## Presentation Mode

Set or enter the administrator code to enable Presentation Mode from the menu. The header stays available. Settings and closing or shutdown actions require the administrator code. Use the fullscreen icon to return to a window or the power menu to show the Windows desktop.

For shared setups, use **Settings → Presentation → Manage administrator code** while you still know the current code. Save the single-use recovery code privately. If you forget the administrator code, choose **Use a recovery code** in the administrator dialog, set a new PIN, and store the replacement recovery code.

![Presentation Mode](../complete-early-access-18.26.31/images/presentation.png)

[Fullscreen view](../complete-early-access-18.26.31/images/fullscreen.png)

## Exit & Shutdown

| Option | What happens |
|---|---|
| Show Windows Desktop | Shows the desktop and keeps the Hub and simulator running. Select FluJado on the taskbar to return. |
| Exit FluJado | Closes the Hub. Independent simulators and connectors can stay running. FluJado Remote disconnects. |
| Close simulator & FluJado | Save or finish your round first. After confirmation, FluJado closes managed simulator applications and then exits. |
| Restart PC | After confirmation, FluJado requests a normal Windows restart once its managed simulator apps close. Complete any save or exit prompt first. |
| Shut down PC | After confirmation, FluJado requests a normal Windows shutdown once its managed simulator apps close. Complete any save or exit prompt first. |
| Cancel | Closes the menu and leaves the session running. |

![Exit & Shutdown menu](screenshots/power-menu-18.26.34.png)

If a simulator needs to save or prompts you to exit, finish there and retry. Presentation Mode asks for the administrator code before the power confirmation.

## Hub keyboard shortcuts

Use Left and Right to browse, Enter to open a tile, F11 for fullscreen, Esc for windowed view, Backspace to go back and Ctrl+Alt+H to bring FluJado forward. The configured shortcuts are shown at the bottom of the dashboard. Simulator shortcuts are listed by active game in Remote Play and in the [compatibility catalog](../../COMPATIBILITY.md).

For assistance, contact support@flujado.com.
