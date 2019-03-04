> This table may be outdated.
---
| Name | Plugin Version | Test Date | Tested Glowstone Build | Loads | Works | Fully-compatible | Notes | Plugin Type |
| ---- | -------------- | --------- | ---------------------- | ----- | ----- | ---------------- | ----- | ----------- |
  | [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) | 1.16.6 | 04.03.2019 | 2018.10.0-SNAPSHOT.a9445ff | :heavy_check_mark: | :heavy_check_mark: | N/A | | Spigot |
  | [EssentialsX](https://ci.ender.zone/job/EssentialsX/) | [2.16.1.0](https://ci.ender.zone/job/EssentialsX/707/) | 04.03.2019 | 2018.10.0-SNAPSHOT.a9445ff | :heavy_check_mark: | :heavy_check_mark: | N/A | | Spigot |
  | [EssentialsX AntiBuild](https://ci.ender.zone/job/EssentialsX/628/) | 2.15.0.16 | 04.07.2018 | 2018.6.0.12512b9 | :heavy_check_mark: | :x: | :x: | Enables without errors, but refuses to register its listeners as EssentialsX fails to load ([Github](https://github.com/EssentialsX/Essentials/blob/210494d0d15bd23a6c8bef13053aa16e275308ed/EssentialsAntiBuild/src/com/earth2me/essentials/antibuild/EssentialsAntiBuild.java#L21)). | Spigot |
  | [EssentialsX Chat](https://ci.ender.zone/job/EssentialsX/628/) | 2.15.0.16 | 04.07.2018 | 2018.6.0.12512b9 | :x: | :x: | :x: | Throws a ClassNotFoundException for net.ess3.api.IEssentials. | Spigot |
  | [EssentialsX GeoIP](https://ci.ender.zone/job/EssentialsX/628/) | 2.15.0.16 | 04.07.2018 | 2018.6.0.12512b9 | :x: | :x: | :x: | Throws a ClassNotFoundException for net.ess3.api.IEssentials.| Spigot |
  | [EssentialsX Protect](https://ci.ender.zone/job/EssentialsX/628/) | 2.15.0.16 | 04.07.2018 | 2018.6.0.12512b9 | :heavy_check_mark: | :heavy_check_mark: | :x: | Loads and enables, but immediately enters emergency mode as EssentialsX fails to load. Emergency mode messages players on login and prevents blocks being ignited and burned and entities being damaged, but does not prevent block placement or breakage. | Spigot |
  | [EssentialsX Spawn](https://ci.ender.zone/job/EssentialsX/628/) | 2.15.0.16 | 04.07.2018 | 2018.6.0.12512b9 | :x: | :x: | :x: | Throws a ClassNotFoundException for net.ess3.api.IEssentials. | Spigot |
  | [EssentialsX XMPP](https://ci.ender.zone/job/EssentialsX/628/) | 2.15.0.16 | 04.07.2018 | 2018.6.0.12512b9 | :x: | :x: | :x: | Throws a ClassNotFoundException for net.ess3.api.IEssentials. | Spigot |
  | [Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core) | [2.6.0-b738](https://ci.onarandombox.com/job/Multiverse-Core/738/) | 04.03.2019 | 2018.10.0-SNAPSHOT.a9445ff | :heavy_check_mark: | :heavy_check_mark: | N/A || Bukkit |
  | [OldCombatMechanics](https://www.spigotmc.org/resources/oldcombatmechanics-disable-1-9-hit-cooldown.19510/) | 1.6.6 | 04.03.2019 | 2018.10.0-SNAPSHOT.a9445ff | :heavy_check_mark: | N/A | :x: | | Spigot |
  | [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) | 4.4.0 | 03.03.2019 | 2018.10.0-SNAPSHOT.a9445ff | :x: | :x: | :x: | Loading error | Spigot |
