(Everything will be on this page while various things get fleshed out.  More organization will happen on a JIT basis.)

# Planning
## Initial Thoughts
The whole of an mserv is pretty big and entails lots of pieces.  So to start, we should focus on the core elements and build outwards.  The very kernel of mserv is a service that streams audio that it selects to several listeners.  The initial selection algorithm can just be to play everything in a directory in lexical order.  The initial transcoder can just be from ogg to ogg.  The initial output is the part that we kind of can't minimize; I don't see how we get to bite off a smaller piece than "it integrates with `libshout` to make a ShoutCast endpoint available".

However, those pieces qualify as an MVP, since they allow the fundamental mserv activity -- listening to the same music together -- to take place.

## Additional bits (to be turned into tickets over time, these are just freeform notes to get them written down)
* Command interfaces
    * CLI:  `$ music rate 5`
    * API:  [POST 5](https://example.org/mserv/rating)
    * Chat server: `/msg mservbot rate 5`
        * I don't think mserv needs to implement its own chat interface; the ability to stand up an IRC bot seems sufficient.  The only real problem there is presence detection, though the bot *could* be responsive to IRC status messages.
        * We might be able to do this on the streaming end with a parameter in the request.  I don't know much about the state of the art on streaming players and libshout, though, so this is very theoretical.
* Metadata
    * All the usual ID3 stuff
    * There's no reason not to allow arbitrary other tags and properties
    * Also I know some folks care about the distinction between performer, composer, album, track, and recording
* Ratings and rating language
    * Per-user ratings across all metadata properties and values.
        * `rate 5`:  Rate the current exact track a 5
        * `rate rush 5`:  Rate all tracks that match `rush` a 5
        * `rate artist=rush 5`:  Rate all tracks with an `artist` property matching `rush` a 5
        * `rate -default artist=rush 5`:  Apply a default rating such that any tracks whose `artist` property matches `rush` will be treated as being rated 5 unless they have an explicit rating set
        * `rate artist=rush or artist="dream theater" 5`:  Rate all tracks with an `artist` property matching `rush` or an `artist` property matching `dream theater` a 5
        * `rate artist=rush|"dream theater"`:  Ditto, but shorter
* Song selection
    * Straight play-through of a queue
    * Weighted randomized play taking into account the preferences of listeners
        * Optionally taking recency into account
    * Filtering and reweighting based on arbitrary criteria