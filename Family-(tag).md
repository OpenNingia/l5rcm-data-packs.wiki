= Family element

[source, xml]
<Family clanid="crab" name="Hida" id="crab_hida">
  <Trait>strength</Trait>
</Family>

[frame="topbot",options="header,footer"]
|======================
|Field |Description
|`id`        |Unique identifier used by the application, should be lowercase with no whitespaces
|`clanid`    |Clan identifier, same as the `id` field of the link:Clan (tag)[Clan] element
|`name`      |The Family name, human readable
|`Trait`     |One of: `stamina`, `willpower`,  `reflexes`, `awareness`, `strength`, `perception`, `agility`, `intelligence`
|======================