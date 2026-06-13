# Nexur.AI — Emotion-Aware Storytelling

Built for **HACKTRIX 2.0** (Top 10 Finalist, Sri Krishna College of Technology, March 2024).

Nexur.AI generates stories using GPT-3.5, creates scene illustrations with DALL-E 2, and reads them aloud via OpenAI TTS. What makes it different: it captures the user's real facial emotion through a webcam and folds that into the story's tone.

## How it works

1. User enters a prompt and picks a base emotion (Happy, Mysterious, Sad, etc.)
2. Optionally: clicks "Capture Emotion" — the app snapshots your face, sends it to the Hume AI API, and extracts your top 5 detected emotions
3. These detected emotions blend into the generation prompt: `"Write a mysterious story: {user_prompt} with [Curious, Anticipation, Calm, ...]"`
4. GPT-3.5-turbo-instruct generates the story
5. DALL-E 2 generates up to 5 scene images (one per 100-word chunk)
6. TTS-1 converts the story to audio — plays inline in Streamlit

## Stack

- `streamlit` — UI
- `openai` — GPT-3.5, DALL-E 2, TTS-1
- `hume` — facial emotion detection via HumeStreamClient
- `opencv-python` — webcam capture

## Run locally

```bash
pip install streamlit openai hume opencv-python
```

Add your API keys:
```python
# storyteller.py
client = OpenAI(api_key="YOUR_OPENAI_KEY")

# face.py
client = HumeStreamClient("YOUR_HUME_KEY")
```

```bash
streamlit run storyteller.py
```

## Files

- `storyteller.py` — main Streamlit app (story generation, image, audio)
- `face.py` — webcam capture + Hume emotion extraction

---

Built by Team Nexus for HACKTRIX 2.0.
