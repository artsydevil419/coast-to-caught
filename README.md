# Coast to Caught

An accessible geography detective game for Windows. A thief has stolen a treasure and is
running from state to state. Question witnesses, work out where the clues point, get a
warrant, and make the arrest before Sunday at 5 PM.

Built for screen reader users first (NVDA, JAWS, Narrator, or Windows voices with no screen
reader), with a large map and big, high-contrast text for players with low vision or full
sight. It's for kids and adults: clue difficulty can be set to Easy, Medium or Hard, or follow
your rank.

## Download

Go to the Releases section of this page and download one of these:

- **CoastToCaught-Setup.exe**: installs the game for you, with Start menu shortcuts. No admin
  rights needed.
- **CoastToCaught-Portable.zip**: unzip it anywhere, even a USB stick, and run
  `Coast to Caught.exe`. Saves stay in the Data folder beside it.

Windows may warn that the program is from an unknown publisher, because it isn't signed.
Choose More info, then Run anyway.

## Themes

- **The Velvet Paw Gang**: you're a detective dog at the Bureau of Barks chasing cat burglars.
- **Heist on the Rails**: a crew of thieves rides a mysterious black train, the Midnight Limited.
- **Shadows Across the States**: old-style noir with rain, jazz clubs and the Shadow Syndicate.
- **The Chrono Crew**: time-traveling thieves; clues lean toward history.

Each theme has its own suspects, witnesses, treasures, ranks, colors, music, travel sound
and arrival sound.

## Playing

Arrow keys move through menus, Enter chooses, Escape goes back, and F1 opens the full help.
During a case: I investigate, G travel, W warrant, N notebook, A almanac, K what you know
about the thief, T time left, L where you are, H hint, R repeat. Number keys pick menu items.
Control plus and Control minus change the text size.

The window has three parts. On the left is the drawn map. On the right is the menu, a normal
list your screen reader reads by itself, with the whole of the selected item shown in large
text under it. Below that is the Messages box: press Tab to move into it and read the last
thing the game said line by line, and Escape to go back to the menu.

Every state has its own soundscape (waves and gulls on the coast, desert wind, swamp frogs,
city traffic and more). In the travel menu, a click comes from the direction of each state,
left for west and right for east.

## Promotion exams and the Field Guide

Like the detective games that came with a reference book, Coast to Caught has a Field Guide
that sits outside the game: `Coast to Caught Field Guide.html`, in the game's folder. Field
Guide on the main menu opens it in your web browser, and it prints well too. Each state is a
heading, so a screen reader can jump between states with H.

When you have solved enough cases for a new rank, your chief gives you a promotion exam:
one question, such as a state's bird, its flower, or the year it became a state. Those facts
are only in the Field Guide. Type your answer; small typos and extra words like "the" are
fine. A wrong answer just means trying again later with a different question. Promotion
exams can be turned off in Settings, which makes promotions automatic.

## Recorded voices

Every witness line, narration line and clue can be played from an actor's recording. Any
line without a recording is read by your screen reader, so the game works fully with none.

The `voice` folder in the game's folder has `recording-script.txt` (grouped by speaker) and
`recording-script.csv` (for a spreadsheet). Record each line, save it under the file name
shown as `.ogg` or `.wav`, and put it in the `voice` folder. A line recorded for one theme
only goes in `voice\paws`, `voice\rails`, `voice\noir` or `voice\time`.

## Saves

Saves, settings and a log for bug reports are kept in `%APPDATA%\CoastToCaught`, or in the
Data folder for the portable copy.
