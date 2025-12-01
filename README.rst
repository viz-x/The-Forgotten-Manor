====================
The Forgotten Manor
====================

A HyperCard Interactive Fiction Experience
===========================================

.. contents:: Table of Contents
   :depth: 2
   :local:

Overview
--------

**The Forgotten Manor** is a classic interactive fiction adventure game
written in HyperTalk for Apple HyperCard 2.x. Explore a mysterious
abandoned manor, collect items, solve puzzles, and discover the secrets
within.

:Author: viz-x
:Version: Complete Edition
:Platform: HyperCard 2.x (System 6-9)


Requirements
------------

To Run Original HyperCard Stack
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Mac OS System 6.0.7 - 9.2.2 (or emulator)
* HyperCard 2.0 or later
* 1 MB RAM minimum
* 800KB disk space

Recommended Emulators
~~~~~~~~~~~~~~~~~~~~~

+---------------+------------------+---------------------------+
| Emulator      | Platform         | Website                   |
+===============+==================+===========================+
| Mini vMac     | Win/Mac/Linux    | https://www.gryphel.com/  |
+---------------+------------------+---------------------------+
| Basilisk II   | Win/Mac/Linux    | https://basilisk.cebix.net|
+---------------+------------------+---------------------------+
| SheepShaver   | Win/Mac/Linux    | https://sheepshaver.cebix.net|
+---------------+------------------+---------------------------+


Installation
------------

Building from Source
~~~~~~~~~~~~~~~~~~~~

Since HyperCard stacks are binary files, you must manually construct
the stack:

1. Launch HyperCard on your classic Mac or emulator
2. Select **File → New Stack**
3. Save as ``ForgottenManor``
4. Create 7 cards with names:

   - ``Title``
   - ``Entrance``
   - ``Library``
   - ``Upstairs``
   - ``SecretRoom``
   - ``GoodEnding``
   - ``CuriousEnding``

5. For each card, create fields and buttons as specified
6. Copy scripts from ``ForgottenManor.hypertalk.txt`` into each object
7. Save the stack

File Structure
~~~~~~~~~~~~~~

::

    ForgottenManor/
    ├── README.rst                    # This file
    ├── ForgottenManor.hypertalk.txt  # Source code/documentation
    └── assets/
        └── screenshots/              # Optional screenshots


How to Play
-----------

Starting the Game
~~~~~~~~~~~~~~~~~

1. Open the stack in HyperCard
2. Click **Start** on the title screen
3. Explore using buttons or typed commands

Controls
~~~~~~~~

You can interact using:

* **Buttons** — Click on-screen buttons for common actions
* **Text Parser** — Type commands in the input field and press Return

Available Commands
~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Command
     - Description
   * - ``look``
     - Examine your surroundings
   * - ``go [direction]``
     - Move north, south, east, or west
   * - ``take [item]``
     - Pick up an object
   * - ``examine [item]``
     - Look closely at an item
   * - ``inventory`` / ``i``
     - Check your inventory
   * - ``help`` / ``?``
     - Display help message
   * - ``quit``
     - Return to title screen

Example Session
~~~~~~~~~~~~~~~

::

    > look
    The hall is dark and foreboding...
    
    > go east
    [Moves to Library]
    
    > take lantern
    You take the oil lantern. It's still full of fuel...
    
    > inventory
    INVENTORY:
    • Oil Lantern


Game Map
--------

::

                    ┌─────────────┐
                    │ Secret Room │
                    │  (locked)   │
                    └──────┬──────┘
                           │ North (requires key)
                           │
                    ┌──────┴──────┐
                    │  Upstairs   │
                    │  Hallway    │
                    │  [KEY]      │
                    └──────┬──────┘
                           │ North (requires lantern)
                           │
    ┌─────────────┐  East  │
    │   Library   │◄───────┼─────────┐
    │  [LANTERN]  │        │         │
    └─────────────┘        │         │
                    ┌──────┴──────┐  │
                    │  Entrance   ├──┘
                    │    Hall     │  West (blocked)
                    └─────────────┘


Items
-----

+--------------+----------------+------------------------------------+
| Item         | Location       | Purpose                            |
+==============+================+====================================+
| Oil Lantern  | Library        | Required to climb stairs safely    |
+--------------+----------------+------------------------------------+
| Brass Key    | Upstairs       | Unlocks the secret room            |
+--------------+----------------+------------------------------------+


Scoring System
--------------

Points are awarded for exploration and actions:

.. list-table::
   :header-rows: 1

   * - Action
     - Points
   * - First visit to Library
     - +5
   * - Taking the Lantern
     - +10
   * - Taking the Key
     - +15
   * - Examining the Lantern
     - +2
   * - Examining the Key
     - +2
   * - Reading the Note
     - +20
   * - Escaping (Good Ending)
     - +30
   * - Staying (Curious Ending)
     - +5

**Maximum Score:** 84 points

Ranks
~~~~~

+--------+---------------------+
| Score  | Rank                |
+========+=====================+
| 75+    | Master Explorer     |
+--------+---------------------+
| 50-74  | Skilled Adventurer  |
+--------+---------------------+
| 25-49  | Novice              |
+--------+---------------------+
| 0-24   | Beginner            |
+--------+---------------------+


Endings
-------

The game has two possible endings:

1. **Good Ending** — Escape through the window to freedom
2. **Curious Ending** — Stay to explore... with consequences


Technical Details
-----------------

Stack Structure
~~~~~~~~~~~~~~~

::

    Stack Script
    ├── openStack          → Initializes game
    ├── resetGame          → Resets all global variables
    ├── calculateRank()    → Returns rank based on score
    ├── parseUniversalCommand() → Handles common commands
    └── showInventory      → Displays inventory dialog

Global Variables
~~~~~~~~~~~~~~~~

+-------------------+---------+--------------------------------+
| Variable          | Type    | Purpose                        |
+===================+=========+================================+
| ``gHasKey``       | Boolean | Player has brass key           |
+-------------------+---------+--------------------------------+
| ``gHasLantern``   | Boolean | Player has oil lantern         |
+-------------------+---------+--------------------------------+
| ``gVisitedLibrary``| Boolean| Library visited (for scoring) |
+-------------------+---------+--------------------------------+
| ``gExaminedKey``  | Boolean | Key examined (for scoring)     |
+-------------------+---------+--------------------------------+
| ``gExaminedLantern``| Boolean| Lantern examined (for scoring)|
+-------------------+---------+--------------------------------+
| ``gScore``        | Integer | Current player score           |
+-------------------+---------+--------------------------------+

Card Specifications
~~~~~~~~~~~~~~~~~~~

Each card contains:

* **Description field** — Locked text describing the location
* **CommandField** — Unlocked input field for typed commands
* **Action buttons** — Common actions for that location


Troubleshooting
---------------

Stack won't open
~~~~~~~~~~~~~~~~

* Ensure you're running HyperCard 2.0 or later
* Check that the stack isn't corrupted
* Verify System 6.0.7 or later is installed

Commands not recognized
~~~~~~~~~~~~~~~~~~~~~~~

* Commands are case-insensitive
* Type ``help`` for available commands
* Ensure you press Return after typing

Visual effects not working
~~~~~~~~~~~~~~~~~~~~~~~~~~

* Visual effects require color QuickDraw
* Some effects may not work in HyperCard Player


Modern Alternatives
-------------------

If you cannot run classic HyperCard:

**LiveCode**
    Commercial successor to HyperCard. Can import concepts.
    https://livecode.com/

**Decker**
    Free, open-source HyperCard-inspired tool.
    https://beyondloom.com/decker/

**JavaScript Port**
    This game can be converted to run in web browsers.
    (Conversion available upon request)


License
-------

This software is provided as-is for educational and entertainment
purposes. The original HyperCard was created by Bill Atkinson at
Apple Computer, Inc.

::

    THE FORGOTTEN MANOR
    Interactive Fiction Game
    
    This work is released into the public domain.
    Feel free to modify, distribute, and learn from it.


Credits
-------

* **Game Design:** Classic HyperCard IF conventions
* **HyperTalk Code:** Complete parser-based implementation  
* **Documentation:** README.rst format


Changelog
---------

Version: Complete Edition
~~~~~~~~~~~~~~~~~~~~~~~~~

* Full command parser on all cards
* Scoring system with ranks
* Two distinct endings
* Item examination for bonus points
* Universal command handling
* Visual transition effects

---

*"Some secrets are better left undiscovered..."*
