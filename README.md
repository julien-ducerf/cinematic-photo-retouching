# Cinematic Photo Retouching

A model-agnostic AI prompt for professional cinematic photographic retouching, focused on lighting, color grading, optical realism, and strict preservation of the original image.

**Enhance the photograph. Never reinvent the scene.**

## Overview

This repository contains a professional prompt designed to transform the photographic rendering of an image according to the principles of high-end cinematic photography.

It is not meant to generate a new scene. It is meant to guide an image model toward a more refined photographic result while preserving the original scene as faithfully as possible.

The prompt emphasizes:

- absolute fidelity to the source image
- cinematic lighting hierarchy
- subtle and coherent color grading
- optical realism
- spatial depth
- visual subtraction
- restraint and realism over stylization

## Core Philosophy

This prompt is built around a simple principle:

> Improve the photograph, not the scene.

The goal is to achieve a result that feels:

- better photographed
- better lit
- better graded
- more intentional

without looking artificially generated, over-processed, or visually reinvented.

## Prompts

- 🇬🇧 **[English version](PROMPT.md)**
- 🇫🇷 **[Version française](PROMPT.fr.md)**

## Example Comparison

### Autumn landscape

Original image, then the same prompt applied with two different models:

| Original | ChatGPT | Nano Banana Pro |
|---|---|---|
| <img src="original.webp" width="240"> | <img src="chatgpt.webp" width="240"> | <img src="nano-banana-pro.webp" width="240"> |

### Notes on this comparison

The same prompt was applied to the same original photograph using two different AI image models: ChatGPT and Google Nano Banana Pro.

Both results illustrate how the prompt guides cinematic lighting, color grading, visual hierarchy, and spatial depth while prioritizing preservation of the original scene.

Each model interprets the photographic instructions differently. The goal is not to enforce a fixed visual style, but to establish a consistent photographic philosophy across image generation models.

**One prompt. Different interpretations. The same photographic philosophy.**

## Comparative Observations

| Criterion | ChatGPT | Nano Banana Pro |
|---|---|---|
| Structural fidelity | Very strong | Very strong |
| Cinematic lighting | Natural and balanced | More dramatic |
| Color grading | Subtle and organic | Warmer and more expressive |
| Spatial depth | Natural | More accentuated |
| Contrast | Controlled | More pronounced |
| Visual subtraction | Subtle | Stronger |
| Photographic authenticity | Highly convincing | Convincing, but more stylized |

This is only an example-based observation, not a universal ranking of the models.

## Recommended Usage

Use this prompt with an existing image as the structural reference.

It is particularly suited for:

- portraits
- landscapes
- architecture
- documentary-style photography
- travel photography
- editorial stills
- cinematic photographic enhancement workflows

## Recommended Workflow

For optimal results, use the dedicated image generation
and editing interfaces rather than general-purpose AI assistants.

### ChatGPT

- Open [ChatGPT](https://chatgpt.com/).
- Select the dedicated image creation feature.
- Upload your original photograph.
- Paste the complete prompt and generate the result.

### Google Nano Banana

- Open [Google Flow](https://flow.google/).
- Select the image generation mode.
- Explicitly select Nano Banana Pro as the image model.
- Upload your original photograph as a reference.
- Paste the complete prompt and generate the result.

For Google models, we recommend using Flow rather than
the Gemini conversational assistant to gain more direct
control over model selection and image generation.

## Important Limitation

This prompt expresses a strong preference for fidelity to the original image, but no generative model can guarantee perfect preservation of all details in all cases.

Models may still alter minor textures, geometry, local contrast, or depth cues.

For that reason, this repository should be understood as:

- a photographic direction
- a retouching philosophy
- a structured prompt framework

rather than a technical guarantee.

## License

This repository is shared under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to copy, adapt, and reuse the prompt, including commercially, as long as proper attribution is provided.

## Author

Created by Julien Ducerf.
