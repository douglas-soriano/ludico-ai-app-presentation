# Lúdico

**An AI creative studio for turning books into audiovisual story experiences.**

Lúdico helps authors bring a book chapter to life with characters, voices, scenes, sound effects, narration, and final video export.

The goal is simple: give authors a studio where they can direct their own story.

![Lúdico](assets/ludico-hero.png)

---

## Demo Videos

<table>
  <tr>
    <td width="50%">App Overview</td>
    <td width="50%">Generated Audiovisual Episode (w/ Áudio)</td>
  </tr>
  <tr>
    <td width="50%">
      <video src="https://github.com/user-attachments/assets/7eb4d2ed-9736-4ffe-8d2b-551f616f0ff7" controls width="100%"></video>
    </td>
    <td width="50%">
      <video src="https://github.com/user-attachments/assets/258de86a-d922-4d49-921d-bb9c45daeda3" controls width="100%"></video>
    </td>
  </tr>
</table>

---

## What is Lúdico?

Lúdico is an AI-assisted creative studio for authors.

An author uploads a book, selects a chapter, reviews the extracted characters and story structure, defines how characters should look and sound, approves scenes, adds sound effects, and exports an audiovisual version of the chapter.

The final output is an MP4 experience with:

* generated scenes;
* narration;
* character voices;
* sound effects;
* ambient layers;
* image/video composition;
* final FFmpeg export.

The author stays in control. The system extracts, suggests, generates, validates, and retries - but the author can review and approve the creative parts before moving forward.

![Lúdico Integrations](assets/ludico-integrations.png)

---

## Why this project exists

This project started as a technical challenge.

I wanted to build a large AI media pipeline that combines:

* book parsing;
* chapter analysis;
* character extraction;
* dialogue and narration splitting;
* voice generation;
* image generation;
* sound search;
* scene assembly;
* video export;
* retries;
* QA checks;
* cost tracking;
* observability.

The hard part was not calling an AI model.

The hard part was making all these steps work together in a safe, reviewable, and repeatable pipeline.

Lúdico explores a bigger product idea: what if authors could turn the world inside their head into a visual and audio experience without needing a full production team?

The commercial angle is still being tested. It may become:

* an author tool;
* a publisher marketing tool;
* a literary teaser generator;
* a book landing page generator;
* or a creative studio for book promotion.

---

## How we do it

At a high level, Lúdico works like this:

![Lúdico Author Pipeline](assets/ludico-two-flows.png)

---

## Pipeline Deep Dive

### 1. Book Import + Chapter Analysis

![Lúdico Book Import + Chapter Analysis](assets/ludico-deep-chapter.png)

The first step is importing the book and deciding what should be analyzed.

Lúdico supports:

* EPUB;
* PDF with selectable text.

The system extracts book structure and metadata when available, including:

* title;
* author;
* language;
* description;
* cover;
* sections;
* chapters;
* word count;
* estimated reading time.

Before creating the final chapter records, the user can review the detected sections.

This matters because book files often include content that should not be analyzed as a story chapter, such as:

* table of contents;
* preface;
* copyright page;
* acknowledgements;
* author bio;
* very short sections.

Lúdico classifies sections and lets the user decide what should be imported.

After a chapter is selected, the analysis pipeline extracts:

* active characters;
* narration;
* dialogue;
* thoughts;
* adapted dialogue;
* indirect speech;
* scene beats;
* sound event suggestions;
* visual scene prompts.

The chapter is transformed from raw prose into an editable production structure.

```text
Raw chapter text
    ↓
Chunked analysis
    ↓
Character extraction
    ↓
Script segmentation
    ↓
Scene beats
    ↓
Sound events
    ↓
Editable studio data
```

#### QA, retries, and safety

The analysis pipeline is designed to avoid silent bad output.

It includes checks for:

* duplicated segments;
* invalid offsets;
* missing coverage;
* overlapping text ranges;
* weak character matches;
* false positive characters;
* malformed model output.

When possible, the system repairs or normalizes the output before saving it.

If the analysis fails, it can be retried without forcing the user to restart the full flow.

---

### 2. Character Definitions

![Lúdico Character Definitions](assets/ludico-deep-character.png)

Characters are not treated as static text.

They become creative assets that the author can review, edit, and approve.

For each character, Lúdico can manage:

* name;
* aliases;
* description;
* personality traits;
* visual description;
* stable visual traits;
* generated character image;
* inspiration image;
* voice assignment;
* dialogue count;
* review status.

The author can define what the character should look like and how they should sound.

This is important because the author often has the real version of the character in their head. Lúdico gives them a way to turn that mental image into usable production data.

```text
Extracted character
    ↓
Author review
    ↓
Visual definition
    ↓
Voice selection
    ↓
Generated character reference
    ↓
Approved creative asset
```

#### Visual generation

Character visuals are generated using the approved description and optional inspiration image.

The generated image can then be used as a visual reference in later scene generation.

This helps keep characters more consistent across different scenes.

#### Voice generation

Each character can receive a voice.

The system supports ElevenLabs voices and allows the author to choose voices for:

* narrator;
* character dialogue.

Once a voice is assigned, the speech generation pipeline can use it for each script segment.

#### QA, retries, and limits

Character generation supports controlled regeneration.

The goal is not to create infinite random versions. The goal is to help the author reach an approved character definition that can be reused safely in scenes, voices, and audio generation.

---

### 3. Dialogue, Narration, and Scene Structure

![Lúdico Dialogue, Narration, and Scene Structure](assets/ludico-deep-speechs.png)

After chapter analysis, the story is represented as script segments.

Each segment can be one of several types:

* narration;
* dialogue;
* thought;
* adapted dialogue;
* indirect speech;
* pause.

This gives Lúdico a timeline-like structure for the chapter.

Each segment stores:

* original source text;
* spoken text;
* speaker;
* emotion;
* intensity;
* pace;
* sequence order;
* review status.

The author can review and edit the text before generating audio.

This is important because literary text is not always ready for speech. Some parts need small adjustments to sound natural when spoken.

#### Audio generation with ElevenLabs

Audio is generated per script segment.

This keeps the system flexible:

* one failed segment can be retried;
* a single line can be regenerated;
* character voices stay tied to the speaker;
* narration can use a separate narrator voice;
* approved segments can be processed without regenerating the whole chapter.

The generated audio is stored and linked back to the script segment.

This makes the audio layer traceable and easier to debug.

---

### 4. Scene Generation / Reader

![Lúdico Scene Generation / Reader](assets/ludico-deep-scenes.png)

Lúdico turns the chapter into scene beats.

A scene beat represents a visual moment in the story.

Each scene can include:

* title;
* summary;
* visual prompt;
* visual context;
* negative prompt;
* motion type;
* linked characters;
* covered script segments;
* sound events;
* generated image;
* review status.

Scenes are not generated blindly.

The author can review the scene structure before moving forward.

#### Character-aware scene generation

When generating a scene, Lúdico can use:

* the scene prompt;
* the scene summary;
* the covered script text;
* the approved character visuals;
* stable visual traits;
* character-scene associations.

This helps the image generation step respect who is in the scene and what the moment is supposed to show.

#### Sound effects and SFX

Lúdico also supports scene sound layers.

The system can suggest sound events from the story, and the user can search and attach real SFX assets to a scene.

This is where the separate **Lúdico SFX API** fits into the platform.

Sound layers may include:

* ambience;
* short events;
* textures;
* doors;
* wind;
* rain;
* footsteps;
* animals;
* scene-specific effects.

Each sound layer can be configured with:

* volume;
* loop;
* delay;
* fade in;
* fade out;
* order.

The goal is to make the chapter feel more like a directed audiovisual scene, not just narrated text over an image.

---

### 5. Final Assembly with FFmpeg

After the creative assets are approved, Lúdico combines the generated pieces into a final audiovisual output.

The final assembly step brings together:

* generated scene visuals;
* narration audio;
* character dialogue;
* sound effect layers;
* timing data;
* scene order;
* transitions;
* export settings.

FFmpeg is used to assemble the final MP4.

```text
Approved scenes
    ↓
Generated images / video clips
    ↓
Narration and dialogue audio
    ↓
SFX and ambience
    ↓
Timeline assembly
    ↓
FFmpeg render
    ↓
Final MP4 export
```

This gives the author a downloadable audiovisual version of the chapter.

---

## Teaser Pipeline

![Lúdico Teaser Pipeline](assets/ludico-teaser-flow.png)

Lúdico also supports a teaser-oriented workflow.

This is different from a full chapter experience.

The teaser pipeline focuses on extracting key moments from the book and turning them into a short marketing asset.

```text
Book analysis
    ↓
Key scene extraction
    ↓
Teaser storyboard
    ↓
Author approval
    ↓
Video generation with Runway or Veo
    ↓
FFmpeg assembly
    ↓
30s teaser export
```

The teaser flow is useful for testing a possible commercial angle for authors and publishers.

Instead of generating a full episode, the system can generate a short visual trailer for marketing.

---

## Architecture and Stack

Lúdico is built as a multi-service application.

### Backend

* Laravel 13;
* PHP 8.3;
* REST API;
* Controllers, services, repositories, DTOs;
* Laravel Sanctum for authentication;
* Laravel Queue with Redis.

### Worker

* FastAPI;
* Python;
* background analysis jobs;
* LLM provider abstraction;
* LangSmith tracing;
* chapter analysis pipeline.

### Frontend

* React;
* TypeScript;
* Vite;
* React Router;
* Zustand;
* Axios.

### Database

* PostgreSQL;
* migrations for books, chapters, characters, script segments, audio segments, word timings, sound events, scene beats, generated images, chapter renders, timeline events, and SFX library data.

### Storage

* S3-compatible storage;
* MinIO for local development;
* public and private disks for generated assets.

### Queue / Cache

* Redis;
* Laravel Queue workers.

### AI / Media Providers

* Gemini for text and image generation;
* Gemini image model for character and scene visuals;
* ElevenLabs for narration and character voices;
* Runway and Veo for teaser video generation;
* Lúdico SFX API for sound search;
* FFmpeg for final assembly/export.

---

## Observability, Retries, and Cost Tracking

A pipeline like this can fail in many places.

Lúdico treats failures as part of the system design.

The platform includes retry and tracking points around:

* chapter analysis;
* LLM extraction;
* malformed JSON output;
* character generation;
* scene generation;
* audio generation;
* SFX search;
* render/export steps.

LangSmith is used to trace model calls and understand:

* prompt behavior;
* model latency;
* pipeline failures;
* token usage;
* cost;
* step-level debugging.

This is important because media generation costs can grow quickly.

The system was designed to make expensive steps visible, traceable, and easier to retry without repeating the entire pipeline.

---

## Limitations and Commercial Viability

The main limitation today is cost.

The pipeline works, but high-quality media generation is still expensive.

The most expensive parts are:

* image generation;
* video generation;
* voice generation;
* retrying failed or weak generations;
* generating longer chapters;
* maintaining visual consistency across many scenes.

There are also product challenges:

* authors may want high creative control;
* publishers may prefer shorter marketing assets;
* full chapter generation may be too expensive for many users;
* teaser generation may be more commercially viable than full episodes;
* generated media quality depends heavily on model quality and prompt control.

Because of that, Lúdico is still being shaped around real feedback from authors and publishers.

---

## Why the Code is Private

This repository is a public case study for Lúdico.

The production codebase is private because the product is still being developed and the commercial positioning is still being validated with authors and publishers.

The goal of this repository is to show:

* what the product does;
* how the pipeline works;
* which technical problems were solved;
* what is currently being explored.

---

## Screenshots

|---|---|
|---|---|
| ![Screenshot_64](https://github.com/user-attachments/assets/c43ed9b5-dd31-41b7-9674-debda6729769) | ![Screenshot_63](https://github.com/user-attachments/assets/519fc7fd-c886-44f0-9874-9e61b1ae9d10) |
| ![Screenshot_62](https://github.com/user-attachments/assets/fd621c94-7b9f-4342-b8ba-a1c96ff35597) | ![Screenshot_61](https://github.com/user-attachments/assets/360f6967-4e03-4194-99d2-109a4c8bc3df) |
