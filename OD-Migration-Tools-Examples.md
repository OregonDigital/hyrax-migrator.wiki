Example commands to make a pidlist for a given collection:

Dump by collection:
```
# Use asset-search tool in od-migration-tools
$ ./bin/asset-search -d ./data/dump/
> new

> refine collection http://oregondigital.org/resource/oregondigital:osu-baseball

# dump by set for given collection
> dump pidsbycollection osubaseball

# dump pids only for given collection
> dump pids osubaseball

> exit

# inspect output
$ less data/dump/osubaseball.yml
```
