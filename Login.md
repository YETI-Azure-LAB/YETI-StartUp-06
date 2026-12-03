# YETI Workshop Login Guide

This guide explains how to sign in to Microsoft Azure from Visual Studio Code and a terminal. Use only the YETI account assigned to you by the instructor.

> **Security:** Never commit passwords, device codes, access tokens, or Azure credentials to this repository. Change the temporary password when Azure asks you to do so.

## Prerequisites

Before you start, you need:

- Your assigned `yetiNN@nvibes.de` account.
- The initial password from the instructor through an approved private channel.
- An internet connection and a supported web browser.
- [Visual Studio Code](https://code.visualstudio.com/).
- [Git](https://git-scm.com/downloads).
- Azure CLI version 2.x or later.
- The **Azure Account** extension in VS Code.

## Install Azure CLI

### Windows

1. Download and run the [Azure CLI MSI installer](https://aka.ms/installazurecliwindows).
2. Close and reopen PowerShell, Windows Terminal, or the VS Code terminal.
3. Confirm the installation:

   ```powershell
   az version
   ```

### macOS

Install with Homebrew:

```bash
brew update
brew install azure-cli
az version
```

### Debian/Ubuntu Linux

Follow the current [Microsoft Azure CLI installation guide](https://learn.microsoft.com/cli/azure/install-azure-cli-linux), then verify:

```bash
az version
```

## Sign In from the Terminal

1. Open the repository folder in VS Code.
2. Open the integrated terminal: **Terminal → New Terminal**.
3. Start the recommended device-code sign-in flow:

   ```bash
   az login --use-device-code
   ```

4. Open the URL shown in the terminal, enter the displayed device code, and sign in with your assigned YETI account.
5. Complete the required first-password change when prompted.
6. Select the workshop subscription:

   ```bash
   az account set --subscription "220f1d9c-c9fc-4c70-b50b-28b90b27cb7a"
   ```

7. Verify the active subscription without exposing credentials:

   ```bash
   az account show --query "{name:name,id:id}" --output table
   ```

8. When you finish work on a shared computer, sign out:

   ```bash
   az logout
   ```

## Sign In from Visual Studio Code

1. Install the **Azure Account** extension from the VS Code Extensions view.
2. Open the Command Palette with `Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS.
3. Run **Azure: Sign In**.
4. Sign in with your assigned YETI account and complete the required password change.
5. Use the Azure extension's subscription selector to choose the workshop subscription.
6. Confirm that the Azure panel shows the expected subscription before creating or changing anything.

## Windows Troubleshooting

- If `az` is not recognized, close and reopen Windows Terminal or VS Code after the installation.
- If the browser opens with another Microsoft account, use a private browser window or sign out of the unintended account first.
- If sign-in fails, retry `az login --use-device-code` and use the newly generated code.
- Do not share screenshots containing device codes, passwords, tokens, or account details.

## Need Help?

Contact the workshop instructor. Do not post passwords, device codes, access tokens, or personal account information in GitHub Issues, Pull Requests, commits, or chat.
