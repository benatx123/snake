# Snake Game

This is a simple implementation of the classic Snake game using Python and Pygame.

## Table of Contents
- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Game](#running-the-game)
  - [On Local Machine](#on-local-machine)
  - [On Ubuntu Server with GUI Forwarding](#on-ubuntu-server-with-gui-forwarding)
- [Screenshots](#screenshots)

## Introduction

This project is a fun way to practice game development using Pygame. The snake grows longer as it eats food, making the game more challenging over time.

## Prerequisites

Before running this game, ensure you have the following installed:
- Python 3.x
- Pygame library

To install the required libraries, run:

```sh
pip install pygame
```

## Installation

Clone this repository or download it as a ZIP file and extract the contents to your preferred directory.

## Running the Game

### On Local Machine

1. Navigate to the project directory.
2. Create and activate a Python virtual environment (optional but recommended):

    ```sh
    python3 -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3. Install the required dependencies:

    ```sh
    pip install pygame
    ```

4. Run the game using Python:

    ```sh
    python snake_game.py
    ```

### On Ubuntu Server with GUI Forwarding

If you are running this on an Ubuntu server without a local GUI, follow these steps to enable SSH forwarding for graphical applications like Pygame.

1. Ensure X11Forwarding is enabled in your SSH configuration:

   Edit `/etc/ssh/sshd_config` and make sure the following lines are set correctly:

    ```sh
    X11Forwarding yes
    X11DisplayOffset 10
    ```

2. Restart the SSH service to apply changes:

    ```sh
    sudo systemctl restart sshd
    ```

3. Connect to your server using an SSH client with X11 forwarding enabled (`-X` or `-Y` flag):

    ```sh
    ssh -X user@your_server_ip
    ```

4. On the server, ensure you have installed Pygame and the necessary dependencies:

    ```sh
    sudo apt-get update
    sudo apt-get install python3-pip
    pip3 install pygame
    ```

5. Run the game using Python:

    ```sh
    python snake_game.py
    ```

## Screenshots

![Screenshot of Snake Game](screenshot_000.png)  <!-- Add a screenshot here, if available -->

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```