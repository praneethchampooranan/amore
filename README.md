# Amore - UGC Video Content Creator Pipeline

An n8n workflow for automated UGC (User Generated Content) video creation using AI-powered image and video generation.

## Features

- Form-based input for image upload and description
- AI-powered image analysis and prompt generation
- Parallel video clip generation (Intro + 2 Continuations)
- Automatic video combination into final output
- Google Drive integration for file storage

## Files

- `ugc-video-pipeline.json` - Import-ready n8n workflow
- `WORKFLOW_SETUP.md` - Detailed setup and configuration guide
- `.env.example` - Environment variables template

## Quick Start

1. Import `ugc-video-pipeline.json` into your n8n instance
2. Configure credentials (see `WORKFLOW_SETUP.md`)
3. Activate the workflow
4. Submit the form to generate UGC videos

## Required Services

- OpenAI API (GPT-4o)
- Google Gemini API (Imagen 3.0)
- AI/ML API or similar (Veo 2 video generation)
- Google Drive (file storage)

## Workflow Overview

```
Step 1: Create Image
  Form -> Upload -> AI Description -> Image Generation

Step 2: Create Video Clips (Parallel)
  -> INTRO clip (8 seconds)
  -> CONTINUATION 1 (8 seconds)
  -> CONTINUATION 2 (8 seconds)

Step 3: Combine & Deliver
  Merge -> Combine -> Upload -> Response
```

## Cost Estimate

~$2-5 per video generation (varies by API usage)