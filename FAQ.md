# How does Godless compare to other decentralized databases?

Godless is a simple system!  We don't do clustering, or consensus.  What we do attempt to provide is a solid system for simple apps.

Sometimes you don't want to take over the world, you just want to copy your share app domain data from point A to points B through Z without having to rent a bunch of servers.  Godless aims to let you do that without too much fuss.

TLDR; godless aims to provide a lot less than BigchainDB, but enough to be workable for small apps on the public net.

# Is there a documented protocol?

Frankly I'd like to keep the protocol simple enough that we can describe it in this FAQ.

Godless maintains an index of all data in the system.  This is called the Index.

The actual data is distributed around IPFS.  These data blobs are called Namespaces.

Indexes and namespaces are CRDT structures which means they can always merged without conflict.  So any peer can add anything, and it will all be okay.

Your data consistency is ensured through public key cryptography.

Indexes are updated by taking the hash of an index and sending it over pubsub.

All data on the wire or in IPFS is represented using protocol buffers.

# How is performance?

We maintain a fast mmapped cache that allows godless to wrap around some of the problems in IPFS (slow performance, some sequential processing).

Godless is concurrent, and provides options to tweak aspects of its parallel runtime behaviour.

Godless is written in Go.  Now go is not C++, and it's not Rust, but with Go it is easier to write fast code than it can be in scripting languages.

*This much is true today, but at this early stage (I write at 0.18.1), some things remain a little slow (although you can do those slow things in parallel).  Performance work is planned for 0.20.0.*

# What do release numbers mean?

Godless uses [Semantic Versioning](http://semver.org/).

Early versions used a simpler scheme with a single integer to denote versions (partly to scare people away from trying unstable software :)

# Beta

It is looking like beta will be achieved around the 0.2*.0 mark.

Godless will always be a small system.  There may be some small additions beyond this point, and maybe some tweaks around how exactly those features are delivered, but you should not expect many new features.  I'd rather concentrate on making what we have useful and hardened.