# IP Info Finder

A small Flask web app to look up geolocation and organization information for an IP address using the ipapi.co public API.

## Features

- Simple web UI to enter an IP address and view details.
- Uses `ipapi.co` for lookup (JSON API).
- Minimal dependencies: Flask and requests.

## Requirements

- Python 3.8+
- See `requirements.txt` for exact pinned versions.

## Installation

1. Clone the repository:

	git clone <your-repo-url>
	cd ip_info_finder

2. (Optional) Create a virtual environment and activate it:

	python -m venv venv
	.\venv\Scripts\Activate.ps1    # PowerShell on Windows

3. Install dependencies:

	pip install -r requirements.txt

## Running the app

Run the Flask app from the project root:

	python app.py

By default the app runs in debug mode and will be available at http://127.0.0.1:5000/

Open the root URL and enter an IP address to look up (e.g., `8.8.8.8`).

## How it works

- The web form posts the IP address to `/lookup`.
- The route calls `utils/ip_lookup.py` -> `lookup_ip(ip)` which performs a GET to `https://ipapi.co/{ip}/json/`.
- The JSON response is parsed and returned to the `result.html` template, which displays the information or an error message.

## Project structure

- `app.py` — Flask application and routes
- `utils/ip_lookup.py` — wrapper around the ipapi.co API
- `templates/` — `index.html` (form) and `result.html` (display)
- `static/` — CSS and JS
- `tests/test_ip_lookup.py` — minimal test calling `lookup_ip`

## Testing

Run tests with pytest:

	pytest -q

Note: The test calls the external ipapi.co endpoint. Tests may fail if the service is down or rate-limited.

## Notes and caveats

- ipapi.co may enforce rate limits for anonymous requests. For production use consider obtaining an API key or using a paid plan.
- `lookup_ip` uses a short timeout; network errors return an error dict which the template displays.

## License & Credits

Small demo project. Replace this with your preferred license and author information.



