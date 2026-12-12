# A ID reader Python take on warehouse shift login

Signs a picker into a shared terminal with their face. Built for ID reader Python in Python.

The worker captures at the station, the match runs against the roster, and the shift starts.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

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

## Full pipeline

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Happy to take fixes — open an issue if something looks off.
