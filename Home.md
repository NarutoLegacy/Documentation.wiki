# Descrioption:

The [**LegacyCore** plugin](https://github.com/NarutoLegacy/LegacyCore) has its own documentation. This is mostly the overall documentation of the server.



---
# Player management:


## Permissions:

- You can edit permissions with LuckPermissions using the `/lp user (player) permission` command, and their permission groups using the `/lp user (player) parent` command.
- You are recommended to edit permissions, name prefixes and suffixes using the web editor through `/lp editor`.
- Some permission groups are ordered in permission tracks. For instance, all staff can be `junior-(staff)`, `(staff)` and `senior-(staff)`, and those three variants of the group are merged into a `(staff)` named track (e.g. `builder`). You can promote or demote users within existing tracks instead of removing a lower group and giving them a higher ground, or the reverse, by using `/lp user (player) promote/demote (track)`.


## Clans:

### Ranks:
- `passive`/`awakening`
- `academy`
- `genin1`
- `genin2`
- `chuunin`
- `jounin`


### To give clans:
- <code>/lp user (user) permission set magicspells.grant.(clan)-[(rank)](#ranks)</code> (e.g. `nara-academy`)
- `/c reload (user)`


### To remove clans:
- <code>/lp user (user) permission unset magicspells.(clan)-[(rank)](#ranks)</code> (e.g. `nara-academy`)
- `/c forget (user) *`
- `/c reload (user)`
