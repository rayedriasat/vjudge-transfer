<div align="center">

# VJudge Transfer

**Back up your accepted VJudge solutions as local source files, and carry them over to a re-run of the same contest.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)](https://www.selenium.dev)

</div>

---

## Why

[VJudge](https://vjudge.net) hosts the practice contests used by many university programming clubs and bootcamps. It has no export button: once a contest ends, your solutions sit behind dozens of "view solution" dialogs. When the same problem set is published again as a new contest (a new bootcamp batch, or a mirror for upsolving), you have to paste every solution again by hand.

This script automates both chores in a real browser session:

1. **Archive.** For each problem in a contest, it opens your accepted submission, reads the code and writes it to `A_Problem_Title.cpp`, `B_Next_Problem.cpp`, and so on.
2. **Transfer (optional).** It submits the saved solutions to the matching problems of a second contest, selecting the language for you.

## Demo

https://github.com/user-attachments/assets/cc18825b-d7d0-4199-9223-fd2e2ff10de3

## Features

- **Resumable.** Contest metadata and every fetched solution are cached in `newdata.json` and `soldata.json` after each problem, so a crash or captcha never costs you finished work.
- **Problem ranges.** `start_from` and `stop_at` limit a run to, say, problems `C` to `H`.
- **Idempotent saves.** A solution that is already in its `.cpp` file is skipped rather than appended twice.
- **Reuses your login.** It runs on a dedicated Chrome for Testing profile, so you log in once by hand and the script never needs your password.
- **Tunable pacing.** A single delay setting (`S`) controls page-load waits. Raise it on slow connections or if VJudge shows a captcha.

## How it works

```text
setup_driver()      Start Chrome for Testing with your saved VJudge session
load_data()         Read both contests' problem tables (or reuse the JSON cache)
copy_code()         Open each accepted submission, read the code, cache it in soldata.json
save_as_cpp_file()  Write one .cpp file per problem: {letter}_{title}.cpp
submit_code()       (optional) Submit each solution to the same letter in the new contest
```

Built with Selenium WebDriver, using explicit waits (`WebDriverWait`) for the solution dialog and the submit form.

## Setup

**1. Install the dependencies**

```bash
git clone https://github.com/rayedriasat/vjudge-transfer.git
cd vjudge-transfer
pip install -r requirements.txt
```

**2. Download Chrome for Testing and the matching ChromeDriver**

Get both from the [Chrome for Testing downloads](https://googlechromelabs.github.io/chrome-for-testing/) page (same version) and extract them into the project folder:

```text
vjudge-transfer/
├── chrome-win64/          chrome.exe, ...
├── chromedriver-win64/    chromedriver.exe, ...
├── main.py
└── requirements.txt
```

**3. Log in once**

Run `chrome-win64/chrome.exe`, sign in to VJudge and close the browser. The session is saved in the Chrome for Testing profile (`%LOCALAPPDATA%\Google\Chrome for Testing\User Data`) and reused by the script.

**4. Configure** the top of `main.py`:

```python
username        = "your_vjudge_handle"
codeFolderPath  = "C:\\path\\to\\solutions\\"
old_contest_url = "https://vjudge.net/contest/OLD_ID"   # contest to archive
new_contest_url = "https://vjudge.net/contest/NEW_ID"   # re-run to submit to (optional)
start_from      = "A"
stop_at         = "J"
S               = 8      # seconds to wait for page loads
```

![Configuration in main.py](userConfig.png)

**5. Run**

```bash
python main.py
```

By default the script archives only. To also submit, uncomment `submit_code()` in the `__main__` block.

## Fair use

Use this for your **own** submissions: backing up your work, or re-submitting it to a re-run of a contest you already solved. Submitting someone else's code breaks VJudge's rules and the rules of most contests. Keep the delay reasonable so the script does not overload the site.

## Limitations

- Windows paths and the `chrome-win64` layout are assumed. Other platforms need the driver paths in `setup_driver()` changed.
- The script reads VJudge's page structure, so a site redesign can break the selectors.
- Saved files use the `.cpp` extension whatever the submission language.
