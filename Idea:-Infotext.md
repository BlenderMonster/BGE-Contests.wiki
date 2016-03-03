# Background
Each contest that collects different contributions in a single game instance would benefit from in-game information. This way a player could see a description how created a specific part of the game.

Beside of that any game can benefit from showing textual information.

This contest is about how to get and present information in a game. Each contribution should provide information about itself.

The winner can be part of the context framework for future contests.

The contribution should contain two parts, that are judge separately:
* Text provider: providing the text (String)
* Text viewer: presenting text (string) to the user

# Requirements

## General Requirements
* easy installation

## Text Provider
* easy text editing (when developing)
* implementation outside of the level (best outside from blend file)
* extra points: multilanguage support

## Text Viewer
Basic features
* usable for menus
* usable in levels (3D view)
* one line text
* multiline text

Extra features
* updatable on-the-fly 
* scrollable

What is expected to be seen in-game?

One single line field with the author(s) name(s) including label:
`Author: <contributors name(s)>`

## Demo File
One multiline field showing a text (or multiple texts) with:
* Usage:
** how to scoll (if implemented)
** how to switch pages (if implemented)
** how to change language (if implemented)
** how to use any other feature (if implemented)
* Credits:
** name - job
* Installation
** how to install
* Notes:
** Information on design
** Benefits 
** Drawbacks
** Special requirements