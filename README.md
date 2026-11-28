# blind-deck-lander

Autonomous landing of a drone on the moving deck of a ship at sea, without
GNSS and without cameras: GNSS can be jammed or spoofed, and cameras lose
sight of the deck in fog, at night and in sea spray. Instead, the drone
measures its distance to radio beacons fixed on the deck and combines those
ranges with its own inertial sensors and with motion data sent from the ship.

**Status:** defining the problem. Nothing runs yet.

**Where things are:** problem statement in [docs/problem.md](docs/problem.md),
decisions in [docs/adr/](docs/adr/), work log in [docs/journal/](docs/journal/).
