# UGC Video Content Creator Pipeline - Setup Guide

## Quick Start

1. Import `ugc-video-pipeline.json` into n8n
2. Configure the required credentials (see below)
3. Replace placeholder credential IDs in the workflow
4. Activate the workflow and use the form URL

---

## Required Credentials

You need to set up the following credentials in n8n before the workflow will function:

### 1. Google Drive OAuth2

**Credential Type:** `Google Drive OAuth2 API`

**Setup Steps:**
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable the Google Drive API
4. Create OAuth 2.0 credentials (Web application)
5. Add redirect URI: `https://your-n8n-instance/rest/oauth2-credential/callback`
6. Copy Client ID and Client Secret to n8n

**Used by nodes:**
- Upload to Google Drive
- Upload Final Video to Drive

---

### 2. OpenAI API

**Credential Type:** `OpenAI API`

**Setup Steps:**
1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Navigate to API Keys
3. Create a new API key
4. Copy the key to n8n

**Used by nodes:**
- Describe Image
- Image Prompt Generator
- INTRO - Video Prompt Generator
- CONT1 - Video Prompt Generator
- CONT2 - Video Prompt Generator

---

### 3. Gemini API (for Image Generation)

**Credential Type:** `Header Auth`

**Setup Steps:**
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Get your API key
3. In n8n, create Header Auth credential:
   - **Name:** `x-goog-api-key`
   - **Value:** Your Gemini API key

**Used by nodes:**
- Create Image (Gemini)

---

### 4. AI/ML API (for Video Generation)

**Credential Type:** `Header Auth`

**Setup Steps:**
1. Sign up at [AI/ML API](https://api.aimlapi.com/) or your preferred Veo 2/3.1 provider
2. Get your API key
3. In n8n, create Header Auth credential:
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_API_KEY`

**Used by nodes:**
- INTRO - Create Video
- INTRO - Get Video Status
- CONT1 - Create Video
- CONT1 - Get Video Status
- CONT2 - Create Video
- CONT2 - Get Video Status
- Combine Clips
- Get Combination Status

---

## Updating Credential IDs

After creating credentials in n8n, you need to update the placeholder IDs in the workflow:

1. Open the imported workflow in n8n
2. For each node with credentials, click on it
3. Select your created credential from the dropdown
4. Save the workflow

**Placeholder IDs to replace:**
- `GOOGLE_DRIVE_CREDENTIAL_ID` - Your Google Drive OAuth2 credential
- `OPENAI_CREDENTIAL_ID` - Your OpenAI API credential
- `GEMINI_API_CREDENTIAL_ID` - Your Gemini Header Auth credential
- `AIML_API_CREDENTIAL_ID` - Your AI/ML API Header Auth credential

---

## Workflow Structure

```
STEP 1: CREATE IMAGE
[Form Trigger] -> [Google Drive] -> [Describe Image] -> [Image Prompt] -> [Create Image] -> [Wait] -> [Structure Output]
                                                                                                              |
                                                                                                              v
STEP 2: CREATE VIDEO CLIPS (3 Parallel Branches)
                                    +---> [INTRO Prompt] -> [Create Video] -> [Wait] -> [Status] -> [If] -> [Get Video] ----+
                                    |                                                                                        |
[Structure Output] splits to -------+---> [CONT1 Prompt] -> [Create Video] -> [Wait] -> [Status] -> [If] -> [Get Video] ----+---> [Merge]
                                    |                                                                                        |
                                    +---> [CONT2 Prompt] -> [Create Video] -> [Wait] -> [Status] -> [If] -> [Get Video] ----+

STEP 3: COMBINE AND DELIVER
[Merge] -> [Prepare] -> [Combine Clips] -> [Wait] -> [Status] -> [If] -> [Get Final] -> [Upload to Drive] -> [Respond]
```

---

## API Endpoints Used

### Image Generation (Gemini Imagen 3.0)
- **Endpoint:** `https://generativelanguage.googleapis.com/v1beta/models/imagen-3.0-generate-002:predict`
- **Method:** POST

### Video Generation (Veo 2 via AI/ML API)
- **Create:** `https://api.aimlapi.com/v2/generate/video/google/generate`
- **Status:** `https://api.aimlapi.com/v2/generate/video/google/generation_status`
- **Method:** POST (create), GET (status)

### Video Combination
- **Endpoint:** `https://api.aimlapi.com/v2/generate/video/combine`
- **Method:** POST

---

## Alternative Configurations

### Using Different Video APIs

**Google Vertex AI (Direct):**
```
URL: https://us-central1-aiplatform.googleapis.com/v1/projects/YOUR_PROJECT/locations/us-central1/publishers/google/models/veo-2:predictLongRunning
```

**Replicate:**
```
URL: https://api.replicate.com/v1/predictions
```

### Using FFMPEG for Local Video Combination

Replace the "Combine Clips" HTTP Request node with an Execute Command node:

```bash
ffmpeg -i intro.mp4 -i cont1.mp4 -i cont2.mp4 \
  -filter_complex "[0:v][0:a][1:v][1:a][2:v][2:a]concat=n=3:v=1:a=1[outv][outa]" \
  -map "[outv]" -map "[outa]" \
  output.mp4
```

---

## Estimated Costs Per Run

| Service | Estimated Cost |
|---------|----------------|
| OpenAI GPT-4o (5 prompts) | ~$0.15-0.30 |
| Gemini Imagen 3.0 | ~$0.02-0.04 |
| Veo 2 (3x 8-second clips) | ~$1.50-3.00 |
| Video Combination | ~$0.50-1.00 |
| **Total** | **~$2.20-4.40** |

---

## Troubleshooting

### Video Generation Timeout
- Increase wait times in Wait nodes (current: 45 seconds)
- Video generation can take 60-120 seconds

### Status Check Loops
- The workflow has retry loops for status checks
- If a video fails, check the API response in execution logs

### Credential Errors
- Ensure all credentials are properly configured
- Check API key validity and quotas

### Form Not Working
- Ensure workflow is activated
- Use the Production URL (not Test URL) for real submissions

---

## Support

- [n8n Documentation](https://docs.n8n.io/)
- [OpenAI API Docs](https://platform.openai.com/docs/)
- [Google AI Studio](https://aistudio.google.com/)
- [AI/ML API Docs](https://docs.aimlapi.com/)
