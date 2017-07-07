# Godless release planning

## Alpha 18

### Query console

I'm beginning work on a [demo app](https://github.com/johnny-morrice/pkgthing) on top of Godless and the idea of reflecting on the app domain by sending `godless query plumbing` commands was dreadful.

### Index tracks rows

The index only currently tracks Tables.  This won't scale for the demo I have in mind.

### Dirty tracker for memory image writes

If you've run alpha 17 you'll have noticed the periodic writes to IPFS.  This pulsing should only occur under load.

### Unit tests for packages with poor coverage

### Basic functional tests for services package and root package.

## What do release numbers mean

It's very early days for Godless and so I'd rather spend more energy on adding features right now, rather than worrying about backwards compatibility for an audience that does not actually exist. :)

Each Alpha release should be assumed to be incompatible with any other.

I'm getting a nice rhythm where I do an alpha release weekly.  I'd like to keep this up but it isn't set in stone.

## Beta and semver

Beta will be achieved when there is exists enough of a program that preserving its behaviour would be useful.    Therefore hitting beta will mark the adoption of semver.  It is intended that Godless will remain a relatively small system, so this should not take too long.