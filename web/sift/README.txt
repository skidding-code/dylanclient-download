The Sift for DylanClient

Put this folder next to index.html on your site as "sift/". The Sift is a world add-on: it is switched on with a toggle
on the Create World screen, it is not an entry under Fabric Mods. Nothing is downloaded until a player creates a world
with the toggle on; then the client reads sift/pack.json, downloads the assets and the datapack once and keeps them in
browser storage. The datapack is copied into each world created with the toggle, so the world keeps working later.

  pack.json         manifest the client reads (version, content key, file names, sizes)
  core.dpack        textures, models, lang, particles and item files (split into core.dpack.partN.dylan for hosts with file size limits)
  audio.idx         index of all sounds and music
  audio/bN.dylan    sound and music buckets, downloaded only when a sound in them is first played
  datapack.zip      the world datapack: biomes, structures, loot, recipes, tags and the the_sift:the_sift feature flag
                    (split into datapack.zip.partN.dylan when it is larger than one part)
  LICENSE_the_sift  the MIT license of The Sift

The client downloads everything again only when "key" in pack.json changes. Rebuild this folder with
tools/release/make-sift.js from the extracted jar of Mielon's The Sift.

The Sift is made by Mielon and is used under the MIT license, see LICENSE_the_sift. The mob sounds taken from
Minecraft Dungeons II and some Soulshale textures and sounds taken from a Mojang snapshot are Mojang assets and
stay the property of Mojang.
