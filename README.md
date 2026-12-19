# OpenCelliD cell towers, split by MCC

Each file in the [latest release](../../releases/latest) holds the cell towers of one
Mobile Country Code (MCC), gzipped: `<MCC>.csv.gz` (for example `404.csv.gz`).

- Format: OpenCelliD's CSV, header row included:
  `radio,mcc,net,area,cell,unit,lon,lat,range,samples,changeable,created,updated,averageSignal`
- Direct link to the newest copy of a pack:
  `https://github.com/devvratkalia/opencellid-mcc-packs/releases/latest/download/<MCC>.csv.gz`
- Some countries use more than one MCC (for example India 404/405/406, United States 310–316).

## Source and licence

The data is from **OpenCelliD** (https://opencellid.org), © OpenCelliD contributors,
licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**:
https://creativecommons.org/licenses/by-sa/4.0/

The only change from the original world file is splitting it into one file per MCC and
compressing each with gzip. These packs are shared under the same licence.
