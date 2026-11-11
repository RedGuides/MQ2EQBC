---
tags:
  - datatype
---
# `EQBC`

<!--dt-desc-start-->
Members of this datatype relate to MQ2EQBC settings and generic information and can be accessed via the ${EQBC} TLO.
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | bool Connected
Client connection status
///

/// member | string Server
Returns hostname/ip of the connected server
///

/// member | string Port
Returns port of the connected server
///

/// member | string ToonName
Character name as seen by EQBC (may reflect YouPlayer)
///

/// member | bool Setting[option]
On/Off status of specified option (/bccmd set for list)
///

/// member | string Names
List of connected characters
///

/// member | bool GotNames
Indicates whether your client has received the name list from the server
///

<!--dt-members-end-->

## Examples
<!--dt-examples-start-->
- `/echo ${EQBC.Names}` returns "gSe7eN eqmule plure sym1 redbot Warl0ck45"
- `/echo ${EQBC.Port}` returns "2112"
<!--dt-examples-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[string]: ../macroquest/reference/data-types/datatype-string.md
<!--dt-linkrefs-end-->
