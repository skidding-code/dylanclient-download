Villager News for DylanClient

Put this folder next to index.html on your site as "villagernews/". Villager News is listed under Fabric Mods (right shift
menu) and starts switched off. Nothing is downloaded until a player turns it on; then the client reads
villagernews/pack.json next to the page first, then /addons/villagernews/2/pack.json on the DylanClient relays and the
relays in the player's list, so single-file builds without this folder still work while a relay hosts it.
On a relay these files belong in villagernews/2/; villagernews/ itself keeps the files of the older Villager News for older clients.

  pack.json     manifest the client reads (version, content key, file names)
  core.dpack    textures, models, animations, lang, item files, voice line table and Santa's Sack mazes (split into core.dpack.partN.dylan for hosts with file size limits)
  audio.idx     index of the sounds; the sounds themselves are in audio/ and load in small pieces when they are first needed

The client downloads the assets once, keeps them in browser storage and downloads again only when "key" in
pack.json changes. Rebuild this folder with tools/release/make-villagernews.js.
All sounds, textures, models and animations belong to Oreville Studios and Element Animation (Villager News add-on).
