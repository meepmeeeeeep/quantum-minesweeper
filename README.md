# Quantum Minesweeper
![Version](https://img.shields.io/badge/version-1.6.10-blue)
![Java](https://img.shields.io/badge/Java-17-orange)

Classic Minesweeper meets quantum mechanics. Mine positions exist in superposition and collapse with each measurement. Each click shapes reality. Includes difficulty presets, custom games, seeded generation for reproducible runs, and full settings management. Java 17.

## Overview
Quantum Minesweeper reimagines the classic puzzle game by introducing quantum mechanics concepts like superposition and wave function collapse. Unlike traditional Minesweeper where mine positions are fixed from the start, this version maintains multiple possible mine configurations simultaneously until you make a measurement (click). Each click collapses the quantum superposition into a more definite state, creating a dynamic and unpredictable gameplay experience.

## Key Features
### Quantum Mechanics
- **Quantum Superposition**: Multiple possible board states exist simultaneously
- **Wave Function Collapse**: Each cell reveal collapses possible board configurations
- **Measurement Types**: Different measurement modes affect how the quantum state evolves
- **Deterministic Randomness**: Seeded generation allows for reproducible games

### Gameplay Features
- **Multiple Difficulty Levels**: Easy, Medium, Hard, and Expert presets
- **Custom Difficulty**: Create your own challenges with custom grid sizes and mine counts
- **First-Click Safety**: Your first click is always safe with guaranteed cascade
- **Flag System**: Mark suspected mines to track your progress
- **Real-Time Timer**: Track your solving time with precision
- **Mine Counter**: Keep track of remaining unflagged mines
- **Pause Function**: Pause anytime without losing progress

### Customization
- **Window Modes**: Windowed, Borderless, or Fullscreen
- **Resolution Options**: Multiple resolution presets from 1280x720 to 2560x1440
- **Audio Controls**: Independent volume sliders for music, UI sounds, and game effects
- **Configurable Settings**: Extensive JSON-based configuration system

## How to Play
### Basic Controls
- **Left Click**: Reveal a cell (quantum measurement)
- **Right Click**: Place or remove a flag
- **ESC**: Pause/unpause the game
- **Settings Button**: Access game settings at any time

### Quantum Mechanics Explained
In Quantum Minesweeper, the mine positions aren't determined when the game starts. Instead:

1. **Initial State**: The game begins in quantum superposition with multiple possible mine configurations
2. **Measurement**: When you click a cell, you "measure" the quantum state
3. **Collapse**: The measurement eliminates board configurations that contradict what you revealed
4. **Evolution**: The remaining superposition continues to evolve as you make more measurements
5. **Resolution**: Eventually, only one configuration remains, or you hit a mine

This means:
- The number you see is based on the average of all possible configurations
- Each click reduces the number of possible board states
- The game dynamically adjusts to your choices while maintaining consistency

### Winning Condition
Reveal all non-mine cells to win. The quantum superposition will fully collapse when only mine cells remain hidden.

### Losing Condition
Reveal a cell that contains a mine in the collapsed quantum state.
