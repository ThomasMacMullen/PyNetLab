# Installing PyNetLab 1.0

This guide is for students and instructors who are installing PyNetLab for the first time. You do not need networking experience to get started.

[Project home](../README.md) | [Lab catalog](LAB_CATALOG.md) | [Student guide](STUDENT_GUIDE.md)

## Which download should I use?

| Your computer | Recommended option |
| --- | --- |
| Windows 10 or Windows 11, x64 | [Windows RC6 installer](#option-1-windows-installer), if your institution permits unsigned software |
| Windows where the evaluation installer is not permitted | [Run from Python](#option-2-run-from-python), if permitted by your institution |
| macOS or Linux | [Run from Python](#option-2-run-from-python) |
| Chromebook, tablet, phone, or another unsupported configuration | Ask your instructor about an approved lab computer or alternative assignment |

Version 1.0 is the stable **source** release. The Windows RC6 installer is a separate, unsigned public evaluation release. It does not require you to install Python or an IDE such as PyCharm. Native macOS and Linux installers are not publicly distributed.

If this is for a course, use the version your instructor specifies. On a university-managed computer, check with IT before installing any software.

## Option 1: Windows installer

### 1. Check your computer

Open Windows Settings and select **System > About**. Under system type, confirm that you are using a 64-bit version of Windows with an x64-based processor. The RC6 installer was tested on x64 Windows 10 and Windows 11. Windows on ARM and other architectures are not covered by that validation.

### 2. Check the Microsoft runtime

PyNetLab requires the Microsoft Visual C++ v14 Redistributable **x64**, version **14.44.35207 or newer**. You may already have it.

In Settings, find the installed applications list (called **Installed apps** or **Apps & features**, depending on Windows version) and look for the Microsoft Visual C++ Redistributable x64. Check its version. If it is missing or too old, obtain the x64 runtime from [Microsoft's official download page](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

Run Microsoft's installer if needed and follow its prompts. This may require administrator permission. If you do not have permission, contact your instructor or IT. Do not download replacement DLLs from unofficial websites.

RC6 setup checks the runtime and stops if it is missing or out of date; it does not install the runtime for you. Do not remove a newer compatible runtime.

### 3. Download the installer

Open the [Windows RC6 release page](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/tag/windows-installer-rc6). Read the release information and download these two assets:

- [PyNetLab-1.0.0-Windows-x64-Installer-RC6-Controlled-Evaluation.exe](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/download/windows-installer-rc6/PyNetLab-1.0.0-Windows-x64-Installer-RC6-Controlled-Evaluation.exe)
- [Installer SHA-256 checksum file](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/download/windows-installer-rc6/PyNetLab-1.0.0-Windows-x64-Installer-RC6-Controlled-Evaluation.exe.sha256)

Keep both files in the same folder, such as Downloads. The installer is about 17 MB. You do not need the automatically generated Source code ZIP to install the EXE.

### 4. Verify the download

Before running setup, make sure that the file you downloaded matches the published installer. SHA-256 is a digital fingerprint of the file.

1. Open the folder containing the two files in File Explorer.
2. Click the address bar, type `powershell`, and press Enter. This opens PowerShell in that folder.
3. Run the following command:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\PyNetLab-1.0.0-Windows-x64-Installer-RC6-Controlled-Evaluation.exe"
```

The returned hash must match this value (uppercase and lowercase letters are equivalent):

```text
a3f7ee2d4e2449c96a88052b7bdb12065185629776218c61fd6c4c1f8d4394e0
```

You can also open the downloaded `.sha256` file in Notepad to compare the value. If it differs, **do not run the installer**. Download the exact file again from the official release page. If it still does not match, report the problem.

A matching checksum confirms file integrity against the published value. It is not a digital signature or a substitute for your organization's security policy.

### 5. Run setup

RC6 is unsigned, so Windows may display a publisher or security warning. If your computer blocks the installer, or you cannot confirm that running it is permitted, stop and ask your instructor or IT. A permitted source installation is an alternative. Do not disable security protections, change security policies, or bypass institutional restrictions.

If permitted, open the verified EXE and follow the setup wizard:

1. Read the controlled-evaluation information presented by setup.
2. Choose the installation folder. The default is recommended:
   
   ```text
   %LOCALAPPDATA%\Programs\PyNetLab RC6 Controlled Evaluation
   ```
3. Keep the default Start menu folder unless you have a reason to change it. You can optionally select **Create a desktop shortcut**.
4. Confirm your selections and install.
5. Choose **Launch PyNetLab** at the end of setup, or launch it later from the Start menu.

PyNetLab setup is designed to install for the current user, without requesting administrator privileges. The separate Microsoft runtime installation may still require them.

### 6. Open PyNetLab again later

Search the Start menu for **PyNetLab**, or use the desktop shortcut if you created one. If you need to find the application manually, open the installation directory and look for `PyNetLab\PyNetLab.exe` inside it.

Keep the installed files together. Do not move the EXE out of its application folder.

## Option 2: Run from Python

Use the stable source release if you prefer to work with Python or if a native installer is unavailable. You need a graphical desktop, a compatible Python installation (Python 3.11 is the tested release version), and access to the package dependencies. Ask your instructor or IT for an approved Python installation if one is not already available. Python is available through [python.org](https://www.python.org/) and supported system package managers.

### 1. Get the source

1. Visit the [PyNetLab v1.0 stable source release](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/tag/v1.0).
2. Under **Assets**, choose **Source code (zip)**.
3. Extract the *entire* ZIP into a folder you can write to, such as a Projects folder in your home directory. Do not run the program from inside the ZIP viewer.
4. Open the extracted PyNetLab folder containing both `run.py` and `requirements.txt`. Open a terminal in that folder.

The stable application source ZIP is for running the application from Python. It is not the separate RC6 corresponding source archive used for installer dependency materials.

### 2. Create an isolated Python environment

A virtual environment installs PyNetLab's Python dependency in its own folder rather than altering other courses' Python projects. The commands below use the environment's interpreter directly, so you do not need to activate it.

**Windows (PowerShell):**

```powershell
py -3.11 --version
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run.py
```

Run the commands one at a time. If the `py` launcher is unavailable, use `python --version` to confirm that `python` runs Python 3.11, then substitute `python` for `py -3.11` in the first two commands.

**macOS and Linux (Terminal):**

```sh
python3.11 --version
python3.11 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python run.py
```

If `python3.11` is not recognized, confirm that your installed interpreter is Python 3.11 using `python3 --version`, and use `python3` for the first two commands if so. The system must provide the GUI libraries required by Qt. Exact OS packages depend on the Linux distribution. If installation fails, ask your instructor or IT for assistance rather than running the application's commands with administrator privileges.

When you want to reopen PyNetLab later, return to the extracted project folder and run just the last command for your operating system. You do not need to reinstall the dependencies every time.

For more advanced setup, see the [Python virtual environment documentation](https://docs.python.org/3.11/library/venv.html) and the project's [packaging guide](PACKAGING_GUIDE.md).

## Make sure it works

Whether you installed RC6 or ran the source version, the next steps are the same.

### Open your first lab

When PyNetLab starts, you should see the welcome screen and its searchable library of 76 labs.

![PyNetLab 1.0 welcome screen showing the classroom lab browser with 76 labs](screenshots/lab-browser.png)

1. Select **02: Switched LAN** and click **Open lab as working copy**.
2. In the simulation console, choose **PC 1** from the **Run as** menu.
3. Type the following simulated command and click **Run** or press Enter:

```text
ping 192.168.1.11
```

You should receive four simulated replies and see zero packet loss.

![PyNetLab switched LAN topology showing four successful simulated ping replies and zero percent loss](screenshots/simulation-console.png)

These images are from the running PyNetLab 1.0 source application on Linux. The menus and lab workflow are shared with the Windows evaluation build; the appearance of controls may differ.

If the console is showing packet details, scroll to find the ping results, or clear **Show packet trace** and run the ping again. To examine recorded packet events, leave **Visual playback** enabled or choose **Teaching > Diagnostic timeline / packet inspector**.

### Save your work

Use **File > Save** to save a copy of the lab as a JSON project in a personal folder, such as Documents/PyNetLab. Give it a meaningful name, for example `lab02.json`.

Bundled labs open as working copies, so saving your version does not overwrite the original lab. Reopen your saved JSON in PyNetLab to make sure it works. The project file preserves network configuration, not live traffic or learned state. Export traces or activity reports separately if your assignment requires them.

Do not save coursework in the PyNetLab application installation folder. If you submit a lab to Canvas or another learning management system, submit the requested JSON and evidence files, not the EXE, ZIP, or virtual environment.

## If something goes wrong

| Problem | What to check |
| --- | --- |
| Setup says the Visual C++ runtime is missing or outdated | Install or update the x64 version from Microsoft, then run the verified setup again. Ask IT if elevation is required. |
| Windows blocks the unsigned installer | Follow your institution's policy; consult IT or use an approved source installation. |
| Installer checksum does not match | Stop; download the EXE and checksum again from the RC6 release page. |
| `py`, `python` or `python3.11` is not recognized | Verify which Python interpreter is installed and available in the terminal. |
| Python reports it cannot find `requirements.txt` or `run.py` | Navigate to the extracted folder containing both files. |
| Python reports `ModuleNotFoundError: No module named 'PySide6'` | Use the same virtual environment interpreter for dependency installation and application launch. |
| Python cannot install dependencies or Qt cannot start | Check that your Python version, operating system, graphical desktop and Qt system libraries are compatible. Share the exact error with IT or the project maintainer. |
| I cannot find the lab browser | Choose **File > Welcome and lab browser**. |
| I cannot see the entire network | Choose **Teaching > Fit topology**. |
| I cannot save a project | Save a new file in a folder where you have write permission, outside the application folder. |

For assistance, use the [GitHub issue tracker](https://github.com/thomasmacmullen-dotcom/PyNetLab/issues) or contact your instructor. Include your Windows or other OS version, architecture, PyNetLab version, installation method and exact error text. If reporting a simulation issue, include the lab number and steps to reproduce it. Remove personal information, credentials and private network details from attachments.

## Removing PyNetLab

**Windows installer:** Back up your own projects and close PyNetLab. In Windows Settings, open the installed applications list, find **PyNetLab 1.0 Installer RC6 (Controlled Evaluation)** and choose Uninstall. You can also use the uninstall shortcut in the PyNetLab RC6 Start menu folder. Do not remove the Microsoft Visual C++ runtime merely because you are removing PyNetLab; other applications may rely on it.

**Python source version:** Back up your personal projects, close the application and terminal, and remove the extracted source folder and its `.venv` subfolder when you no longer need them. This does not require uninstalling Python. Personal settings or recovery data may remain in your user profile.

## A note for instructors

Before assigning this software, try the installation and the first-lab check on a representative student computer. Make sure students can save and reopen a project, and have an approved alternative if they cannot install or run PyNetLab. Use the [classroom deployment checklist](CLASSROOM_DEPLOYMENT.md) for a more detailed pilot plan.

## Licensing and corresponding source

The original PyNetLab application code and documentation are published under the [MIT License](../LICENSE). Third-party components have their own licenses and notices.

For the exact Windows RC6 installer, the installed application includes `THIRD_PARTY_NOTICES.md`, `SOURCE_DELIVERY.txt` and the `dependency-notices/` directory. The version-specific corresponding source archive and checksum are available at no charge:

- [RC6 recipient source R2 ZIP](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/download/windows-rc6-recipient-source-r2/PyNetLab-RC6-Recipient-Source-R2.zip)
- [R2 source release and checksum](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/tag/windows-rc6-recipient-source-r2)

Use this recipient ZIP, not the automatically generated GitHub Source code archive, for the installer-specific corresponding source and reconstruction materials. The historical source delivery release record predates the public installer authorization; the [RC6 installer release page](https://github.com/thomasmacmullen-dotcom/PyNetLab/releases/tag/windows-installer-rc6) describes the current authorization for the exact published EXE. Report source-access problems through the [issue tracker](https://github.com/thomasmacmullen-dotcom/PyNetLab/issues).

## Where to go next

- [Student guide](STUDENT_GUIDE.md): Learn the controls and how to use the console.
- [Student workbook](STUDENT_WORKBOOK.md): Start the guided exercises.
- [Lab catalog](LAB_CATALOG.md): Pick labs by topic.
- [Screenshot gallery](SCREENSHOTS.md): See the other tools PyNetLab includes.
