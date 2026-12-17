# Black Star · Privacy Check

Work through device privacy settings and keep a personal checklist of the changes you make.

![Running Black Star · Privacy Check interface](docs/interface.webp)

## Run locally

Use Python 3.12. Only the Python standard library is needed.

```sh
python run.py
```

Open [127.0.0.1:8090](http://127.0.0.1:8090/). Stop the server with Ctrl+C before starting another tool on this port. Keep the server on loopback.

## Using Privacy Check

Choose a platform, follow a settings path and check off completed steps. Use **Reset** to clear the checklist.

## Data and limitations

Progress stays in browser storage for this origin. The app cannot read or change device settings.

## Browser check

Tick a checklist item, reset it and verify that it is unchecked. To run the included check, install the test dependencies in a clean environment after the steps above and stop the app first.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_browser.py
```

[Black Star suite](https://github.com/kozimateo/blackstar) · [AGPL-3.0](LICENSE)
