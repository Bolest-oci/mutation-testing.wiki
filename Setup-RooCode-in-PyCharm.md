# Part 1: Installing RunVSAgent in PyCharm

This guide explains how to install the **RunVSAgent plugin** in your PyCharm IDE.  
RunVSAgent allows RooCode to execute and analyze your code directly inside PyCharm.

---

## Prerequisites
Before you begin, make sure you have working installation of **PyCharm**

---

## Step 1: Open PyCharm Settings

1. Launch your **PyCharm IDE**

2. Open Settings

    Option A – Using the shortcut Press **`Ctrl + Alt + S`** (on Windows/Linux) or **`Cmd + ,`** (on macOS)

    Option B – Using the top menu Click on **File** (top-left corner) -> Select **Settings**


3. Once the Settings window is open, select **Plugins** from the left sidebar.

---

## Step 2: Install RunVSAgent (Two Options)

You can install the plugin in **two different ways** — from the Marketplace or manually from disk.

---

### Install from the Marketplace

1. In the **Plugins** section, open the **Marketplace** tab  
2. In the search bar, type **“RunVSAgent”**  
3. Click **Install** next to the plugin  
4. Wait for the installation to complete  
5. Restart PyCharm when prompted

---

### Install from Disk

If the Marketplace method doesn’t work or you prefer to install manually:

1. Download the latest version of RunVSAgent from the official JetBrains plugin page:  
    [RunVSAgent – JetBrains Plugins](https://plugins.jetbrains.com/plugin/28068-runvsagent/versions/stable)
2. In PyCharm, open **Settings → Plugins**
3. Click the **⚙️ gear icon** in the top-right corner
4. Choose **“Install Plugin from Disk…”**
5. Locate and select the downloaded `.zip` file
6. Click **OK** and restart PyCharm when prompted

---
RunVSAgent is now installed and ready to use.
---


# Adding RooCode to RunVSAgent

How to connect **RooCode** to the **RunVSAgent** plugin.

---

## Step 1: Open RunVSAgent in PyCharm

1. Open your PyCharm IDE.
2. Go to **View → Tool Windows → RunVSAgent**.  
   (Alternatively: press **Shift + Shift** and search for "RunVSAgent".)

---

## Step 2: Add a New Agent

1. Inside the RunVSAgent window, click the **“Add Agent”** button (➕ icon).
2. A dialog window will appear with available agent types.

---

## Step 3: Select RooCode

1. From the list of agent types, choose **“RooCode”**.
2. A configuration form for RooCode will be displayed.

---

## Step 4: Enter Your RooCode API Key

1. Go to your RooCode Dashboard and copy your **API Key**.
2. Paste the API key into the **API Key** field inside the RunVSAgent configuration window.

---

## Step 5: Save the Agent

1. Click **Save** or **Connect**.
2. RooCode will now appear in your agent list inside RunVSAgent.

---

## Done!

RooCode is now successfully connected to RunVSAgent and ready to use inside PyCharm.

