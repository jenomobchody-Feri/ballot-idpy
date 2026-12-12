# Proxy voting check (ID reader Python, Python)

Verifies a proxy before they cast a vote on someone's behalf. Built for ID reader Python in Python.

The proxy records a short selfie that is matched to their registered photo before the vote opens.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Going further

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Happy to take fixes — open an issue if something looks off.
