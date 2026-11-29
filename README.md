<div align="center">

# Professional Headshot Photo Generator

A Google Colab notebook that spins up a Fooocus image-generation WebUI to create professional headshot photos from text prompts.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=flat-square&logo=gradio&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

This repository provides a ready-to-run Google Colab notebook that installs and launches [Fooocus](https://github.com/lllyasviel/Fooocus), an open-source Stable Diffusion image generator, on a free Colab GPU. Running the notebook clones Fooocus and starts it with a shared Gradio link, giving you a browser-based WebUI for generating professional headshot-style photos from text prompts — no local setup or GPU required.

## Features

- One-click setup: clone and launch Fooocus directly in Google Colab
- Runs on a free Colab GPU (T4) with high-VRAM mode
- Public Gradio link for a browser-based WebUI
- Prompt-driven generation of professional headshot imagery

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Google Colab (Python 3, T4 GPU) |
| Image generation | Fooocus (Stable Diffusion) |
| Web UI | Gradio |

## Getting Started

### Prerequisites
- A Google account (for Google Colab)

### Run
1. Open the notebook in Colab:
   [Professional_Headshot_Photo_Generator.ipynb](https://colab.research.google.com/github/patricnilackshan/AI-Headshot-Generator/blob/main/Professional_Headshot_Photo_Generator.ipynb)
2. Run the setup cell. It installs dependencies, clones Fooocus, and launches it with `--share`.
3. Open the Gradio link printed in the output console to access the WebUI.
4. Enter a prompt and generate your headshot.

> Tip: you can use a prompt-generation helper such as [this GravityWrite generator](https://app2.gravitywrite.com/content/new?category=7&prompt=3034) to craft headshot prompts.

## Project Structure

```
AI-Headshot-Generator/
├── Professional_Headshot_Photo_Generator.ipynb  # Colab notebook that launches Fooocus
├── LICENSE
└── README.md
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
