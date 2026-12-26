# Smart Shopping Assistant

A shopper can filter products by aisle, build a basket and ask for a suggestion within a budget. The Flask backend checks the returned total against the requested budget. The project uses a mock assistant for local testing.

[Open the storefront](https://hacker794.github.io/Smart-Shopping-Assistant/) · [Responsible AI](Responsible-AI.md) · [Security report](security-report.md) · [Threat model](threat-model.md)

## What works where?

| Feature | Where it runs |
| --- | --- |
| Product search and filters | Browser, using the hosted products API |
| Basket totals | Browser |
| Weather | Browser, using Open-Meteo |
| Budget suggestions | Flask backend with a reachable assistant service |

The public site does not include a hosted copy of the local mock assistant. The catalogue depends on an external service, which may take time to respond.

## Run a local demo

From the repository root, with a Python virtual environment active, run `python3 -m pip install -r requirements.txt`.

The checked-in [frontend](script.js) calls `https://smart-shopping-assistant-api.onrender.com` for products and suggestions. **To test the local backend**, change both occurrences of that API base URL to `http://127.0.0.1:5000` in your local copy of `script.js`. Keep the paths after the host unchanged. Do not commit the local addresses to the deployed site.

Run each command in a separate terminal from the project root:

| Service | Command | Port |
| --- | --- | ---: |
| Mock assistant | `python3 mock_llm_server.py` | 5050 |
| Flask API | `python3 app.py` | 5000 |
| Frontend | `python3 -m http.server 5500` | 5500 |

Open [the local storefront](http://127.0.0.1:5500). Try asking for breakfast for two under £8. Compare the listed items with the catalogue and add up the prices. Stop the mock server and repeat the request to see how the interface handles an unavailable service.

## How the budget check works

The backend extracts a budget and compares it with the total reported by the assistant. If the total is too high, the backend retries once before rejecting the suggestion. This check cannot guarantee the listed items add up correctly. A stronger version would look up each product by ID and calculate the basket total independently.

## Further reading

[Original project notes and reflection](PROJECT-NOTES.md) · [Prompt library](prompt-library.md) · [Flask API](app.py) · [Mock assistant](mock_llm_server.py)

Created by Dominic as part of the Knull Work Experience Programme.
