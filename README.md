# Witness-Guided Facial Reconstruction

![Home page: describe a face, see it, compare it](docs/cover.jpg)

A witness describes a person one feature at a time, and a 3D face in the browser changes with every answer.

[Setup and user guide](docs/SETUP.md)

> An academic prototype. All people, records, fingerprints and crimes in it are fictional, and similarity scores do not establish identity.

## What it does

- **Build a face** from questions about face shape, hair, eyes, nose, mouth, facial hair and marks.
- **Look at it differently:** pencil sketch, 360° head, older or younger, with or without a beard.
- **Compare it** against a synthetic reference set and 25 fictional records.
- **Export it** as a poster (PNG or PDF) or a printable case report.

## Run it locally

You need Python 3.10 or newer and Node.js 18 or newer. On Windows, double-click `start.bat`. Otherwise:

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app:app --port 8000
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

## How it works

| Stage | How |
|---|---|
| Structured profile | `backend/schema.py`: every answer is a structured attribute |
| 3D face | One 3D head mesh in the browser (Three.js). Each answer reshapes the mesh and paints eyes, brows, lips, beard, skin tone, marks and ageing in a shader; hair is a shell, glasses are 3D geometry |
| Pencil sketch | Dodge-blend + edge pass over the face image |
| Compare | OpenCV YuNet face detector + SFace embeddings (CPU), cosine similarity on a synthetic reference set |
| Match Database | The face's structured features are compared, weighted, with each record's features, plus age and marks, giving a match accuracy % |
| Fingerprints | Generated ridge patterns (loop, whorl, arch); not real prints |
| Wanted poster | Drawn on an HTML canvas in the browser, exported as PNG or printed to PDF |

## Project layout

```
backend/            Python FastAPI server (cases, images, face recognition, photo step)
  app.py            API endpoints
  schema.py         every witness question and answer option
  photoreal.py      optional realistic-photo step
  models/           face detection + recognition models (CPU, included)
  data/             database, saved images and reference faces
frontend/           React + Three.js web app
  src/studio/       3D face model, shaders, rendering
  src/felons/       Convicted Felons data, mugshots, fingerprints, matching
  src/components/   case steps (Describe, Explore, Compare, Match Database, Suspect & Witnesses, Export, Report)
  public/felons/    the 25 mugshot photos
start.bat           one-click start for Windows
```

## Limitations
Witness descriptions are uncertain, and generated faces are approximations. The female 3D face is reshaped from a
male head scan, so it is less convincing than the male one. Match scores are a demo of the workflow, not biometric
identification.

## Credits
Head mesh: "Lee Perry-Smith head scan" (Infinite-Realities), licensed CC BY 3.0, via the three.js examples.
Mugshot photos: generated with Pollinations.ai; they don't show real people.
