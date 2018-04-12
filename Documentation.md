Current state of documentation:
* Readme file need to be written, could include:
  * Game rules
  * How to play
  * Help and other usability documentation
* Functions are described in briefly throughout the code base before definition
  * Seems to be useful, should make understanding simple
  * XML comment format allows easy generation of a documentation file
  * Some functions lack either explanations or correct XML formatting:
    * file: UtilityFunctions
      * ~~AddExplosion~~
      * ~~AddSplash~~
      * _Animations - Just a list of animations so comments aren't needed.
      * ~~AddAnimation~~
      * ~~UpdateAnimations~~
      * ~~DrawAnimations~~
      * ~~DrawAnimationSequence~~
    * file: GameResources
      * ~~LoadFonts~~
      * ~~LoadImages~~
      * ~~LoadSounds~~
      * ~~LoadMusic~~
      * ~~ShowLoadingScreen~~
      * ~~PlaySwinGameIntro~~
      * ~~ShowMessage~~
      * ~~EndLoadingScreen~~
      * ~~NewFont~~
      * ~~NewImage~~
      * ~~NewTransparentColorImage~~
      * ~~NewTransparentColourImage~~
      * ~~NewSound~~
      * ~~NewMusic~~
      * ~~FreeFonts~~
      * ~~FreeImages~~
      * ~~FreeSounds~~
      * ~~FreeMusic~~
      * ~~FreeResources~~
    * file: GameLogic
      * ~~Main~~
    * file: GameController
      * ~~PlayHitSequence~~
      * ~~PlayMissSequence~~
    * file: Player.cs
      * ~~IsDestroyed~~
      * ~~Hits~~
      * ~~Score~~
      * ~~RandomizeDeployment~~
    * file: Ship.cs
      * ~~Columns~~
      * ~~Direction~~
      * ~~Ship~~
      * ~~Hit~~
      * ~~IsDestroyed~~
    * file: ShipName.cs
      * ~~Shipname~~

* Swingame documentation is available at:
  * http://www.swingame.com/
* Coding convention follows Microsofts .NET 4.0 framework standards
  * Full guidelines: https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/
  * Simple reference: http://www.dofactory.com/reference/csharp-coding-standards
