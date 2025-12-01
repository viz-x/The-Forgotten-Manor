-- ============================================
-- THE FORGOTTEN MANOR - COMPLETE EDITION
-- A HyperCard Interactive Fiction Experience
-- Compatible with HyperCard 2.x (System 6-9)
-- All issues resolved, full command parser
-- ============================================

-- STACK SCRIPT
-- ============================================
on openStack
  resetGame
  go to card "Title"
end openStack

on resetGame
  global gHasKey, gHasLantern, gVisitedLibrary, gScore
  global gExaminedKey, gExaminedLantern
  put "false" into gHasKey
  put "false" into gHasLantern
  put "false" into gVisitedLibrary
  put "false" into gExaminedKey
  put "false" into gExaminedLantern
  put 0 into gScore
end resetGame

-- Helper function for calculating rank
function calculateRank score
  if score >= 75 then
    return "Master Explorer"
  else if score >= 50 then
    return "Skilled Adventurer"
  else if score >= 25 then
    return "Novice"
  else
    return "Beginner"
  end if
end calculateRank

-- Universal command parser (called from all cards)
on parseUniversalCommand cmd
  put lower(cmd) into cmd
  
  -- Universal commands that work anywhere
  if cmd contains "help" or cmd is "?" then
    answer "Available commands:" & return & return & ¬
      "• look / examine" & return & ¬
      "• go [direction]" & return & ¬
      "• take [item]" & return & ¬
      "• inventory / inv / i" & return & ¬
      "• examine [item]" & return & ¬
      "• quit" with "OK"
    return true
  else if cmd contains "inventory" or cmd contains "inv" or cmd is "i" then
    showInventory
    return true
  else if cmd contains "quit" or cmd contains "exit" then
    answer "Are you sure you want to quit?" with "No" or "Yes"
    if it is "Yes" then
      visual effect dissolve
      go to card "Title"
    end if
    return true
  else
    return false
  end if
end parseUniversalCommand

on showInventory
  global gHasKey, gHasLantern
  put "INVENTORY:" & return into invList
  if gHasKey is "true" then
    put "• Brass Key" & return after invList
  end if
  if gHasLantern is "true" then
    put "• Oil Lantern" & return after invList
  end if
  if gHasKey is "false" and gHasLantern is "false" then
    put "• (Empty)" after invList
  end if
  answer invList
end showInventory


-- CARD 1: TITLE SCREEN
-- ============================================
-- Card Name: "Title"
-- Background: White
-- Fields: TitleText (locked, transparent, centered)
-- Buttons: Start, Help

-- Field "TitleText" contents:
THE FORGOTTEN MANOR

An Interactive Fiction Adventure

© 1989


-- Button "Start" script:
on mouseUp
  visual effect dissolve
  go to card "Entrance"
end mouseUp

-- Button "Help" script:
on mouseUp
  answer "THE FORGOTTEN MANOR - Help" & return & return & ¬
    "Navigate using buttons or type commands:" & return & return & ¬
    "• look - Examine your surroundings" & return & ¬
    "• go [direction] - Move around" & return & ¬
    "• take [item] - Pick up objects" & return & ¬
    "• examine [item] - Look closely" & return & ¬
    "• inventory - Check your items" & return & ¬
    "• quit - Exit to title screen" & return & return & ¬
    "Explore the manor and find your escape!" with "Got it"
end mouseUp


-- CARD 2: ENTRANCE HALL
-- ============================================
-- Card Name: "Entrance"
-- Fields: Description (locked), CommandField (unlocked, single line)
-- Buttons: Look, Go North, Go East, Inventory

-- Card script for "Entrance":
on openCard
  put empty into field "CommandField"
  select field "CommandField"
end openCard

on parseCommand cmd
  global gHasLantern
  
  -- Check universal commands first
  if parseUniversalCommand(cmd) then
    put empty into field "CommandField"
    return
  end if
  
  put lower(cmd) into cmd
  
  -- Location-specific commands
  if cmd contains "look" or cmd contains "examine room" then
    send mouseUp to button "Look"
  else if cmd contains "north" or cmd contains "stairs" or cmd contains "upstairs" or cmd contains "up" then
    send mouseUp to button "Go North"
  else if cmd contains "east" or cmd contains "door" or cmd contains "library" then
    send mouseUp to button "Go East"
  else if cmd contains "west" or cmd contains "back" then
    answer "There's nothing to the west but a solid wall."
  else if cmd contains "south" or cmd contains "down" then
    answer "You can't go that way."
  else if cmd contains "take" or cmd contains "get" then
    answer "There's nothing here to take."
  else
    answer "I don't understand that command. Type 'help' for assistance."
  end if
  
  put empty into field "CommandField"
end parseCommand

-- Field "Description" contents:
You stand in a dusty entrance hall. Cobwebs hang from the chandelier above. A grand staircase leads NORTH into darkness. An old wooden door stands to the EAST.

What do you do?

-- Field "CommandField" properties:
-- Style: Rectangle, Lock Text: false, Show Lines: true


-- Button "Look" script:
on mouseUp
  global gHasLantern
  if gHasLantern is "true" then
    answer "With your lantern's light, you notice strange symbols carved into the walls. The symbols seem to spell out a warning, but the language is unfamiliar."
  else
    answer "The hall is dark and foreboding. You can barely see anything beyond the immediate area."
  end if
end mouseUp

-- Button "Go North" script:
on mouseUp
  global gHasLantern
  if gHasLantern is "true" then
    visual effect scroll up
    go to card "Upstairs"
  else
    answer "It's too dark to climb the stairs safely. You need a light source."
  end if
end mouseUp

-- Button "Go East" script:
on mouseUp
  visual effect scroll left
  go to card "Library"
end mouseUp

-- Button "Inventory" script:
on mouseUp
  showInventory
end mouseUp

-- Field "CommandField" script:
on returnInKey
  parseCommand field "CommandField"
end returnInKey


-- CARD 3: LIBRARY
-- ============================================
-- Card Name: "Library"
-- Fields: Description (locked), CommandField (unlocked)
-- Buttons: Take Lantern, Go West, Examine Books

-- Card script for "Library":
on openCard
  global gHasLantern, gVisitedLibrary, gScore
  -- Award points for first visit
  if gVisitedLibrary is "false" then
    add 5 to gScore
    put "true" into gVisitedLibrary
  end if
  -- Show or hide lantern button
  if gHasLantern is "false" then
    show button "Take Lantern"
  else
    hide button "Take Lantern"
  end if
  put empty into field "CommandField"
  select field "CommandField"
end openCard

on parseCommand cmd
  global gHasLantern, gExaminedLantern, gScore
  
  -- Check universal commands first
  if parseUniversalCommand(cmd) then
    put empty into field "CommandField"
    return
  end if
  
  put lower(cmd) into cmd
  
  if cmd contains "look" or cmd contains "examine room" then
    answer "The library is lined with rotting books. Dust covers every surface. A heavy wooden desk sits in the corner."
  else if cmd contains "west" or cmd contains "back" or cmd contains "entrance" then
    send mouseUp to button "Go West"
  else if cmd contains "take lantern" or cmd contains "get lantern" or cmd contains "pick up lantern" then
    send mouseUp to button "Take Lantern"
  else if cmd contains "examine lantern" or cmd contains "look at lantern" then
    if gHasLantern is "true" then
      if gExaminedLantern is "false" then
        add 2 to gScore
        put "true" into gExaminedLantern
      end if
      answer "The oil lantern is made of tarnished brass. It burns with a steady, warm flame."
    else
      answer "You see an old oil lantern sitting on the desk. It looks like it still has fuel."
    end if
  else if cmd contains "examine books" or cmd contains "read books" or cmd contains "look at books" then
    send mouseUp to button "Examine Books"
  else if cmd contains "examine desk" or cmd contains "look at desk" then
    answer "The desk is made of solid oak, now covered in decades of dust. The lantern sits atop it."
  else if cmd contains "take" or cmd contains "get" then
    answer "You see an oil lantern on the desk."
  else if cmd contains "north" or cmd contains "east" or cmd contains "south" then
    answer "You can't go that way."
  else
    answer "I don't understand that command. Type 'help' for assistance."
  end if
  
  put empty into field "CommandField"
end parseCommand

-- Field "Description" contents:
The library is lined with rotting books. A heavy wooden desk sits in the corner. On the desk, you see an oil lantern.

The door to the WEST leads back to the entrance hall.

-- Field "CommandField" script:
on returnInKey
  parseCommand field "CommandField"
end returnInKey


-- Button "Take Lantern" script:
on mouseUp
  global gHasLantern, gScore
  if gHasLantern is "true" then
    answer "You already have the lantern."
  else
    put "true" into gHasLantern
    add 10 to gScore
    answer "You take the oil lantern. It's still full of fuel and lights automatically."
    hide button "Take Lantern"
  end if
end mouseUp

-- Button "Examine Books" script:
on mouseUp
  answer "Most of the books are too damaged to read, their pages crumbling at a touch. One spine catches your eye: 'The Manor's Secret - 1887'. You try to open it, but it falls apart in your hands."
end mouseUp

-- Button "Go West" script:
on mouseUp
  visual effect scroll right
  go to card "Entrance"
end mouseUp


-- CARD 4: UPSTAIRS HALLWAY
-- ============================================
-- Card Name: "Upstairs"
-- Fields: Description (locked), CommandField (unlocked)
-- Buttons: Go North, Go South, Take Key

-- Card script for "Upstairs":
on openCard
  global gHasKey
  -- Show or hide key button
  if gHasKey is "false" then
    show button "Take Key"
  else
    hide button "Take Key"
  end if
  put empty into field "CommandField"
  select field "CommandField"
end openCard

on parseCommand cmd
  global gHasKey, gExaminedKey, gScore
  
  -- Check universal commands first
  if parseUniversalCommand(cmd) then
    put empty into field "CommandField"
    return
  end if
  
  put lower(cmd) into cmd
  
  if cmd contains "look" or cmd contains "examine room" then
    answer "The upstairs hallway is narrow and dark. The floorboards creak with every step. You see a locked door to the north."
  else if cmd contains "north" or cmd contains "door" or cmd contains "forward" then
    send mouseUp to button "Go North"
  else if cmd contains "south" or cmd contains "down" or cmd contains "downstairs" or cmd contains "back" then
    send mouseUp to button "Go South"
  else if cmd contains "take key" or cmd contains "get key" or cmd contains "pick up key" then
    send mouseUp to button "Take Key"
  else if cmd contains "examine key" or cmd contains "look at key" then
    if gHasKey is "true" then
      if gExaminedKey is "false" then
        add 2 to gScore
        put "true" into gExaminedKey
      end if
      answer "The brass key is ornate, with intricate scrollwork on its handle. It's surprisingly heavy."
    else
      answer "You see a brass key lying on the floor near the locked door."
    end if
  else if cmd contains "examine door" or cmd contains "look at door" then
    answer "The door is made of dark wood with an ornate brass keyhole. It's definitely locked."
  else if cmd contains "take" or cmd contains "get" then
    answer "You see a brass key on the floor."
  else if cmd contains "east" or cmd contains "west" then
    answer "You can't go that way."
  else
    answer "I don't understand that command. Type 'help' for assistance."
  end if
  
  put empty into field "CommandField"
end parseCommand

-- Field "Description" contents:
You've reached the upstairs hallway. The floorboards creak beneath your feet. To the NORTH is a locked door with an ornate keyhole. SOUTH leads back downstairs.

On the floor, you notice a brass key.

-- Field "CommandField" script:
on returnInKey
  parseCommand field "CommandField"
end returnInKey


-- Button "Take Key" script:
on mouseUp
  global gHasKey, gScore
  if gHasKey is "true" then
    answer "You already have the key."
  else
    put "true" into gHasKey
    add 15 to gScore
    answer "You pick up the brass key. It's cold to the touch and surprisingly heavy."
    hide button "Take Key"
  end if
end mouseUp

-- Button "Go North" script:
on mouseUp
  global gHasKey
  if gHasKey is "true" then
    answer "You unlock the door with the brass key. The lock clicks open with a satisfying sound..."
    wait 1 second
    visual effect dissolve slowly
    go to card "SecretRoom"
  else
    answer "The door is locked. You need a key to open it."
  end if
end mouseUp

-- Button "Go South" script:
on mouseUp
  visual effect scroll down
  go to card "Entrance"
end mouseUp


-- CARD 5: SECRET ROOM
-- ============================================
-- Card Name: "SecretRoom"
-- Fields: Description (locked), CommandField (unlocked)
-- Buttons: Read Note, Escape, Stay

-- Card script for "SecretRoom":
on openCard
  show button "Read Note"
  show button "Escape"
  show button "Stay"
  put empty into field "CommandField"
  select field "CommandField"
end openCard

on parseCommand cmd
  -- Check universal commands first
  if parseUniversalCommand(cmd) then
    put empty into field "CommandField"
    return
  end if
  
  put lower(cmd) into cmd
  
  if cmd contains "look" or cmd contains "examine room" then
    answer "The secret room is small and windowless... wait, no - there's a window on the far wall showing moonlight. In the center is an open wooden chest."
  else if cmd contains "read note" or cmd contains "examine note" or cmd contains "look at note" or cmd contains "read" then
    send mouseUp to button "Read Note"
  else if cmd contains "examine chest" or cmd contains "look at chest" then
    answer "The wooden chest is already open. Inside, you see only the faded note."
  else if cmd contains "examine window" or cmd contains "look at window" then
    answer "The window is just large enough to climb through. Outside, you can see the night sky and freedom."
  else if cmd contains "escape" or cmd contains "climb" or cmd contains "window" or cmd contains "leave" then
    send mouseUp to button "Escape"
  else if cmd contains "stay" or cmd contains "explore" or cmd contains "search" then
    send mouseUp to button "Stay"
  else if cmd contains "south" or cmd contains "back" or cmd contains "door" then
    answer "The door has closed behind you. There's no going back now."
  else if cmd contains "take" or cmd contains "get" then
    answer "There's only the note here, and it's too fragile to take."
  else
    answer "I don't understand that command. Type 'help' for assistance."
  end if
  
  put empty into field "CommandField"
end parseCommand

-- Field "Description" contents:
The locked room reveals a small chamber. In the center sits a wooden chest, already open. Inside is a faded note.

A window on the far wall shows moonlight streaming in.

-- Field "CommandField" script:
on returnInKey
  parseCommand field "CommandField"
end returnInKey


-- Button "Read Note" script:
on mouseUp
  global gScore
  add 20 to gScore
  answer "The note reads:" & return & return & "'Congratulations, brave explorer. You have found the secret of the Forgotten Manor. Now you must choose: escape to freedom, or stay and uncover deeper mysteries...'" with "Continue"
end mouseUp

-- Button "Escape" script:
on mouseUp
  global gScore
  add 30 to gScore
  visual effect dissolve
  go to card "GoodEnding"
end mouseUp

-- Button "Stay" script:
on mouseUp
  global gScore
  add 5 to gScore
  visual effect dissolve
  go to card "CuriousEnding"
end mouseUp


-- CARD 6: GOOD ENDING
-- ============================================
-- Card Name: "GoodEnding"
-- Fields: EndingText (locked, centered)
-- Buttons: Play Again, Quit

-- Field "EndingText" contents:
You climb through the window and escape into the night. The manor's secrets remain hidden, but you are free.

THE END

Your Choices Led You to Freedom


-- Button "Play Again" script:
on mouseUp
  global gScore
  put calculateRank(gScore) into playerRank
  answer "GAME OVER" & return & return & ¬
    "Final Score: " & gScore & " points" & return & ¬
    "Rank: " & playerRank with "New Game", "Quit"
  if it is "New Game" then
    resetGame
    visual effect dissolve
    go to card "Title"
  else
    visual effect dissolve
    go to card "Title"
  end if
end mouseUp

-- Button "Quit" script:
on mouseUp
  visual effect dissolve
  go to card "Title"
end mouseUp


-- CARD 7: CURIOUS ENDING
-- ============================================
-- Card Name: "CuriousEnding"
-- Fields: EndingText (locked, centered)
-- Buttons: Play Again, Quit

-- Field "EndingText" contents:
You decide to stay and explore further. As you search the room, the door slams shut behind you. You hear footsteps approaching...

Perhaps some secrets are better left undiscovered.

THE END

Your Curiosity Was Your Downfall


-- Button "Play Again" script:
on mouseUp
  global gScore
  put calculateRank(gScore) into playerRank
  answer "GAME OVER" & return & return & ¬
    "Final Score: " & gScore & " points" & return & ¬
    "Rank: " & playerRank & return & ¬
    "(Brave, but foolish!)" with "New Game", "Quit"
  if it is "New Game" then
    resetGame
    visual effect dissolve
    go to card "Title"
  else
    visual effect dissolve
    go to card "Title"
  end if
end mouseUp

-- Button "Quit" script:
on mouseUp
  visual effect dissolve
  go to card "Title"
end mouseUp


-- ============================================
-- COMPLETE CARD LAYOUT SPECIFICATIONS
-- ============================================

-- CARD 1 (Title):
-- Field "TitleText": 300x150, position (106,80), centered, Chicago 18pt, transparent
-- Button "Start": 120x30, position (196,200), rounded rectangle
-- Button "Help": 100x25, position (206,240), rounded rectangle

-- CARD 2 (Entrance):
-- Field "Description": 400x120, position (56,30), Chicago 12pt, locked
-- Field "CommandField": 350x25, position (81,250), unlocked, showLines, rectangle
-- Button "Look": 80x25, position (50,180)
-- Button "Go North": 80x25, position (150,180)
-- Button "Go East": 80x25, position (250,180)
-- Button "Inventory": 80x25, position (350,180)

-- CARD 3 (Library):
-- Field "Description": 400x100, position (56,30), locked
-- Field "CommandField": 350x25, position (81,250), unlocked, showLines
-- Button "Take Lantern": 100x25, position (50,160)
-- Button "Examine Books": 110x25, position (170,160)
-- Button "Go West": 80x25, position (300,160)

-- CARD 4 (Upstairs):
-- Field "Description": 400x100, position (56,30), locked
-- Field "CommandField": 350x25, position (81,250), unlocked, showLines
-- Button "Take Key": 80x25, position (50,160)
-- Button "Go North": 80x25, position (150,160)
-- Button "Go South": 80x25, position (250,160)

-- CARD 5 (SecretRoom):
-- Field "Description": 400x100, position (56,30), locked
-- Field "CommandField": 350x25, position (81,250), unlocked, showLines
-- Button "Read Note": 90x25, position (50,160)
-- Button "Escape": 80x25, position (160,160)
-- Button "Stay": 80x25, position (260,160)

-- CARDS 6-7 (Endings):
-- Field "EndingText": 400x200, position (56,40), centered, Chicago 14pt, locked
-- Button "Play Again": 100x30, position (156,260)
-- Button "Quit": 80x30, position (266,260)

-- ============================================
-- ENHANCED SCORING SYSTEM
-- ============================================
-- Exploring Library (first visit):  +5 points
-- Taking Lantern:                  +10 points
-- Taking Key:                      +15 points
-- Examining Lantern:                +2 points
-- Examining Key:                    +2 points
-- Reading Note:                    +20 points
-- Escaping:                        +30 points
-- ────────────────────────────────
-- MAXIMUM SCORE:                    84 points
-- Alternate ending (Staying):       59 points

-- ============================================
-- END OF COMPLETE EDITION
-- ============================================
