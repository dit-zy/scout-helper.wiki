several areas of the code need to be updated when a new major game patch (expansion) is released. when making these changes, please attempt to make the change as similar to existing code as possible. existing expansions should serve as examples of what each change should look like. you should attempt to replicate the case of existing code (PascalCase or lowercase, usually) to maintain consistency with existing code/data.

the following checklist summarizes the necessary updates, but the sections below have more specific detail about each change.

# CHECKLIST

+ ([details](#territory-enum)) update the `Territory` enum
+ ([details](#patch-enum)) update the `Patch` enum
+ ([details](#siren-hunts-data)) obtain and update the siren data
+ ([details](#bear-toolkit-data)) obtain and update the bear data

# TERRITORY ENUM

+ add new values for each hunt region in the new patch, to [the `Territory` enum](https://github.com/dit-zy/scout-helper/blob/09d03e158d7a1c6d3ad360e60b8192a512b47145/ScoutHelper/Models/Territory.cs#L8).
+ add entries to the end of [this conversion dictionary](https://github.com/dit-zy/scout-helper/blob/09d03e158d7a1c6d3ad360e60b8192a512b47145/ScoutHelper/Models/Territory.cs#L43) with the full display name of each new territory.

# PATCH ENUM

# SIREN HUNTS DATA

+ run the following code in the dev console, to extract the spawn point information for the new patch:

      $$('div.htt.zonecnt')
          .map(zone => {
              const marks = [...zone.querySelectorAll(':scope>h2')]
                  .map(mark => mark.textContent)
              
              const spawns = [...zone.querySelectorAll(':scope>div.mark')]
                  .map((spawn, i) => {
                      const getPosition = (style) => (42 * parseFloat(style.match(/(\d+(\.\d+)?)%/)[1])).toFixed(2)
                      return {
                          symbol: 'abcdefghijklmnopqrstuvwxyz'[i],
                          position: {
                              x: getPosition(spawn.style.left),
                              y: getPosition(spawn.style.top),
                          },
                      }
                  })
              
              return {
                  name: zone.id,
                  marks: marks,
                  spawns: spawns,
              }
          })

# BEAR TOOLKIT DATA