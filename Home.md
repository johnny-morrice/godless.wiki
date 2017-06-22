# Godless is a peer-to-peer database

You don't protect your data by storing it on a physically isolated host.  Instead, you protect it WITH MATHS.

## Example queries

Upload some data and sign it:

```
godless query plumbing --query 'join books signed "QmdLPjSq1RprujGUuH3ATYe4zifEtDRR6LtxMtDqsAfyec" rows (@key=book50, authorName="EL James", publisher="Don'\''t wanna know")'
```

Select some data if it matches the signature and the where clause:

```
godless query plumbing --query 'select books signed "QmdLPjSq1RprujGUuH3ATYe4zifEtDRR6LtxMtDqsAfyec"'
```

The signatures there are base58 encoded hashes of your public key.

## Other commands

Initialize your system:

```
godless init
```

Generate a new key:

```
godless key gen
```

The last has a glitch at the moment: you can only have one private key!  Shall be fixed in the next release.  You can add more public keys by editing `$HOME/.godless.json`

Run a server

```
godless store server
```

Run a peer to peer server

```
godless store server --topics=my-godless-thing
```

Run a public server:

```
godless store server --public --topics=my-godless-thing
```

Godless maintains an index of all data in the network.  A public server will sync with anyone else using the same channel.  The default behaviour is only to sync indexes with those for whom you have a public key. (Index entries are signed).


