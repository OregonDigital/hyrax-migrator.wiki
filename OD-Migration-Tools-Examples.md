Example commands to make a pidlist for a given collection:

Dump by collection:
```
# Use asset-search tool in od-migration-tools
$ ./asset-search -d ./searchdata/
>

> refine collection http://oregondigital.org/resource/oregondigital:osu-baseball

# dump by set for given collection
> dump pidsbycollection osubaseball

# dump pids only for given collection
> dump pids osubaseball

> exit

# inspect output
$ less searchdata/osubaseball.yml
```
