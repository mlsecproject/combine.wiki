## Concept

**Combine** (emphasis on the first syllable, as in a [combine harvester](http://en.wikipedia.org/wiki/Combine_harvester)) is a tool to collect and process threat data from various feeds before outputting it in a form usable by SIEM or other analysis tools.

## Processes

1. **Reaper** gathers the threat data directly from feeds or other data sources.
2. **Thresher** normalizes it into a simplistic data model.
3. **Winnower** optionally performs basic validation on the data, such as removing RFC 1918 addresses and the like.
4. **Baler** uses output plugins to transform the data from the normalized model into various output forms. This should likely include CybOX, CSV, JSON, and [CIM](http://docs.splunk.com/Documentation/CIM/3.0.1/User/HowtouseCIM).

## Flow
1. Combine forks off several Reaper processes that collectively pull URLs from a queue, grab the listed document, and place it into a new queue for processing. Multiple processes will allow Combine to pull several feeds simultaneously while blocking on network I/O.
2. Thresher processes each document into a normalized data model (**this needs to be designed as a relatively high priority**). It will require a number of plugins or maps to know how to interpret different sorts of feeds.
3. If enabled, Winnower checks each address to verify it is not [reserved](https://en.wikipedia.org/wiki/Reserved_IP_addresses). **Do we need any other validation steps here?**
4. Baler will yield data based on specific parameters (e.g. time frame or autonomous system) in a requested format. It should also provide the final pipe into the MLSec processing infrastructure.