This is kind of like a roadmap of sorts but I doubt it's going to be done to-the-letter or even stay static for the most part. Things *will* keep changing while I try different methods of solving the problems I end up facing.

- - -

## The To-Do List
- [ ] Construct Overworld
    - Although it would be an excellent design exercise for me to create an entire, static overworld by hand by myself, I don't exactly have the time, artistic ability, nor level design ability to make that possible alone. That means in the long run it'll be better for me to create a system that lets the computer create an interesting environment out of what few parts I can create for it to use.
        - **CURRENT STATUS** : Underway.
    - [ ] Finish Main Area Generation Code
        - This step is concerning the main code for area generation, which simply sprinkles rooms about the structure randomly, depending on a function which can be overridden in child classes.
            - **CURRENT STATUS** : Almost finished. I'm doing small bits of cleanup and refactoring for minor issues, as well as cleaning up one major issue: During world generation, the debug console is absolutely *flooded* with failed-to-spawn messages. This is going to begin causing issues while I try to debug other stuff so I'm going to refactor the system to always spawn the actor but then move it if it's still colliding with any other actors and then delete it if a suitable spot hasn't been found yet, as opposed to how it is now, where it just randomly chooses points to spawn the actor at until it succeeds.
    - [ ] Implement SplineConnector and Corridor Creation Code
        - The SplineConnector is basically just a fancily-named corridor that is constructed along a spline. Due to the method of generation I'm following, corridors will have to be generated procedurally. I intend to research and implement a way to create corridors that allows me to link all of the rooms together in such a way that all rooms are reachable, although whether I should also aim for all intended openings to be accounted for or not is up in the air, as it may be easier and faster to just create a component that seals off an exit of a room if it's guaranteed to not get connected.
            - **CURRENT STATUS** : Hasn't Begun, but is close to beginning.
    - [ ] Implement Area-Intertwining Code
        - One immediate drawback of the way the system works is that even though multiple areas can be created at a given time to speed the process along faster, each area is basically an isolated patch of land that doesn't seem to really correlate geographically with anywhere else. As a result, after the first step has sprinkled about an appropriate set of rooms, the second step sees the map adding in the means to traverse between the areas, whether by manipulating positions of rooms, adding extra rooms between areas, or both.
            - **CURRENT STATUS** : Hasn't Begun.
    - [ ] Implement Terrain Generation Code
        - On one hand, constructing intricate, real-feeling dungeons out of a few simple pieces is awesome. On the other hand, however, it also creates very obvious room spaghetti that doesn't feel attached to anything. This is where terrain generation code would come in handy, or at least some way to modify preexisting terrain assets to account for holes "bored" through it by corridors and whatnot. The result is that some of the spaghetti mess gets hidden while some of it stays visible, making the environment feel more grounded and connected.
            - **CURRENT STATUS** : Hasn't Begun.
- [ ] Create Music Manager
    - This is going to be the next fair challenge along the path, as I'd like to create a BGM and ambient background audio system that can be manipulated through helper functions to suit assorted events, for both larger things such as beginning fights and smaller things like entering certain rooms or transitioning between areas. This is *not*, however, meant to be a complete audio management system; if a sound makes more sense to be played by an entity then it is due to be played by that entity.
        - **CURRENT STATUS** : Hasn't Begun.
- [ ] Add in Combat Mechanics
    - This may be a peculiar thing to have as a later addition to the game, but as things pan out and I'm not truly sure what direction this game may go, I'd like to have at least a bit of time and a bit more, well, *game*,  before I consider an entire second kind of play. However, if this has survived up to the point where it's next on the list, it is definitely going to become a part of the game and will most likely be the center of attention for some time as I create and then polish the mechanics to make sure that it's *fun* to engage with, as well as integrates well with the currently-existing mechanics of movement, spells, etc.
        - **CURRENT STATUS** : Hasn't Begun.
- [ ] Fix Compilation of Dedicated Server Executable
    - This is a thorn in my side that I'll admit I've been somewhat ignoring as it isn't *essential* to continue development of the game. However, at some point this *will* start to become an issue and I *will* need to address it. Hopefully the issue is marginally simple and easy to fix but as is the case with game development I am probably just seeing the small above-surface chunk of a huge, eldritch development iceberg.
        - **CURRENT STATUS** : Hasn't Begun.