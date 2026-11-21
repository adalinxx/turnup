# Turnup

A lost and found that no company runs, built around the people who lost
something. Post what you lost, with a reward if you like; whoever finds it
sees it first and talks to you privately to get it back. Nobody needs
coins, an email address or a password: coins only move when an owner pays
the reward they offered.

Turnup keeps its data on Lattice chains and has no server of its own. The
page reads every record from a node and checks it against the chain's own
hashes. Each person's key sits behind a passkey in their
[Selfhold](https://wallet.selfhold.app) wallet, which signs every change.
The fee is paid with a few seconds of the device's work, through a fee
sponsor.

## Using it

- **Nearby**: a map, with what was lost (amber) and found (green) in view.
  What people are looking for is listed first, with any reward on it.
  Filter by lost or found and by kind of thing.
- **I lost something / I found something**: kind of thing, a few words, a
  pin on the map (shown only to about 100 m), when, a description, and up to
  three photos. A finder can ask the owner a question only the owner could
  answer, and say where the thing is now. Before a finder posts, the losses
  nearby that it could be are shown first. The form keeps a draft while you
  write.
- **Rewards**: an owner can offer a reward in coins. Nothing is paid up
  front: once it's back, the owner's post asks who gave it back and pays
  them from the owner's Selfhold account, with a receipt both of them see.
  Rewards are paid in the coin of `?coin=` (default `Nexus/testnet`).
- **A post**: anyone can press "Is this yours?" (on a find) or "Have you
  found this?" (on a loss) and send a private message. On your own post you
  see **possible matches**, worked out on your device from nearby posts of
  the other kind, with the reasons ("Same kind of thing", "120 m away",
  "Found a day later"). You can also mark it returned, reopen, edit or
  delete it.
- **Messages**: one thread per post and person. Messages are sealed so only
  the two of you can read them, and you can share where you are. A finder
  closes the post from the thread once the thing is handed over.
- **Tags**: make a QR tag for your keys, bag or laptop and print a sheet of
  them. Whoever scans it sees its name and your note, never your account,
  and can message you. You can mark a tag missing.

You sign in the first time you post or send something. One passkey prompt
makes a Selfhold account and opens your messages on that device. After
that, each change is one approval in Selfhold's window. It shows at once,
and lands in a block or two.

## How it is kept

- **Chains**: a root chain holds inbox keys, messages, tags, and posts from
  places that have no area chain. An **area chain** is a child of the root
  named by a geohash prefix of 2–4 characters (`dr5` is about 150 km around
  New York). Posts inside an area go on its chain, which people nearby can
  host. The page finds areas from the root's committed children and uses one
  only if it runs the root's exact spec (same policy, same rules).
- **Records** follow one ownership policy (the one Stoa and Rave use):
  every key is `user/<account>/…` or `index/…/<account>`, and the account
  must sign. `client/records.mjs` has the layout:
  - `user/<a>/post/<id>`: an item, tag or message.
  - `user/<a>/post/<id>/media/<n>`: an item's photos.
  - `user/<a>/box`: the account's inbox public key.
  - `index/geo/<g1>/…/<g6>/<id>/<a>`: where an open item is.
  - `index/inbox/<b>/<mid>/<a>`: a message for `b`.
  - `user/<a>/reward/<id>` on the reward chain: the receipt for the reward
    on `a`'s item `id`, written in the same transaction as the payment.
- **Private messages** (`client/seal.mjs`): the inbox key is X25519, made
  from the wallet's deterministic signature over a fixed text, so the same
  passkey opens the same inbox on any device. A message's content key is
  wrapped for both sender and recipient (X25519, HKDF-SHA-256, AES-GCM).
  Anyone can see who wrote to whom and when, but not what.
- **Photos** are re-encoded on the device (which drops their location
  metadata), cropped square, and kept by the storage sponsor in exchange
  for the device's work.

## Running it

The page is static. Serve the repository root and open `/app/`:

```sh
python3 -m http.server 8765   # then open http://127.0.0.1:8765/app/
```

It reads the test network by default. A link may carry `?node=` (comma
separated), `?chain=`, `?sponsor=`, `?wallet=` and `?coin=` for that visit.

## Moving to a new chain

A chain's policy is fixed at its genesis, so changing the rules means a new
chain, and the Names chain's `turnup` pointed at it. `policy/` is the policy
for that next chain: Stoa's (the module the chains run now, `chain/policy.wasm`)
plus one record, `migrated-from`, naming the chain it carries on from and the
last block of it this one reads (its height, and its CID, which the reader
checks the block by):

```json
{"chain":"Nexus/testnet/turnup-b3494e","height":123456,"block":"bafyrei…"}
```

The value is built into the module from `policy/migrated-from`, so the new
chain's spec commits to it. Anyone may write that exact value once; nothing
else may be written there, and it is never changed or deleted. Built from an
empty file, the module refuses the key.

Nothing is copied. Every record is its writer's, so only its writer could
copy it; instead the new chain falls back to the old one, as ENS's 2020
registry fell back to the registry before it:

1. Announce a block height H on the old chain, and when it is reached, take
   the CID of the block at H.
2. Put the value in `policy/migrated-from`, build, copy the module to
   `chain/policy.wasm` and its CID to `chain/spec.json`. Launch the new root
   and its area chains with that spec, write `migrated-from` on each, and
   fund the fee sponsor there.
3. Point `turnup` at the new root. From then on the app writes only to the
   new chain. It reads a key there first and, when the new chain has no such
   key, from the old chain at that block (`client/state.mjs` `atBlock`).
   Anything written to the old chain after it is not read.
4. A record moves when its writer next changes it: the change is written to
   the new chain. A record nobody changes stays where it is, still read.

Two things the app does for this. A post moved to the new chain is new
there, so its `"time"` is the time it moved (the policy takes no older);
the app keeps the time it was first posted in another field. And a record
deleted while only the old chain holds it would still be read from there,
so the app writes it on the new chain marked gone instead.

## Tests

```sh
npm test                       # records, sealing, matching
(cd policy && cargo build --release --target wasm32-unknown-unknown) && \
  node --test policy/test/policy.test.mjs   # the next chain's policy
cd e2e/ui && npm install && \
  LATTICE=<lattice-node>/.build/debug/lattice \
  LATTICE_SPONSOR=<lattice-sponsor>/.build/debug/lattice-sponsor \
  LATTICE_WALLET_WEB=<selfhold>/dist-web npm test
```

The UI tests start a private stack (`e2e/stack.mjs`): a node mining the root
and a `dr5` area chain, a fee sponsor, and Selfhold's window. They then act
as each person in their own browser with their own passkey: a visitor, a
finder, an owner, a passer-by, someone snooping on a thread, and a tag's
finder. Nobody in them holds coins, except the owner when paying the reward
they offered (the stack's miner funds them, in the root chain's coin).

## Licence

MIT. Vendored code keeps its own licence: Leaflet (BSD-2), noble curves
(MIT), qrcode-generator (MIT), the Lattice SDK, Selfhold's client and
moniker-sdk, and Schibsted Grotesk (OFL).
