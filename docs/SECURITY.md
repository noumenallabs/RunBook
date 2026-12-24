# Security principles

Points marked (assumed) were inferred from the code and need the owner to confirm them.

**Protect:** match history on the device, and player names.

**Boundaries**

- Matches are stored in the browser (IndexedDB). There is no server, account or network request.
- The event log is the source of the score. Derived numbers can always be rebuilt from it.
- Player and team names are shown as text, never as HTML.

**Realistic threats:** lost or damaged match data after an update, and browser storage being cleared.

**Out of scope:** a scorer who enters a false score, and a person with the unlocked phone. (assumed)

**Needs the owner's approval:** a storage change that cannot read old matches, any server or sync feature, analytics, and deploying.
