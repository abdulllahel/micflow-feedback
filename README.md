# MicFlow feedback form

A simple multi-step feedback form for MicFlow, a free alternative to paid dictation apps.
13 steps, 5 captcha types, and the usual form inputs. A single static `index.html`, no build step.

## Receiving responses

By default answers stay in the respondent's browser and they can download them as JSON.
To collect responses, set `ENDPOINT` near the top of the script in `index.html` to a form backend
that accepts a JSON POST (Formspree, Web3Forms, a Google Apps Script web app, ...).
