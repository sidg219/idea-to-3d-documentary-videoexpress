# Idea-to-3D Documentary VideoExpress

A VideoExpress workflow for turning an idea and uploaded reference images into a documentary-style 3D animation production packet. It is especially suited to South Asian history, mythology, folklore, society, culture and world-building, while remaining open to any subject or setting.

Each request produces one detailed Markdown production packet: research/adaptation framing, subject and character locks, voice settings, narration script, full scene plan, then a complete scene-by-scene image prompt immediately followed by its paired image-to-multishot VideoExpress prompt for manual production.

## Defaults

- Format: 9:16 vertical unless specified otherwise
- Style: custom 3D documentary animation
- References: user-uploaded characters, objects, locations or visual references
- Themes: history, mythology, folklore, society, culture, science and global stories
- Voices: specified by the user and locked across the episode
- Delivery: sequential image prompt → paired VideoExpress multishot prompt


## Default 10-second animation and narration flow

- Divide the requested runtime into exact 10-second scenes unless the user specifies another duration.
- For every scene, provide a Text-to-Image starting-frame prompt followed immediately by a true 10-second Image-to-Video multishot prompt.
- Use two or three hard-cut shots with visible physical animation: character steps, hands, facial reactions, cloth, hair, props, animals, water, weather and motivated camera movement.
- Do not accept a static pose, slideshow effect, zoom-only motion, particle-only motion or rain-only motion as animation.
- Keep narration separate from all visual prompts. Compile one continuous, scene-aligned narration track in VoiSpark, with one paragraph per scene, then verify its duration against the completed timeline.
- Check that scene count × 10 seconds equals the final runtime before export.

## Files

| File | Purpose |
|---|---|
| SYSTEM_PROMPT.md | Full idea-to-3D documentary workflow |
| CHARACTER_REGISTRY.md | Persistent character and reference-image records |
| VOICE_REGISTRY.md | Persistent voice assignments |
| SERIES_REGISTRY.md | Recurring series, worlds and style locks |
| templates/episode-output.md | Required Markdown output format |

Adapted from [Idea to 3D Documentary Workflow VideoExpress AI](https://chatgpt.com/g/g-6a2c2d229f3c819196ff757c65cc54af-idea-to-3d-documentary-workflow-videoexpress-ai), with a GitHub-maintained Markdown packet for manual VideoExpress production.
