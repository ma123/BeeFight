# Bee Fight

A small physics game for Android built with [AndEngine](https://github.com/nicolasgramlich/AndEngine). Fly a bee through a garden full of thorns and collect every flower before the time runs out.

## Gameplay

- **Fly with the on-screen joystick** in the bottom-left corner. The bee turns to face the way it flies.
- **Collect all the flowers** in the level to win. Flowers pulse so they are easy to see.
- **Avoid the thorns.** Touching one costs a life.
- **Leaves** are platforms you can land on.
- **Beat the clock.** Each level has a time limit; when it reaches zero the level is lost.
- **Three levels.** Winning a level unlocks the next one, and progress is saved.
- Sounds for collecting a flower, winning, and losing. Landscape only.

## Levels

Levels are XML files in `assets/level/`. The root element sets the size, the number of lives, and the time limit; each entity places one object:

```xml
<level width="1200" height="1050" life="3" time="30">
    <entity x="0"   y="0"   type="thorn"/>
    <entity x="300" y="200" type="leaf"/>
    <entity x="600" y="500" type="flower"/>
    <entity x="100" y="300" type="player"/>
</level>
```

| Type | Object |
| --- | --- |
| `player` | Where the bee starts |
| `flower` | Something to collect; all of them must be collected to win |
| `thorn` | Hazard: costs a life on contact |
| `leaf` | Static platform |

Add a level by creating `4.lvl` and making it selectable in `LevelScene.java`.

## Project structure

```text
src/sk/twostrings/beefight/
├── GameActivity.java          Engine setup, camera, shared preferences
├── base/BaseScene.java        Common scene base class
├── manager/
│   ├── ResourcesManager.java  Textures, fonts, sounds
│   └── SceneManager.java      Switching between scenes
├── object/BeePlayer.java      The bee: sprite, physics body, camera follow
└── scene/                     Splash, Loading, MainMenu, Level select, Game
assets/level/                  1.lvl – 3.lvl
assets/font/                   Luckiest Guy font
```

Physics uses the AndEngine Box2D extension.

## Building it

This is an Eclipse ADT project from 2014–2015 (`target=android-20`, minimum Android 2.2 / API 8). It needs three library projects that are not in the repository:

- AndEngine **GLES2-AnchorCenter** branch
- AndEnginePhysicsBox2DExtension (**GLES2-AnchorCenter** branch)
- `appcompat_v7`

`project.properties` points to them with relative paths from the original computer. To build:

1. Clone AndEngine and the Box2D extension (GLES2-AnchorCenter branches) next to this project, and fix the paths in `project.properties`, or
2. Import the project into Android Studio (**File → New → Import Project**), then add AndEngine and the Box2D extension as library modules.

AndEngine is no longer maintained, so expect to raise SDK versions and fix a few deprecations.

`bin/BeeFight.apk` is an old build. The `assets/font/.svn/` folder is left over from Subversion and can be deleted.
