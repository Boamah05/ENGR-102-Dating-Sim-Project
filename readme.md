# Player Interactive Dating Simulation

## Overview

This project takes an approach to traditional dating simulations and visual novel-style games by including dialogue choices, written responses, and branching storylines.

Players are introduced to an interactive experience where they choose between two AI-inspired characters, ChatGPT and Claude. Throughout the game, players interact with characters through dialogue, make decisions that influence the progression of the story, and work toward different possible endings.

The project combines Python and Pygame to create a graphical experience with interactive menus, dialogue displays, character visuals, background music, and player-controlled interactions.

## Features

- **Interactive Dialogue:** Communicate with characters through dialogue and player responses.
- **Branching Storylines:** Player decisions determine how the story progresses.
- **Multiple Endings:** Choices throughout the game can lead to different endings.
- **Interactive Menus:** Navigate the game through clickable buttons and character selection.
- **Dynamic Visuals:** Includes character images, backgrounds, visual effects, and dialogue displays.
- **Background Music:** Music changes depending on the current scene and story progression.

## Technologies Used

- **Python** – Main programming language.
- **Pygame Community Edition (pygame-ce)** – Handles graphics, user input, animations, and audio.
- **Pygame Freetype** – Handles custom font rendering.
- **Random** – Generates randomized menu messages and visual elements.
- **OS and Sys** – Handles file paths and system-level interactions.

## Project Structure

```text
ENGR-102-Dating-Sim-Project/
│
├── dating_images/
│   └── Character images, backgrounds, and visual assets
│
├── dating_music/
│   └── Background music and audio assets
│
├── dating_text/
│   └── Dialogue, storylines, and menu text
│
├── dating_sim.py
├── dating_sim_buttons.py
├── dating_sim_typing.py
│
├── readme.md
└── requirements.txt
```

## Installation

### 1. Clone the Repository

Open a terminal or PowerShell window and run:

```bash
git clone https://github.com/Boamah05/ENGR-102-Dating-Sim-Project.git
```

Navigate into the downloaded project folder:

```bash
cd ENGR-102-Dating-Sim-Project
```

### 2. Install Required Packages

The repository includes a `requirements.txt` file containing the necessary Python dependencies.

Install everything using:

```bash
pip install -r requirements.txt
```

If `pip` does not work, try:

```bash
python -m pip install -r requirements.txt
```

### 3. Run the Game

Once the dependencies have been installed, launch the main game:

```bash
python dating_sim.py
```

Make sure you run the script from the main project directory so that the game can locate its images, music, and dialogue files.

## How to Play

1. Launch the game using the instructions above.
2. Select a character from the main menu.
3. Progress through the dialogue and interact with the character.
4. Make decisions using the available choices or written responses, depending on the version.
5. Continue through the storyline and discover the possible endings.


## Notes

- Keep the `dating_images`, `dating_music`, and `dating_text` folders in their original locations.
- Do not move individual assets outside their respective folders unless you also update the file paths in the code.
- Some audio or visual elements may not work correctly if their corresponding assets are missing.
- The game must be launched from the project directory to ensure relative file paths work correctly.

---

