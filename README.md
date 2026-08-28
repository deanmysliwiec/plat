# Plat

A VLSM subnet planner that runs in your browser.

Live at [deanmys.com/plat](https://deanmys.com/plat/)

## What it does

Most subnet calculators work backwards from what you want. You give them a block,
they split it, and you check whether the pieces are big enough. Plat goes the other
direction. You list the segments you need with a host count for each, and it works
out the allocation for you.

Give it a supernet like `10.20.0.0/16` and a list of parcels:

| Parcel | VLAN | Hosts |
|---|---|---|
| Corp data | 10 | 500 |
| Wireless guest | 20 | 1000 |
| Voice | 30 | 250 |
| Servers | 40 | 60 |
| WAN transit | 900 | 2 |

You get back the network address, mask, gateway, static blocks, DHCP pool, and how
many addresses each block wastes. Blocks are placed largest first on proper power of
two boundaries, so nothing overlaps and nothing lands off alignment.

## Features

**Allocation**

- Sizes each subnet from a required host count and places it on an aligned boundary
- Growth headroom, so you can size for 25% or 50% more hosts than you need today
- Pin a subnet to a fixed range when an existing network cannot move
- Optional /31 sizing for point to point links
- Free space reported as real CIDR blocks, not just a total address count
- Visual map of the whole address space

**Build sheet detail**

- VLAN IDs per subnet, with duplicate and out of range checking
- Gateway assignment, either first or last usable address
- Static (low) and Static (high) blocks either side of the DHCP pool, so every
  address in the subnet is accounted for
- Per parcel switch for subnets that should not get a pool at all

**Multi site**

- A plan holds as many sites as you need, each with its own supernet and settings
- Warns when two sites overlap, since that cannot be routed between
- Export one site or the whole plan

**Warnings**

Plat flags supernets that are likely to cause trouble later:

- Outside the RFC1918 private ranges
- Overlapping `192.168.0.0/24` or `192.168.1.0/24`, the default LAN on most home
  routers, which collides with remote users on VPN
- Overlapping Docker's default bridge at `172.17.0.0/16`
- Overlapping link local space
- Overlapping another site in the same plan

**Output**

- PDF with client, site, reference and notes in the header
- CSV with every field including both the raw host count and what it sized for
- Markdown table to the clipboard
- Save and reopen plans as JSON, or drag one onto the page

**Other**

- Light and dark themes
- No build step, no dependencies, one HTML file

## Privacy

Everything happens in your browser. There is no backend and no API call. Nothing you
type gets sent anywhere, which matters if you are planning addressing for a client.

## Running it yourself

Download `index.html` and open it. That is the whole install.

To host it, copy these to any static web server:

```
/plat/index.html
/plat/site.webmanifest
/plat/icons/
```

`robots.txt` and `sitemap.xml` (modify before implementing) belong at your domain root, not in the tool folder. If
you already have either file, merge rather than replace.

If you put the tool somewhere other than `/plat/`, update the canonical link, the Open
Graph URLs and the JSON-LD block near the top of `index.html` so they point at the
right address. A canonical pointing at the wrong URL is worse than none at all.

The only external request the page makes is to Google Fonts. If you would rather it
made none, download the IBM Plex Mono and Manrope woff2 files, put them in the folder,
and swap the `<link>` for a local `@font-face` block.

## Plan files

Save plan writes a JSON file with the company name, every site, every parcel, the
document details and all settings. Open plan reads one back, and you can drag a plan
file anywhere onto the page.

Nothing is stored in the browser and nothing is stored on a server. The file is the
save, so keep it wherever you keep the rest of the client's documentation. It is plain
readable JSON, so you can diff two revisions in a text editor.

Plan files are treated as untrusted input on the way in. Every field is coerced to the
expected type, stripped of control characters and length capped before it touches the
app. If you extend the format, keep that going.

## Notes on the code

Three things worth knowing before you change anything.

**No bitwise operators in the address math.** JavaScript coerces operands to signed 32
bit integers for `&`, `|` and `<<`, which quietly breaks every address at or above
128.0.0.0. Plat uses multiplication and division by powers of 256 instead. If you add
features, keep doing that.

**The allocator is a first fit.** Pinned subnets get placed first, then everything else
is sorted by block size descending and dropped into the lowest aligned gap that fits.

**Printing never touches the live page.** Everything printable is rendered into a hidden
container that carries its own `data-theme="light"`, so a dark screen stays dark while
the PDF comes out on white. Colours that JavaScript bakes in, like the SVG fills, use a
`forceTheme` flag set only while that container is being built.

## Known gaps

- No IPv6. It would need a different model, since every LAN is a /64 regardless of host
  count and the sizing question does not exist
- No config generation for switches or DHCP servers yet
- One flat level of subnets, no carving a parcel into children

## Contributing

Issues and pull requests are welcome. It is a single file, so there is not much to set
up. Open it in a browser and start editing.

## License

MIT. Use it, change it, ship it in something else, whatever you like.

It comes with no warranty of any kind. If you plan a network with it and something goes
wrong, that is on you, not on me. Check the output before you configure anything.

## Author

Built by Dean Mysliwiec, a network and systems engineer who got tired of planning
subnets in a spreadsheet that could not catch a misaligned block or a duplicate VLAN.

[deanmys.com](https://deanmys.com/)
