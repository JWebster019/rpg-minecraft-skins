# RPG Minecraft NPC skins

The server resource pack for the RPG Minecraft server. Players download it automatically when they join, so the story NPCs' skins don't need anything installed by hand.

- `rpg-npc-skins.zip` is the pack the server points at (`server.properties` `resource-pack=`).
- `pack/` is the same pack unzipped, so changes are easy to see.
- The skins are painted by `rpg_assets/npc_skins.py` in the main (private) RPG-Minecraft repo. After changing them, rebuild the zip and update `resource-pack-sha1` in `server.properties`, or players keep their cached copy.
