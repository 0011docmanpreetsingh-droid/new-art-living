# The New Art of Living™ Financial Discovery Experience

Production-ready Next.js package.

## What is included
- Exact first slide as the first full-screen page
- Tap anywhere to begin
- Floating luxury green/gold design
- Calendly connected: https://calendly.com/0011docmanpreetsingh/30min
- ElevenLabs text-to-speech API route
- Fallback browser voice if ElevenLabs is not configured
- Guide page with your photo
- Video asset included in `/public/intro.mp4`

## Run locally
```bash
npm install
cp .env.example .env.local
# Add your ElevenLabs API key and Voice ID to .env.local
npm run dev
```
Open: http://localhost:3000

## Deploy to Vercel
1. Upload this folder to GitHub.
2. Go to Vercel → New Project → Import GitHub repo.
3. Add Environment Variables:
   - ELEVENLABS_API_KEY
   - ELEVENLABS_VOICE_ID
4. Deploy.

## ElevenLabs voice notes
Choose a warm, premium Indian-English male voice in ElevenLabs.
Use the Voice ID in your Vercel environment variables.
The website will call `/api/tts` securely so your API key is not visible to visitors.
