# astrbot_plugin_rutodistill

**English** | [简体中文](README_zh.md)

A persona-distillation plugin for AstrBot v4.x. It distills a user's language style, cognition patterns, values, and behavior through multi-turn interaction, then mimics that style in later conversation, including punctuation, spacing, and bracket emoticons. Compatible with AstrBot API version 4.11.4 and above.

## Features

- **Distillation mode**: `/r-start` enters distill-learn mode. On first entry it automatically throws a random topic to begin interaction.
- **Static anchor mode**: `/r-lock` enters static anchor-mimic mode, locking the current persona for consistent imitation.
- **Background async distillation**: distillation runs via `asyncio.create_task` and never blocks the reply chain.
- **Natural-chat style constraints**: keeps the conversation style natural and avoids mechanical repetition.
- **Essentia Framework defense**: prevents echo-chamber repetition and emoji yellow-face output.
- **Persona export**: `/r-export` produces a Markdown persona prompt aligned to Essentia Persona Framework v1.0. `/r-export json` outputs the raw Profile.
- **Profile import**: `/r-import` restores a Profile JSON file.
- **Snapshot rollback**: `/r-rollback` restores the last distillation snapshot.
- **Distill model management**: `/r-info` lists, sets, or clears the distill model.
- **Status view**: `/r-status` shows interaction turns, convergence, and a Profile card.
- **Objective convergence**: convergence is computed from the actual change magnitude over recent N turns.
- **Degradation protection**: silent fallback on LLM JSON failure or network fluctuation.
- **Local persistence**: data is stored under `data/plugin_data/astrbot_plugin_rutodistill/` with atomic write and a concurrency lock.
- **Data reset**: `/r-start reset` clears personal data.

## Download

Install from the repository:

https://github.com/RinCynar/astrbot_plugin_rutodistill

## Build

This plugin is built on the AstrBot v4.x plugin API. No separate compilation step is required.

To use the latest source directly, clone the repository and place the plugin folder under the AstrBot plugin directory. AstrBot loads the plugin on startup.

## License

This project is released under the MIT License.
