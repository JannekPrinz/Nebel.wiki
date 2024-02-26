# Game

All game systems (Renderer, Scheduler, etc.) can be accessed with the static Game struct.

## Variables
### bool running;
If the value is false, the program shuts down.
### AudioEngine* audio;
System to play different kinds of audio.
### Camera* camera;
A 3D Camera struct.
### Camera2D* camera2d;
A 2D camera struct.
### Platform* platform;
Handles windowing, Input, and other platform relevant tasks.
### Renderer* renderer;
instance of the chosen renderer.
### Resources* resources;
stores all loaded resources.
### Scheduler* scheduler;
This variable is timing the execution of functions. A delta time doesn't have to be multiplied inside these functions.
### UiSystem* ui;
Centerpoint of the ui. Nodes have to be added or removed from this system.
### std::map<uint64_t, Entity> entities;
this map stores all entities loaded in the game.
### Components* components;
This struct stores components of the ecs system.
### std::map<const char*, Scene> scenes;
This map stores all scenes loaded into the game.