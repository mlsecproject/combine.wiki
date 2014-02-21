## Concept

**Combine** (emphasis on the first syllable, as in a [combine harvester](http://en.wikipedia.org/wiki/Combine_harvester)) is a tool to collect and process threat data from various feeds before outputting it in a form usable by SIEM or other analysis tools.

## Processes

1. **Reaper** gathers the threat data directly from feeds or other data sources.
2. **Thresher** normalizes it into a simplistic data model.
3. **Winnower** optionally performs basic validation on the data, such as removing RFC 1918 addresses and the like.
4. **Baler** uses output plugins to transform the data from the normalized model into various output forms. This should likely include CybOX, CSV, JSON, and [CIM](http://docs.splunk.com/Documentation/CIM/3.0.1/User/HowtouseCIM).