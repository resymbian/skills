# Qembian (Virtual Nokia E51)

`qembian/` is the Symbian OS 9.2 / S60 3rd FP1 (Nokia E51) emulator in the workspace, controlled via `tools/sydb/sydb.py` or the root script `./run-e51.sh`.

## Quick start with window and audio

```sh
./run-e51.sh
# or with a larger window:
./run-e51.sh --scale 1.5
```

Default instance: `e51-test` (`qembian/build/instances/e51-test/`). The full session log is saved to `qembian/build/instances/e51-test/logs/latest.log`.

## Headless usage for automated testing (`sydb.py`)

From `qembian/`:

```sh
# 1. Start the instance in the background and wait for the agent to be ready
python3 tools/sydb/sydb.py --instance e51-test start

# 2. Check status / processes / installed apps
python3 tools/sydb/sydb.py --instance e51-test status
python3 tools/sydb/sydb.py --instance e51-test apps

# 3. Install a .sisx (no installer UI) or push a .jar/.jad to E:\
python3 tools/sydb/sydb.py --instance e51-test sis install ../path/to/app.sisx
python3 tools/sydb/sydb.py --instance e51-test push ../path/to/App.jar 'E:\App.jar'
python3 tools/sydb/sydb.py --instance e51-test push ../path/to/App.jad 'E:\App.jad'

# 4. Capture screenshots and inject keys
python3 tools/sydb/sydb.py --instance e51-test screenshot /tmp/e51.png
python3 tools/sydb/sydb.py --instance e51-test key down ok

# 5. Stop the instance
python3 tools/sydb/sydb.py --instance e51-test stop
```

## Important notes
* Do not run two instances against the same session directory simultaneously (`stop` before `start`).
* To view real-time system/MIDlet logs: `qembian/build/instances/e51-test/serial.log`.
* Full internal documentation in `qembian/README.md` and `qembian/docs/sydb.md`.
