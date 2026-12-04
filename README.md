ROBOT STREETS
A 3D Stealth-Action Demo for GameMaker 8.0
Overview
Robot Streets is a 3D stealth-action game demo built with GameMaker 8.0, inspired by the classic tactical shooter I.G.I. (Project I.G.I.). Set in a fog-shrouded urban environment, you play as an operative navigating city streets filled with hostile robots. Move on foot or commandeer civilian vehicles — cars, trucks, and buses — to traverse the city and complete your objectives.

The project was created in 2019 and is designed exclusively for the Windows platform. The source is approximately 6.3 MB and opens directly in GameMaker 8.0.

Features
3D Environments — Fully modeled streets, intersections, and a variety of building types rendered in GameMaker's 3D pipeline.

Atmospheric Fog — Dense fog creates a mysterious, tense atmosphere and limits visibility, encouraging careful movement.

Multiple Traversal Options — Travel on foot for stealth and precision, or use vehicles for speed:

Cars — fast and agile

Trucks — heavier, durable

Buses — large, slow, and imposing

Robot Enemies — Hostile robots patrol the streets. Avoid or engage them as you make your way through the city.

Diverse Architecture — Several distinct building types populate the map, giving the city a varied skyline and layout.

Object-Oriented Design — The project makes extensive use of inheritance in GameMaker's object system, keeping the codebase readable, organized, and easy to extend.

Controls
(Adjust as needed to match your actual bindings — these are typical for a demo of this type.)

Action	Key
<UP>, <LEFT>, <RIGHT>	:		moving around
<SPACE>				        :		jump
<M>					          :		entering/exitng vehicles
<C>					          :		Crouch
<S>					          :		Stand up


Requirements
GameMaker 8.0 (required to open and edit the source)

Windows operating system (the demo is built for Windows only)

Installation & Running
Extract the project files to a folder of your choice.

Open GameMaker 8.0.

Load the project file (.gmk).

Press F5 (or use Run → Run Normally) to compile and play.

Note: The project is roughly 6.3 MB and was last developed in 2019. It should open and run without modification in a standard GameMaker 8.0 installation.

Project Structure & Design Notes
The game is organized around a class-like hierarchy using GameMaker's parent/child object relationships. For example:

A base vehicle parent object defines shared behavior (entering, exiting, movement), while car, truck, and bus objects inherit from it and override or extend specific properties.

A base enemy parent handles common robot AI routines, with specialized robot types inheriting from it.

This inheritance-based approach keeps the code readable, reduces duplication, and makes it straightforward to add new vehicles, enemies, or building types.

Known Limitations
Windows-only build.

This is a demo, not a complete game — content and polish are limited to what was produced in 2019.

Built for GameMaker 8.0; later GameMaker versions (Studio) are not directly compatible without conversion.

Credits
Developer: (your name here)

Engine: GameMaker 8.0 (YoYo Games)

Inspiration: I.G.I. — Project I.G.I. (stealth-action genre)

License
This project is provided as-is for educational and demonstration purposes. (Add your preferred license terms here.)

Enjoy the fog. Watch the streets. The robots are listening.
