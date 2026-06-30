# SIG Intro Engine

Cinematic intro sequence renderer for the SIG project  six modular Python layers, PySide6 GUI preview, headless MP4 export, reproducible seeds, and royalty-free audio.

## Modules

- `sig_layer_rings.py`  Concentric Rings Expansion
- - `sig_layer_glyphs.py`  Random Glyph Entrances
  - - `sig_layer_hologrid.py`  Hologram Grid Activation
    - - `sig_layer_parallax.py`  Parallax Background Reveal
      - - `sig_layer_title.py`  Title / SIG Logo Cinematic Entrance
        - - `sig_layer_audio.py`  Audio Cues & Event-Driven Playback
          - - `sig_main_intro.py`  Integration + CLI entry point
           
            - ## Quick Start
           
            - ```bash
              pip install -r requirements.txt
              python sig_main_intro.py --preview --seed 42
              python sig_main_intro.py --render --output intro.mp4 --seed 42
              ```

              ## Full documentation in README.md (complete version pushed via git)

              See run instructions for Windows, Linux, Docker, and unit test commands in the full README.
              
