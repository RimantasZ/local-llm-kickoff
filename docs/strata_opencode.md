# Runing Qwen4-35B-A3B model locally with Strata

## Summary

This workshop is a gentle intro to the world of running Large Language Models (LLM) locally - either directly on developer's machine or separate rig - the key being you own all the infra, and its fully private.

## Why Strata?

The major painpoint of running LLMs is that they require powerful GPUs with a lot of VRAM - with costs scaling almost exponentially. The bigger and more powerful model you want, the more VRAM you need.

Strata engine was implemented to work with Mixture-of-Experts (MoE) models, and ballances VRAM usage by loading only active experts to GPU, keeping the rest in RAM, and what overflows - in SSD.

So its the first time we can have usable performance when running medium sized models on user-grade hardware.

Link to repo: https://github.com/Niko1221/Strata 

## Prerequisites

* Apple Silicon Macbook Pro with at least 32gb of RAM (at least M1 pro or above) 
* ~100GB of free disk space
* Cleanup most of RAM before the workshop by closing all whats not essential
* Download model files in advance for the workshop (see link in invitation)

Windows/Linux boxes should work too, but you will need modern nvidia gpu with 12+ VRAM, as they do not share RAM like macs do.

## Set up

Install strata (copypaste from strata repo):

**Linux / Mac**

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

**Windows PowerShell**

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

On Windows, open a **new terminal** afterwards. On Linux and Mac, if `strata` is not found, use the full path printed
by the installer (normally `~/.local/bin/strata`) or add that folder to your shell's PATH.

## Running the Strata inference engine

### On your own

If you are doing this excersize on your own, the best approach is to just start strata and let it set up everyhing. 
Depending on internet connection, it will take some time (40min to few hours), as it will download ~50gb of model data. 

If you want to follow along in workshop, proceed to next section

```sh
strata launch
```

Select 'Setup from begining' and follow the steps - select model, model files location, context size:
* Qwen4-35B-A3B-UD-IQ4_XS
* default location
* 128k context
* no pictures (for now, will save RAM)
* 1 parallel request
* skip finetuning
* strata defaults
* This computer only - bind to 127.0.0.1

Let the strata to download the model files (~50gb, might take up to few hours depending on network speed), and it will start the model, and display the dashboard.

### Part of workshop

During workshop, downloading model data through strava is not an option, because
* download will take too long
* HuggingFace is likely to throttle the traffic if there are multiple downloads at the same time

In this case, use a predownloaded model files.
Download the model archive from the *link in meeting inviation*.

Extract the archive to Strata model file location:

```sh
mkdir -p ~/.local/share/strata/Strata-data/models && tar -xf qwen4-35b-a3b.tar -C ~/.local/share/strata/Strata-data/models
```

Start Strata using ``strata launch`` and follow same steps as in previous section, make sure location matches the one you extrated model files to.

## Check the model

You can open http://127.0.0.1:8080/ to check if model is working - there should be a chat client to query the model.

## Install and setup OpenCode

Install opencode with homebrew:

```sh
brew install opencode
```

Add following config to `~/.config/opencode/config.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "strata": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Strata (local)",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1"
      },
      "models": {
        "qwen4-35b-a3b-ud-iq4_xs": {
          "name": "qwen4-35b-a3b-ud-iq4_xs",
          "modalities": { "input": ["image", "text"], "output": ["text"] },
          "limit": {
            "context": 131072,
            "output": 16384
          }
        }
      }
    }
  }
}
```

launch opencode using ``opencode`` from terminal, and use ctrl+p to change model, select "qwen4-35b-a3b-ud-iq4_xs" from the list
