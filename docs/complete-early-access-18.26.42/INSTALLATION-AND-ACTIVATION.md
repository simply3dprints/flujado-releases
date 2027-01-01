# Install and activate FluJado Complete on Windows

## Get your licence

- **30-Day Free Trial.** Choose **Start your 30-day free trial** on the FluJado website. Enter your email address at the free Polar checkout. No card, subscription or renewal is required. The Trial includes all Complete features on one Windows PC and expires 30 days after Polar grants the licence.
- **FluJado Complete.** Use the existing **Buy FluJado Complete** button. Complete is a one-time purchase with up to three Windows PC activations. Existing lifetime rights continue to apply.

Open the **Polar Customer Portal** from your order confirmation, sign in with the address you used at checkout and copy your personal key from the product’s license benefit. If you have already claimed a Trial, use the same portal to find your existing key.

## Install or update

1. Download the [official Windows MSI](../../downloads/FluJado-Golf-Sim-Hub-18.26.42.msi) or use your Polar delivery instructions. Trial and Complete use the same installer.
2. Save your work and close FluJado and your simulator. Run the downloaded MSI. If Windows shows a warning, see [Windows warning](#windows-warning) below.
3. Follow the installer. You can choose another drive or folder, but the last folder name must stay **GolfSimHub**, for example `D:\Golf\GolfSimHub`.
4. Open FluJado and select **Activate FluJado Complete**. This is the same button for the free Trial and for a purchased licence.
5. Paste the key and select **Activate** while online. Close the licence window when you see that the licence is active. A Trial shows the remaining days on the dashboard.
6. Start Guided Setup: choose the gear icon, then **Settings**. If you close FluJado first, Guided Setup opens by itself the next time you start it.

To see your licence later, choose the gear icon and look under **Help & support**. The button shows **Free trial** with the days left, or **Complete**. The **License...** button at the top of **Settings** opens the same window.

Your simulator and launch monitor software are installed separately.

## Windows warning

The installer does not have a digital signature yet. Windows can therefore show a warning with an unknown publisher, or **Windows protected your PC**.

1. Download the installer only from the official link above.
2. Compare the file with the SHA-256 in the release notes. In PowerShell, use `Get-FileHash` followed by the path of the file.
3. If they match, choose **More info** and then **Run anyway**.

Some PCs use **Smart App Control** or company rules that block unsigned files without a **Run anyway** choice. Contact support@flujado.com if that happens. We do not advise turning off Windows security for this.

## One-time update for existing installations

In FluJado 18.26.41 and older, an update download stops if it takes longer than two minutes. Your FluJado keeps working. In that case, install the update once with the steps below. From 18.26.42 on, a slow download continues as long as data comes in, and FluJado first checks whether your drive has enough free space.

If **Check for updates** is missing or does not work, or the download stops, download the official 18.26.42 MSI. Close the Hub and run this MSI over your existing installation. Open FluJado and confirm 18.26.42 in the lower-right corner. Future checks are available under the gear icon → **Help & support → Check for updates**.

## Continue after the Trial

Trial offline access ends when the Trial expires. Your workflows and settings remain saved, and **Export saved settings and workflows…** is available in the licence dialog. To continue, buy FluJado Complete and enter the new key in the same installation. Your existing setup remains available.

For assistance, contact support@flujado.com.

## Move to another PC

1. On the old PC, choose the gear icon and then **Backup & Restore** to save your setup. Your own Remote Buttons are included.
2. Open the licence window and select **Deactivate this PC** while online. This frees the activation. Removing FluJado does not do that.
3. Install FluJado on the new PC, activate it with the same key and restore your backup. Check the program locations and screens, because they can differ on the new PC.

A Trial is for one Windows PC. Contact support if you need to move it.

## Remove FluJado

1. If you will not use FluJado on this PC again, select **Deactivate this PC** in the licence window.
2. Close FluJado.
3. In the Windows Start menu, open **FluJado → Uninstall FluJado (data options)**.
4. Choose **Keep my data and licence**, or **Remove all Hub data and the local licence**. The second choice cannot be undone.

Your simulator software stays on the PC.

## Next steps

See [Quick Start](QUICK-START.md) for Guided Setup, the dashboard and the current controls. For optional phone and tablet operation, use the [Remote Control Setup Guide](REMOTE-CONTROL-SETUP.html).

## Presentation Mode recovery and PC power controls

In Settings → Presentation, choose **Manage administrator code** and store the one-time recovery code somewhere safe while you still know your current administrator code. If you forget your PIN, choose **Use a recovery code** in the administrator dialog. FluJado shows a new code after each successful change. The Power menu offers **Restart PC** and **Shut down PC**. Save your round first and review the confirmation.

## Set up your screens

Open **Settings → Display Setup**. Choose a default screen for the dashboard, simulator, connector and any other applications the Hub launches. **Identify displays** shows the screen numbers. Multiple roles can share one screen. A tile or app can keep its own display override, or choose **Use default display**. A disconnected screen preference stays saved.

For guest shutdown, the notification area and update troubleshooting, see [Quick Start](QUICK-START.md).
