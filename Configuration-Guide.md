The `glowstone.yml` file allows you to edit your server settings. It can be found by default in the `config` directory in your server installation.

## Table of Contents

### [glowstone.yml](#glowstoneyml-1)
 - [server](#server)
 - [console](#console)
 - [game](#game)
 - [world](#world)
 - [folders](#folders)
 - [files](#files)
 - [advanced](#advanced)
 - [extras](#extras)
 - [creatures](#creatures)
 - [database](#database)
 - [libraries](#libraries)
### [worlds.yml](#worldsyml-1)


# glowstone.yml
## server
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>ip</td><td>string</td><td></td><td>Which interface the server should listen on, usually blank.</td></tr>
<tr><td>port</td><td>integer</td><td>25565</td><td>The port the server should listen on.</td></tr>
<tr><td>name</td><td>string</td><td>Glowstone Server</td><td>The server's name, used in queries.</td></tr>
<tr><td>log-file</td><td>string</td><td>logs/log-%D.txt</td><td>Where the log is stored relative to the server folder.</td></tr>
<tr><td>online-mode</td><td>boolean</td><td>true</td><td>Whether connecting players are authenticated. Only disable this if you know what you are doing.</td></tr>
<tr><td>max-players</td><td>integer</td><td>20</td><td>The maximum number of players on the server.</td></tr>
<tr><td>whitelisted</td><td>boolean</td><td>false</td><td>Whether the whitelist is enabled.</td></tr>
<tr><td>motd</td><td>string</td><td>Glowstone Server</td><td>The message shown in the server list.</td></tr>
<tr><td>shutdown-message</td><td>string</td><td>Server shutting down.</td><td>The message used to kick players when the server stops.</td></tr>
<tr><td>allow-client-mods</td><td>boolean</td><td>true</td><td>Tell Forge clients whether or not the server allows for client mods.</td></tr>
<tr><td>snooper-enabled</td><td>boolean</td><td>false</td><td>Whether Minecraft stats reporting is enabled. Currently not implemented.</td></tr>
<tr><td>prevent-proxy-connections</td><td>boolean</td><td>true</td><td>Whether the server should verify that the same IP that is used for connecting to the server is also used for authenticating with the Mojang servers.</td></tr>
</table>

## console
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>use-jline</td><td>boolean</td><td>true</td><td>Whether the fancy console is enabled. Disable if you're having console problems.</td></tr>
<tr><td>prompt</td><td>string</td><td>'>'</td><td>The console prompt that appears before the input field</td></tr>
<tr><td>date-format</td><td>string</td><td>HH:mm:ss</td><td>How the time and date are displayed within the console.</td></tr>
<tr><td>log-date-format</td><td>string</td><td>yyyy/MM/dd HH:mm:ss</td><td>How the time and date are logged in the log files.</td></tr>
</table>

## game
Used to configure gameplay settings.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>gamemode</td><td>string</td><td>SURIVAL</td><td>The default gamemode, one of SURVIVAL, CREATIVE, ADVENTURE, or SPECTATOR.</td></tr>
<tr><td>gamemode-force</td><td>boolean</td><td>false</td><td>Whether players are forced to the default gamemode on join.</td></tr>
<tr><td>difficulty</td><td>string</td><td>NORMAL</td><td>The difficulty, one of PEACEFUL, EASY, NORMAL, or HARD.</td></tr>
<tr><td>hardcore</td><td>boolean</td><td>false</td><td>Whether hardcore mode (ban on death) is enabled.</td></tr>
<tr><td>pvp</td><td>boolean</td><td>true</td><td>Whether player vs. player mode is enabled. Currently not implemented.</td></tr>
<tr><td>max-build-height</td><td>integer</td><td>256</td><td>The maximum height at which players may build.</td></tr>
<tr><td>announce-achievements</td><td>boolean</td><td>true</td><td>Whether achievements are announced in the chat.</td></tr>
<tr><td>allow-flight</td><td>boolean</td><td>false</td><td>Whether flight prevention is disabled. Currently not implemented.</td></tr>
<tr><td>command-blocks</td><td>boolean</td><td>false</td><td>Whether command blocks are enabled. Currently not implemented.</td></tr>
<tr><td>resource-pack</td><td>string</td><td></td><td>The URL of the resource pack to send to clients by default.</tr></td>
<tr><td>resource-pack-hash</td><td>string</td><td></td><td>The hash of the resource pack for data integrity purposes.</tr></td>
</table>

## world
Used to choose how the default worlds are configured. For advanced world configuration, a plugin such as Multiverse may be appropriate.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>name</td><td>string</td><td>world</td><td>The name of the main world.</td></tr>
<tr><td>seed</td><td>string</td><td></td><td>The seed to use for the main world, or blank for random.</td></tr>
<tr><td>level-type</td><td>string</td><td>DEFAULT</td><td>The world type to use for the main world, one of DEFAULT, FLAT, DEFAULT_1_1, LARGEBIOMES, or AMPLIFIED.</td></tr>
<tr><td>spawn-radius</td><td>integer</td><td>16</td><td>The radius around a world's spawn point to protect from damage, or 0 to disable.</td></tr>
<tr><td>view-distance</td><td>integer</td><td>8</td><td>The radius of the area of chunks to send to players.</td></tr>
<tr><td>gen-structures</td><td>boolean</td><td>true</td><td>Whether structures (villages, strongholds, etc.) are generated.</td></tr>
<tr><td>allow-nether</td><td>boolean</td><td>true</td><td>Whether a Nether is created by default.</td></tr>
<tr><td>allow-end</td><td>boolean</td><td>true</td><td>Whether an End is created by default.</td></tr>
<tr><td>keep-spawn-loaded</td><td>boolean</td><td>true</td><td>Whether chunks around world spawns are kept loaded by default.</td></tr>
<tr><td>populate-anchored-chunks</td><td>boolean</td><td>false</td><td>Whether anchored chunks, like world spawns, are populated as soon as they are loaded. False means that these chunks will wait to be populated until a player loads those chunks for the first time, resulting in a long "Downloading terrain" wait time, and server stutter on first world join.</td></tr>
<tr><td>classic-style-water</td><td>boolean</td><td>false</td><td>Changes the water flow behavior to be finite with a moving source.</td></tr>
<tr><td>disable-generation</td><td>boolean</td><td>false</td><td>Disables world generation.</td></tr>
</table>

## folders
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>plugins</td><td>string</td><td>plugins</td><td>The plugins directory relative to server root.</td></tr>
<tr><td>update</td><td>string</td><td>update</td><td>The directory relative to 'plugins' to copy updates from on startup.</td></tr>
<tr><td>worlds</td><td>string</td><td>worlds</td><td>The world container relative to server root.</td>
<tr><td>libraries</td><td>string</td><td>lib</td><td>The libraries directory relative to server root.</td>
</table>

## files
All files are relative to the config directory.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>permissions</td><td>string</td><td>permissions.yml</td><td>The file to read custom permissions from.</td></tr>
<tr><td>commands</td><td>string</td><td>commands.yml</td><td>The file to read command aliases from.</td></tr>
<tr><td>help</td><td>string</td><td>help.yml</td><td>The file to read help topics from.</td></tr>
</table>
 
## advanced
Advanced server configuration options.
<table>
<tr><th colspan="2">Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td colspan="2">connection-throttle</td><td>integer</td><td>4000</td><td>Time in milliseconds a client must wait before reconnecting.</td><tr>
<tr><td colspan="2">idle-timeout</td><td>integer</td><td>0</td><td>How long until an AFK player is kicked (0 for never).</td></tr>
<tr><td colspan="2">warn-on-overload</td><td>boolean</td><td>true</td><td>Whether to show warnings if the server is overloaded.</td></tr>
<tr><td colspan="2">exact-login-location</td><td>boolean</td><td>false</td><td>Whether to skip fixing block collisions on player login.</td></tr>
<tr><td colspan="2">plugin-profiling</td><td>boolean</td><td>false</td><td>Whether the /timings command is enabled.</td></tr>
<tr><td colspan="2">deprecated-verbose</td><td>true, false, default</td><td>false</td><td>Whether to always, never, or only sometimes show deprecation warnings for plugins.</td></tr>
<tr><td colspan="2">compression-threshold</td><td>integer</td><td>256</td><td>The minimum packet size to compress. -1 to disable, 0 to compress everything.</td></tr>
<tr><td colspan="2">proxy-support</td><td>boolean</td><td>false</td><td>Whether proxy (e.g. BungeeCord) support is enabled, granting access to the real IP and UUID of proxied players. Requires the proxy to be configured correctly.</tr></td>
<tr><td colspan="2">player-sample-count</td><td>integer</td><td>12</td><td>How many online players are shown in the server list.</tr></td>
<tr><td rowspan="2">graphics-compute</td><td>enable</td><td>boolean</td><td>false</td><td>Whether GPU-based computations are enabled.</td></tr><tr><td>use-any-device</td><td>boolean</td><td>false</td><td>Whether any device can be used for OpenCL computations.</td></tr>
<tr><td rowspan="2">region-file</td><td>cache-size</td><td>integer</td><td>256</td><td>The region file cache size, in MB.</td></tr><tr><td>compression</td><td>boolean</td><td>true</td><td>Whether region files should be compressed.</td></tr>
<tr><td colspan="2">profile-lookup-timeout</td><td>integer</td><td>12</td><td>Timeout for Mojang profile lookups, in seconds.</td></tr>
<tr><td colspan="2">library-checksum-validation</td><td>boolean</td><td>true</td><td>Whether downloaded libraries should be validated using their checksum.</td></tr>
<tr><td colspan="2">library-repository-url</td><td>string</td><td>https://repo.glowstone.net/service/local/repositories/central/content/</td><td>The repository URL to download libraries from.</td></tr>
<tr><td colspan="2">library-download-attempts</td><td>integer</td><td>2</td><td>The maximum amount of attempts to download each library.</td></tr>
<tr><td colspan="2">suggest-player-name-when-null-tab-completions</td><td>boolean</td><td>true</td><td>Checks if player names should be suggested when a command returns null as their tab completion result.</td></tr>
</table>

## extras
Extra services which Glowstone can optionally provide.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>query-enabled</td><td>boolean</td><td>false</td><td>Whether the <a href="http://wiki.vg/Query">query</a> server is enabled.</td></tr>
<tr><td>query-port</td><td>integer</td><td>25614</td><td>The port the query server runs on.</td></tr>
<tr><td>query-plugins</td><td>boolean</td><td>true</td><td>Whether the query response includes plugin info.</td></tr>
<tr><td>rcon-enabled</td><td>boolean</td><td>false</td><td>Whether the <a href="http://wiki.vg/Rcon">rcon</a> server is enabled.</td></tr>
<tr><td>rcon-password</td><td>string</td><td>glowstone</td><td>The rcon password.</td></tr>
<tr><td>rcon-port</td><td>integer</td><td>25575</td><td>The port the rcon server runs on.</td></tr>
<tr><td>rcon-colors</td><td>boolean</td><td>true</td><td>Whether the server should send color-codes to the rcon client.</td></tr>
</table>

## creatures
Used to control mob spawn limits. Currently not implemented.

## database
Used to control the database engine used by some plugins. Glowstone now includes MySQL/SQLite by default.

## libraries
The `libraries` section is a list of objects representing information about libraries to download on server startup. Libraries are downloaded from a Maven repository defined in the `advanced.library-repository-url` setting. Each file is downloaded from the location defined using the format: `{library-repository-url}/{group-id}/{artifact-id}/{version}.jar`

Each element of the list is defined using this format:

<table>
<tr><th colspan="2">Key</th><th>Type</th><th>Description</th></tr>
<tr><td colspan="2">group-id</td><td>string</td><td>The group ID of the library.</td></tr>
<tr><td colspan="2">artifact-id</td><td>string</td><td>The artifact ID of the library.</td></tr>
<tr><td colspan="2">version</td><td>string</td><td>The version of the library.</td></tr>
<tr><td rowspan="2">checksum (optional)</td><td>type</td><td>string (sha1 or md5)</td><td>The checksum algorithm of the checksum. Only SHA-1 and MD5 are supported.</td></tr>
<tr><td>value</td><td>string</td><td>The checksum of the library.</td></tr>
</table>

# worlds.yml
This is used to customize the terrain generation and other world specific settings that don't belong in the main configuration file.