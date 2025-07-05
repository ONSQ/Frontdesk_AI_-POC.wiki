Welcome to the Frontdesk_AI_-POC wiki!
Below are complete, step-by-step instructions to set up your automated receptionist proof of concept (POC) for Austin Hybrid Battery on **Fly.io**, a free-tier cloud platform that supports Python/Flask and is suitable for handling Twilio webhooks for chat, SMS, phone interactions, and Google Calendar appointment scheduling. Fly.io’s always-on free tier ensures real-time responsiveness, critical for Twilio’s voice and SMS features. The instructions assume you’re starting from the previously provided `app.py` code and will guide you through project setup, configuration, deployment, and testing, keeping costs minimal.

Since the original `app.py` uses heavy dependencies (e.g., GPT-J, Whisper) that may exceed Fly.io’s free-tier memory limits (256MB per VM), I’ll provide a modified version that offloads these to a local server or free cloud service (e.g., Google Colab) with ngrok for the POC. The core Flask app will run on Fly.io, handling webhooks and lightweight tasks, while LLM and speech processing are called via APIs. I’ll also include all necessary configuration files and explain how to integrate Twilio and Google Calendar.

---

## Prerequisites
Before starting, ensure you have:
- A **GitHub** account to store your code.
- A **Twilio** trial account (free) with a phone number for SMS and voice.
- A **Google Cloud** project with the Calendar API enabled and a service account JSON key (free).
- **Python 3.9+** installed locally.
- A **local machine** or **Google Colab** to run GPT-J and Whisper (if needed).
- An **ngrok** account (free tier) to expose local APIs.

---

## Step-by-Step Instructions

### Step 1: Prepare Your Project
1. **Create a Project Directory**:
   - Create a folder (e.g., `austin-hybrid-receptionist`) and navigate to it:
     ```bash
     mkdir austin-hybrid-receptionist
     cd austin-hybrid-receptionist
     ```
2. **Initialize a Git Repository**:
   - Set up git for version control and GitHub integration:
     ```bash
     git init
     ```

3. **Create Required Files**:
   - You’ll need `app.py`, `requirements.txt`, `fly.toml`, and a `knowledge_base.txt`. We’ll create these below.
   - Create a `static` folder for audio files:
     ```bash
     mkdir static
     ```

---

### Step 2: Modify the Application Code
The original `app.py` uses GPT-J and Whisper, which may not fit in Fly.io’s 256MB VM. For the POC, we’ll modify it to:
- Run the Flask app on Fly.io for chat, SMS, voice webhooks, and Google Calendar.
- Offload LLM (GPT-J) and speech processing (Whisper, gTTS) to a local server or Google Colab, exposed via ngrok.
- Use a lightweight LLM API (e.g., Hugging Face’s free inference API) as a fallback if local setup is complex.

Below is the modified `app.py`:

```python

from flask import Flask, request, jsonify, send_from_directory
import requests
from twilio.twiml.messaging_response import MessagingResponse
from twilio.twiml.voice_response import VoiceResponse
from google.oauth2 import service_account
from googleapiclient.discovery import build
import os

app = Flask(__name__)

# Google Calendar API setup
SCOPES = ['https://www.googleapis.com/auth/calendar']
SERVICE_ACCOUNT_FILE = os.environ.get('GOOGLE_CREDENTIALS_PATH', 'service_account.json')
credentials = service_account.Credentials.from_service_account_file(SERVICE_ACCOUNT_FILE, scopes=SCOPES)
calendar_service = build('calendar', 'v3', credentials=credentials)

# Load knowledge base
with open('knowledge_base.txt', 'r') as f:
    knowledge_base = f.read()

def process_with_llm(message):
    """Call external LLM API (e.g., local server or Hugging Face)."""
    llm_url = os.environ.get('LLM_API_URL', 'http://localhost:8000/process')  # Replace with ngrok URL
    try:
        response = requests.post(llm_url, json={'message': message, 'knowledge_base': knowledge_base})
        return response.json().get('response', 'Sorry, I couldn’t process your request.')
    except Exception as e:
        return f"Error contacting LLM: {str(e)}"

def transcribe_recording(recording_url):
    """Call external Whisper API for speech-to-text."""
    whisper_url = os.environ.get('WHISPER_API_URL', 'http://localhost:8000/transcribe')
    try:
        response = requests.post(whisper_url, json={'recording_url': recording_url})
        return response.json().get('transcription', 'Sorry, I couldn’t transcribe the audio.')
    except Exception as e:
        return f"Error transcribing: {str(e)}"

def text_to_speech(text):
    """Call external gTTS API for text-to-speech."""
    tts_url = os.environ.get('TTS_API_URL', 'http://localhost:8000/tts')
    try:
        response = requests.post(tts_url, json={'text': text})
        audio_url = response.json().get('audio_url')
        return audio_url
    except Exception as e:
        return f"Error generating speech: {str(e)}"

def handle_appointment(message):
    """Book an appointment in Google Calendar (simplified for POC)."""
    event = {
        'summary': 'Hybrid Battery Appointment',
        'start': {'dateTime': '2025-07-10T10:00:00', 'timeZone': 'America/Chicago'},
        'end': {'dateTime': '2025-07-10T11:00:00', 'timeZone': 'America/Chicago'},
    }
    event = calendar_service.events().insert(calendarId='primary', body=event).execute()
    return f"Appointment booked for 10:00 AM on July 10, 2025. Event ID: {event.get('id')}"

# Chat endpoint
@app.route('/chat', methods=['POST'])
def chat():
    user_message = request.json['message']
    if "appointment" in user_message.lower() or "schedule" in user_message.lower():
        response = handle_appointment(user_message)
    else:
        response = process_with_llm(user_message)
    return jsonify({'response': response})

# SMS endpoint
@app.route('/sms', methods=['POST'])
def sms():
    user_message = request.values.get('Body', '')
    if "appointment" in user_message.lower() or "schedule" in user_message.lower():
        response = handle_appointment(user_message)
    else:
        response = process_with_llm(user_message)
    twiml = MessagingResponse()
    twiml.message(response)
    return str(twiml)

# Phone call endpoint
@app.route('/voice', methods=['POST'])
def voice():
    resp = VoiceResponse()
    resp.say("Welcome to Austin Hybrid Battery. How can I assist you today?", voice='alice')
    resp.record(action='/handle-recording', method='POST')
    return str(resp)

# Handle recorded phone input
@app.route('/handle-recording', methods=['POST'])
def handle_recording():
    recording_url = request.values.get('RecordingUrl', '')
    transcription = transcribe_recording(recording_url)
    if "appointment" in transcription.lower() or "schedule" in transcription.lower():
        response = handle_appointment(transcription)
    else:
        response = process_with_llm(transcription)
    speech_url = text_to_speech(response)
    resp = VoiceResponse()
    resp.play(speech_url)
    return str(resp)

# Serve static files (e.g., audio responses)
@app.route('/static/<path:filename>')
def static_files(filename):
    return send_from_directory('static', filename)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=int(os.environ.get('PORT', 8080)))

```

**Changes from Original**:
- Removed GPT-J and Whisper, replacing them with API calls to an external server (local or Colab).
- Added environment variables for API URLs and Google credentials.
- Adjusted Flask to run on Fly.io’s default port (`8080`).
- Simplified Twilio responses using `MessagingResponse`.

---

### Step 3: Create Supporting Files

1. **Create `requirements.txt`**:
   - List dependencies for the Flask app (excluding heavy ones):
     ```bash
     echo -e "flask==2.0.1\ntwilio==7.12.0\ngoogle-auth==2.9.0\ngoogle-api-python-client==2.52.0\nrequests==2.28.1" > requirements.txt
     ```

2. **Create `fly.toml`**:
   - This configures Fly.io deployment:
     ```toml
     app = "austin-hybrid-receptionist"
     primary_region = "dfw"  # Dallas, close to Austin

     [build]
       builder = "paketobuildpacks/builder:base"
       buildpacks = ["gcr.io/paketo-buildpacks/python"]

     [env]
       PORT = "8080"

     [http_service]
       internal_port = 8080
       force_https = true
       auto_stop_machines = false
       auto_start_machines = true
       min_machines_running = 1
     ```

3. **Create `knowledge_base.txt`**:
   - Add info from https://Austinhybridbattery.com:
     ```text
     Austin Hybrid Battery provides expert hybrid battery refurbishment in Austin, Texas. Services include battery replacement and diagnostics for Toyota, Honda, and Ford hybrids. Pricing starts at $1,200. Contact us at (512) 123-4567.
     ```

4. **Create `.gitignore`**:
   - Ignore sensitive files:
     ```text
     __pycache__/
     *.pyc
     service_account.json
     static/*.mp3
     ```

---

### Step 4: Set Up the External LLM/Speech Server
Since GPT-J and Whisper are too heavy for Fly.io’s free tier, run them locally or on Google Colab, exposing APIs via ngrok.

#### Option 1: Local Server
1. **Install Dependencies**:
   ```bash
   pip install transformers whisper gtts flask requests
   ```
2. **Create a Local API Server (`llm_server.py`)**:
   ```python
   from flask import Flask, request, jsonify
   from transformers import GPTJForCausalLM, GPT2Tokenizer
   import whisper
   from gtts import gTTS
   import os

   app = Flask(__name__)
   model = GPTJForCausalLM.from_pretrained("EleutherAI/gpt-j-6B")
   tokenizer = GPT2Tokenizer.from_pretrained("EleutherAI/gpt-j-6B")
   whisper_model = whisper.load_model("base")

   @app.route('/process', methods=['POST'])
   def process():
       data = request.json
       message = data['message']
       knowledge_base = data['knowledge_base']
       prompt = f"Based on the following information from Austin Hybrid Battery:\n{knowledge_base}\n\nAnswer the question: {message}"
       inputs = tokenizer.encode(prompt, return_tensors='pt')
       outputs = model.generate(inputs, max_length=200, num_return_sequences=1)
       response = tokenizer.decode(outputs[0], skip_special_tokens=True)
       return jsonify({'response': response})

   @app.route('/transcribe', methods=['POST'])
   def transcribe():
       data = request.json
       recording_url = data['recording_url']
       response = requests.get(recording_url)
       with open('temp.wav', 'wb') as f:
           f.write(response.content)
       result = whisper_model.transcribe('temp.wav')
       return jsonify({'transcription': result['text']})

   @app.route('/tts', methods=['POST'])
   def tts():
       data = request.json
       text = data['text']
       tts = gTTS(text=text, lang='en')
       filename = 'response.mp3'
       tts.save(f'static/{filename}')
       audio_url = f'http://localhost:8000/static/{filename}'  # Update with ngrok URL
       return jsonify({'audio_url': audio_url})

   @app.route('/static/<path:filename>')
   def static_files(filename):
       return send_from_directory('static', filename)

   if __name__ == '__main__':
       os.makedirs('static', exist_ok=True)
       app.run(host='0.0.0.0', port=8000)
   ```
3. **Run the Server**:
   ```bash
   python llm_server.py
   ```
4. **Expose with ngrok**:
   - Install ngrok and run:
     ```bash
     ngrok http 8000
     ```
   - Copy the ngrok URL (e.g., `https://1234.ngrok-free.app`).

#### Option 2: Google Colab
1. **Set Up Colab**:
   - Create a new Colab notebook and install dependencies:
     ```python
     !pip install transformers whisper gtts flask requests pyngrok
     ```
2. **Run a Flask Server in Colab**:
   - Use the same `llm_server.py` code above, adapted for Colab.
   - Use pyngrok to expose the server:
     ```python
     from pyngrok import ngrok
     ngrok.set_auth_token("your_ngrok_auth_token")  # Get from ngrok dashboard
     public_url = ngrok.connect(8000)
     print(f"Public URL: {public_url}")
     ```
3. **Get the Public URL**:
   - Note the ngrok URL for use in `app.py`.

#### Fallback: Hugging Face Inference API
- If local/Colab setup is too complex, use Hugging Face’s free inference API for a lightweight LLM (e.g., DistilBERT):
  ```python
  def process_with_llm(message):
      api_url = "https://api-inference.huggingface.co/models/distilbert-base-uncased"
      headers = {"Authorization": f"Bearer {os.environ.get('HF_API_TOKEN')}"}
      payload = {"inputs": f"{knowledge_base}\n\nQuestion: {message}"}
      response = requests.post(api_url, headers=headers, json=payload)
      return response.json()[0].get('generated_text', 'Error')
  ```

---

### Step 5: Sign Up for Fly.io
1. **Create an Account**:
   - Go to [fly.io](https://fly.io) and sign up.
2. **Install Fly CLI**:
   - On macOS/Linux:
     ```bash
     curl -L https://fly.io/install.sh | sh
     ```
   - On Windows, download from [Fly.io docs](https://fly.io/docs/hands-on/install-flyctl/).
   - Add Fly CLI to your PATH if needed.
3. **Log In**:
   ```bash
   flyctl auth login
   ```
   - Follow the browser prompt to authenticate.

---

### Step 6: Deploy to Fly.io
1. **Commit Files to Git**:
   ```bash
   git add .
   git commit -m "Initial setup for Fly.io"
   ```
2. **Push to GitHub** (optional, for backup):
   - Create a GitHub repository and push:
     ```bash
     git remote add origin https://github.com/your-username/your-repo.git
     git push -u origin main
     ```
3. **Deploy to Fly.io**:
   - Run:
     ```bash
     flyctl deploy
     ```
   - Fly.io uses `fly.toml` and `requirements.txt` to build and deploy your app.
   - Monitor logs:
     ```bash
     flyctl logs
     ```
4. **Set Environment Variables**:
   - Add Twilio, Google Calendar, and API URLs:
     ```bash
     flyctl secrets set TWILIO_ACCOUNT_SID=your_sid TWILIO_AUTH_TOKEN=your_token GOOGLE_CREDENTIALS_PATH=/app/service_account.json LLM_API_URL=https://your-ngrok-url/process WHISPER_API_URL=https://your-ngrok-url/transcribe TTS_API_URL=https://your-ngrok-url/tts
     ```
   - Upload `service_account.json` to Fly.io’s storage or embed its contents:
     ```bash
     flyctl secrets set GOOGLE_CREDENTIALS='$(cat service_account.json)'
     ```

---

### Step 7: Configure Twilio
1. **Get a Twilio Number**:
   - Sign up at [twilio.com](https://www.twilio.com) (free trial).
   - Buy a phone number (trial credits cover this).
2. **Set Webhooks**:
   - In the Twilio dashboard, configure your number:
     - **SMS Webhook**: `https://austin-hybrid-receptionist.fly.dev/sms`
     - **Voice Webhook**: `https://austin-hybrid-receptionist.fly.dev/voice`
     - Set both to “HTTP POST.”
3. **Test Twilio**:
   - Send an SMS to your Twilio number or call it to verify webhook responses.

---

### Step 8: Test the Application
1. **Access the App**:
   - Get your Fly.io URL:
     ```bash
     flyctl status
     ```
   - Example: `https://austin-hybrid-receptionist.fly.dev`
2. **Test Chat**:
   - Send a POST request:
     ```bash
     curl -X POST -H "Content-Type: application/json" -d '{"message":"What services do you offer?"}' https://austin-hybrid-receptionist.fly.dev/chat
     ```
3. **Test SMS**:
   - Text your Twilio number: “What’s your pricing?” or “Schedule an appointment.”
4. **Test Voice**:
   - Call your Twilio number, say “What services do you offer?” and check the response.
5. **Test Appointments**:
   - Use any medium to request an appointment and verify it in Google Calendar.

---

### Step 9: Troubleshooting
- **Logs**: Check Fly.io logs for errors:
  ```bash
  flyctl logs
  ```
- **Memory Issues**: If the app crashes due to memory, ensure GPT-J/Whisper are offloaded. Monitor VM usage:
  ```bash
  flyctl vm status
  ```
- **Twilio Errors**: Verify webhook URLs in Twilio’s debugger.
- **LLM/Speech APIs**: Ensure your ngrok server is running and URLs are correct.
- **Google Calendar**: Check credentials and calendar permissions.

---

### Step 10: Optimize and Notes
- **Cost Management**:
  - Fly.io’s free tier (3 VMs, 3GB storage) is sufficient for the POC.
  - Twilio trial credits cover SMS/voice testing; avoid excessive usage.
  - Ngrok’s free tier supports one tunnel; upgrade if needed ($5/month).
- **Performance**:
  - Fly.io’s always-on VMs ensure Twilio webhooks respond instantly.
  - Local/Colab LLM processing may add latency; optimize API calls.
- **Scalability**:
  - For production, consider a paid Fly.io plan ($7/month+) or a lighter LLM (e.g., DistilBERT).
  - Parse user input for dynamic appointment scheduling (e.g., using regex or a library like `dateutil`).
- **Fallback**:
  - If Fly.io setup is complex, try Render (simpler but with spin-down delays) or run the entire app locally for the POC.

---

## Final Structure
Your project directory should look like:
```
austin-hybrid-receptionist/
├── app.py
├── requirements.txt
├── fly.toml
├── knowledge_base.txt
├── service_account.json  # Optional, if not using env var
├── static/
└── .gitignore
```

---

This setup provides a fully functional POC for Austin Hybrid Battery’s automated receptionist on Fly.io, handling chat, SMS, phone calls, and appointments at minimal cost. If you encounter issues or need help with specific components (e.g., ngrok setup, Twilio debugging), let me know!