# flask-twilio-video

This is a simple web-based video conferencing application using Flask and Twilio Programmable Video. Alongside video it also includes text chat (Twilio Conversations) and screen sharing.

![Screenshot](screenshot.jpg)

Updated in August 2026 for current framework and library versions (Flask 3.x, twilio-python 9.x, Twilio Video JS 2.35.x, and Twilio Conversations classic JS 2.x). Requires Python 3.11 or newer.

## Installation Instructions

To install the application on your system follow these steps:

1. [Create a Twilio account](https://www.twilio.com/referral/7fB3Je) (if you don't have one yet). It's free!
2. [Generate an API Key](https://www.twilio.com/console/project/api-keys) for your account.
3. Clone this repository
4. Create a virtualenv and install the requirements with `pip install -r requirements.txt`
5. Create a *.env* file by copying the *.env.template* file. Fill out the values for your Twilio account's SID, API Key SID and API Key Secret.
6. Execute `python app.py` to start the server.
7. Navigate to *http://localhost:5000* on your web browser. Connecting to the service from a phone or another computer may not work, as browsers require a secure (HTTPS) connection to give access to the media APIs. In that case, use [ngrok](https://ngrok.com/) to give your application a temporary HTTPS URL. ngrok now requires a free account and an authtoken: sign up, run `ngrok config add-authtoken <your-token>`, then start a tunnel with `ngrok http 5000`.

Click on the image to watch me set up and install the project on my laptop:

[![Twilio Video App installation walkthrough](https://img.youtube.com/vi/5hdrW6yEwro/hqdefault.jpg)](https://www.youtube.com/watch?v=5hdrW6yEwro)
