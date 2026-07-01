# The New Art of Living — Real Website Package

This is a deployable Next.js website for Vercel.

## What is included
- Exact first slide as full first screen
- Tap anywhere to begin
- Floating luxury green/gold design
- Welcome video page
- Interactive financial discovery questions
- Meet Your Guide section with your photo
- Calendly popup connected to: https://calendly.com/0011docmanpreetsingh/30min
- ElevenLabs AI voice route with browser voice fallback

## Deploy to Vercel
1. Create a GitHub account.
2. Create a new GitHub repository named `new-art-of-living`.
3. Upload ALL files from this folder directly into the repository root.
   You should see `package.json`, `app`, `public`, and `next.config.js` on the first GitHub page.
4. Go to Vercel.com and sign in with GitHub.
5. Click Add New Project.
6. Import your `new-art-of-living` repository.
7. Click Deploy.

## Add ElevenLabs voice
In Vercel, open the project:
Settings → Environment Variables

Add:
- ELEVENLABS_API_KEY = your ElevenLabs API key
- ELEVENLABS_VOICE_ID = your selected ElevenLabs voice ID

Then click Deployments → Redeploy.

If you do not add ElevenLabs details, the site still works using browser voice fallback.

## Common Vercel error: NOT_FOUND
This usually means you uploaded the whole folder inside another folder.
Correct: `package.json` must be visible at repository root.
Wrong: repository only shows one folder and package.json is inside it.
