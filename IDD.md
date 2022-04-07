
# Interactive Design Document

## Colby's Cheesy Cheddar Adventure
![Super Lucky's Tale Reference Image](https://img.g2a.com/newlayout/880x450/1x1x0/4ecd4b38cb35/5f6b42d546177c4ba65b48e2)
[Super Lucky's Tale Image Source](https://www.g2a.com/en/super-luckys-tale-steam-key-global-i10000084206002)

## Executive Summary
The game I have decided on developing for this project is a simplistic 3D platformer. The main platformer inspiration comes from games like Super Mario, Super Lucky's Tale etc.

![Super Mario 3D World Reference Image](https://www.denofgeek.com/wp-content/uploads/2021/02/Super-Mario.jpg?fit=1280%2C720)
[Super Mario 3D World Image Source](https://www.denofgeek.com/games/super-mario-3d-world-how-many-worlds-nintendo-switch-bowsers-fury/)

The idea of the game is to advance through the levels to the end without losing all your hit points. Replayability comes in speed running and special collectables hidden in each level.

The game will be developed as a 3D Level-Based Platformer game, using the Unity Engine. The target platform is Microsoft Windows, aiming to run optimally on Desktop and Laptop Computers. This game is intended to be a single-player experience, thus it will run locally.

### High Concept
Colby's Cheesy Cheddar Adventure is a 3D Platformer game for the Windows PC platform. It features a young mouse named Colby setting off on his journey to find the missing Grand Gouda Cheese Gem. Are the Peculiar Parmesan Posse behind this theft, or is there something more formidable at play here? 

Colby must venture through different locations with varying themes, enemies, and platforming challenges to reach the location of this mysterious gem. Using his agile mouse body, he can dash, jump, and also pack a punch. While getting to the end of the level is all well and good, there are also special collectables to find, and achievements to be scored.

## Project Parameters (Subject to change)
**Project Duration:** To be determined.
**Budget:** $0 (Unlikely to change, but will update if it comes to change)
**Alpha Due:** 1-2 Weeks prior to project deadline.
**Engine:** Unity 2021.2.13f1 (May change later in development with updates)
**Target Platform:** Microsoft Windows (PC)
**Programming Language:** C#
**Team Size: 1 (Jesse Simpson)**

### System Requirements (Subject to change)
As the game is not yet developed, and is only being developed on one system, these specifications are based on that system alone. These specifications ideally will change per testing on other systems.
* **CPU** Ryzen 5 5600X
* **RAM** 16GB (Using dual 8GB stick DDR4, 3200Mhz specifically)
* **GPU** NVIDIA GeForce RTX 3070 Ti
* **Storage Size:** Undetermined, subject to change.

### Additional Software Used
* Trello - Project Management
* Github - Version Control, Documentation


## Target Audience
This game is primarily intended for young audiences from ages 6 and up, however it is also intended to be played and enjoyed by pre-existing fans of the genre of any age. The goal is a relatively easy main path, with increasing difficulty for the primary audience. The secondary goal is additional special collectables and achievements with hard methods to obtain for the hardcore audience.

**Primary:**
* Non-gender specific
* Ages 6-12
* Plays games

**Secondary:**
* Non-gender specific
* Age 13+
* Plays games in spare time
* Possible experience in the genre

## Gameplay Overview
### Primary Features
* **3D Platforming:** Basic jumping, enemy bopping (on the head), and coin collecting through multiple levels to reach the goal. Levels are intended to have a linear progression, but supply secret/alternate routes for the more seasoned players.
* **Punching:** _(Low Priority)_ The ability to punch enemies directly instead of jumping on their heads. Allows for enemies with protected heads to be defeated by punching straight on instead.
* **Jumping:** A basic aspect of any platformer. Jumping that allows platforming between platforms, bouncing on enemies, and avoiding death pits.
* **Standard Collectables:** Items like Cheese or Coins that the player can collect, collecting over 99 coins rewards a life and resets the counter to 0. May also be used for guiding the player through the level and to some secret areas for those with a keen eye.
* **Enemies:** Simple enemies that move using a waypoint system, potentially ones that also chase the player. Should have an exposed head area to take damage from, unless specified otherwise.
### Secondary Features
* Health Bar
* Lives
* Special Collectables
* Achievements
### Input Methods
_Uses Mouse and Keyboard_
* Mouse Camera Movement
* WASD Movement (Forwards, Backwards, Left, Right)
* Space (Jump)
* Mouse 0 (Punch)
* ESC (Pause)
## Flowchart
![Untitled Diagram drawio](https://user-images.githubusercontent.com/16756122/156473393-4c6f1131-023e-4eac-b7bc-a01364fad51d.png)
## Wireframes
![Title Screen](https://user-images.githubusercontent.com/16756122/156470279-de79061c-ad6e-4653-9687-045ea686843f.png)
_Title Screen_
![Options Screen - AUDIO](https://user-images.githubusercontent.com/16756122/156470284-7a85c9c1-9b30-438f-ace4-b4b3e43c9c31.png)
_Options Screen (Audio Tab)_
![Options Screen - GRAPHICS](https://user-images.githubusercontent.com/16756122/156470286-e015a547-a3b2-471e-93e2-a82614f2ed17.png)
_Options Screen (Graphics Tab)_
![Main Game HUD](https://user-images.githubusercontent.com/16756122/156470292-c300b5dd-0a4e-4708-80aa-ed396a58bcbc.png)
_Main Game HUD_
![Main Game HUD (PAUSED)](https://user-images.githubusercontent.com/16756122/156470297-8526ba41-ef23-4732-adf3-4ea5d8ba3eb9.png)
_Pause Menu_

***

The UI design here is aiming to have a simple style, featuring the Lives and Health in the top-right, and putting the collectables in the top-left. A goal is to have the U.I togglable like Crash Bandicoot to give even more UX agency by removing potential clutter at any given time.
To help give a quick glimpse and reminder into the player's progress so far, the menu screen aims to display a scenic image or render of the current level saved. Otherwise, a default image will be used.

Due to the primarily younger audience, keeping it simple, but colorful is the goal: due to their short attention span, adding U.I elements that require constant focus or are overwhelming will harm the UX, thus I want simple title screens, pause menus, and options screens for the sake of clarity and navigation quality.
## Trello and Figma links
**[Trello](https://trello.com/invite/b/6JHihHYl/98628efa17a6c0c076a5beb65134a601/ccca-project)**

**[Figma](https://www.figma.com/file/9Vg38avSHAUbLv3hLcblCK/Colby-IDD-Wireframes?node-id=0%3A1)**
