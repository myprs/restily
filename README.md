# restily
restily - a cli frontend to restic for simplified backups, inspired by (aka mimicking) duply, but implemented in golang

## Preface

Duply has made my every day usage of duplicity a breeeze, while restic, as it appeared, looked like a more perfect version of duplicity. What I am missing now, is a cli frontend for restic, providing all these goodies:

* having "profiles", defining properties of a backup,
* running simple commands on these backups/profiles,
* stacking these basic commands by concatenating them by logical operations (neutral/and/or),

To get an idea please refer to the duply website
* https://www.duply.net/Duply_(simple_duplicity)

or its man page
* https://linux.die.net/man/1/duply

### Naming the tool

I wanted to stay close to the idea used for naming duply ("duplicity" -> "duply") which naturally would had lead from "restic" to "restly". I felt that this was too close to "REST" and can be misleading. So I went for leaving the "i" in and I ended up choosing "restily".