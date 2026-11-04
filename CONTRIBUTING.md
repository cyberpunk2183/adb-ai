# Contributing to ADB-AI

Thanks for helping out. This is a small, dependency-free project, so
contributing is deliberately low-ceremony.

## Run the tests and the linter

The test suite is pure Python and needs **no device connected**:

```bash
python -m unittest discover -s tests
ruff check .
```

Both should pass before you open a pull request. `ruff`'s configuration lives in
`pyproject.toml` (`[tool.ruff]`); install it with `pip install ruff` if you do
not have it.

## Add an app alias

App aliases turn a name a human would say (`netflix`) into the package names to
try on the device. They live in one dict, `ALIASES`, in
[`adbai/apps.py`](adbai/apps.py):

```python
ALIASES: dict[str, list[str]] = {
    "youtube": ["com.google.android.youtube.tv", "com.google.android.youtube"],
    "netflix": ["com.netflix.ninja", "com.netflix.mediaclient"],
    ...
}
```

To add one:

1. Add a lowercase key with the name people actually say.
2. Give it a **list of candidate package names, most-likely first**. The TV
   build of an app usually comes before the phone build, because that is what a
   living-room device tends to have — `open` tries each in order and uses the
   first that is installed.
3. Find the real package name with `adb-ai apps` (or `adb-ai apps --all`) on a
   device that has the app, or from the app's Play Store URL
   (`.../details?id=<package>`).

App aliases for services **outside Brazil and the US** are especially welcome.

## Report a device quirk

Android builds differ in small, maddening ways (corrupted screenshots, a missing
`grep`, keys that get dropped from a menu). If you hit one, open an issue using
the **Device bug** template and include:

- the device model and Android version,
- your host system (Linux / macOS / Windows / Termux),
- the output of `adb-ai doctor`,
- what you ran and what happened.

That is usually enough to reproduce and fix it.
