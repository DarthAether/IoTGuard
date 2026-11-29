# IoTGuard

IoTGuard is my personal PySide6 prototype for checking smart-home commands with local rules and Gemini-assisted risk explanations.

## Why

The same command can carry different risks depending on the device and who issues it. I wanted to see how local permission checks and a plain-language explanation could help someone review a command before acting on it.

## What I built

- Built a desktop interface for reviewing commands, simulated device state, and command history.
- Added user permissions, PIN checks, and local rules for selected device actions.
- Connected Gemini to explain risks and suggest alternatives. The desktop interface also demonstrates tray notifications for flagged commands.

## How it works

1. The desktop app takes a user, target device, and command. The backend tracks device state locally and checks permissions and rules.
2. The Gemini worker requests a risk explanation. The UI displays the result and records it in command history.
3. The lightweight API in `demo/api.py` uses rule-based responses and simulated device state. It runs independently of Gemini.

## How to run

Use Python 3.11 or later. For the rule-based local demo, run the following from the repository root and open [the local API docs](http://127.0.0.1:8000/docs).

```bash
python -m venv .venv
# Activate .venv for your shell.
python -m pip install -r demo/requirements.txt
python -m uvicorn demo.api:app --host 127.0.0.1 --port 8000
```

To try the desktop prototype in a separate environment, install `requirements.txt`, set `GOOGLE_API_KEY` in your local `.env`, and run `python app/main.py`. The desktop integration depends on the Gemini model configured in `backend/gemini_worker.py` being available to your key.

## Results and limitations

The prototype shows command explanations, history, and state changes on simulated devices. It has no benchmark for the accuracy of Gemini's assessments and provides no validation for real smart-home deployments. The desktop app and the demo API exercise different paths.

## What I'd do next

Build a labeled set of example commands to compare rule and Gemini outputs. Make the Gemini model configurable and add an offline test for the fallback behavior.

## License

See the [MIT license](LICENSE).
