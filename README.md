# Plat

A VLSM subnet planner that runs in your browser.

One HTML file. No build step, no dependencies, no backend.

## What it does

Most subnet calculators work backwards from what you want. You give them a block, they
split it, and you check whether the pieces are big enough. Plat goes the other
direction. You list the segments you need with a host count for each, and it works out
the allocation.

Give it a supernet and a list of parcels:

| Parcel | VLAN | Hosts |
|---|---|---|
| Corp data | 10 | 500 |
| Voice | 20 | 250 |
| Wireless corp | 30 | 400 |
| Wireless guest | 31 | 250 |
| Servers | 40 | 60 |
| WAN transit | 900 | 2 |

You get back the network address, mask, gateway, static blocks, DHCP pool and how many
addresses each block wastes. Everything is placed largest first on proper power of two
boundaries, so nothing overlaps and nothing lands off alignment.

## Allocation

- Sizes each subnet from a required host count and places it on an aligned boundary
- Growth headroom, so you can size for 15, 25, 50 or 100 percent more hosts than you
  need today. The table shows the raw request and what it actually sized for, because
  subnet sizes are powers of two and small growth percentages often change nothing
- Pin a subnet to a fixed range when an existing network cannot move
- Optional /31 sizing for point to point links
- Free space reported as real CIDR blocks, not just a total address count
- Visual map of the whole address space, drawn to scale

## Build sheet detail

Every address in a subnet is accounted for. Left to right you get:

- **Static (low)** for the gateway, switches, APs and anything else with a fixed
  address today
- **DHCP pool** in the middle
- **Static (high)** kept empty for fixed addresses you add later

Both static blocks sit outside the pool. You set the two counts once per site. On small
subnets they shrink automatically, because a fixed 9 low and 5 high would claim all 14
usable addresses on a /28 and leave no pool at all. Rows where that happened are marked
ADJ.

Alongside that:

- VLAN IDs per subnet, with duplicate and out of range checking
- Gateway assignment, either the first or last usable address, or none
- A per parcel switch for subnets that should not get a pool. Those show the whole
  usable range as static instead, which is also what /30 and /31 links get
- A notes field per parcel that carries into the table, the PDF, the CSV and the
  generated config

## Warnings

Plat flags supernets that cause trouble later:

- Outside the RFC1918 private ranges
- Overlapping `192.168.0.0/24` or `192.168.1.0/24`, the default LAN on most home
  routers, which collides with remote users on VPN
- Overlapping Docker's default bridge at `172.17.0.0/16`
- Overlapping link local space
- Overlapping another site in the same plan, which cannot be routed between

## Multi site

A plan holds as many sites as you need, each with its own supernet, VLANs and settings.
Tabs across the top switch between them, and arrow keys work.

- **Templates** for a small office, a standard site, a head office with two branches, a
  heavily segmented network, or an empty plan. Site blocks are sized to roughly twice
  current need, landing around 40 to 60 percent used. That leaves room for the VLANs
  nobody has asked for yet without burning a /16 on one office. The multi site template
  carves three sites from one contiguous parent so the estate summarises as a single
  route
- **Duplicate site** clones every parcel and moves the copy to the next free block of
  the same size, so the copy does not immediately trip the overlap warning
- Adding a site picks the next free block at the current site's prefix length, for the
  same reason

## Config generation

Turns the allocation into a starting config. Pick a platform and a scope, set DNS
servers and a domain, and the output previews in the dialog before you copy or
download it.

- **Cisco IOS**: VLAN definitions, SVIs with descriptions, `ip dhcp excluded-address`
  lines for both static blocks, and `ip dhcp pool` stanzas
- **FortiGate**: `config system interface` VLAN subinterfaces under a parent you
  choose, and `config system dhcp server` with IP ranges. Interface names are
  lowercased and cut to 15 characters, which is the FortiOS limit, so check for
  collisions if two parcels have similar names
- **Windows DHCP**: `netsh` scope creation with the pool as the only IP range, so no
  exclusion ranges are needed, plus options 3, 6 and 15

Every file opens with a comment saying to review it first. Do that. It is a starting
point, not a finished config.

## Autosave

Work is written to this browser's local storage about half a second after you stop
typing, and picked back up on the next visit. It survives a reload, a crash or a closed
tab. The pill next to the company field shows the state: Saving while a write is
pending, Saved once it lands, Autosave off if the browser refuses storage.

It is a safety net, not a backup. It is per browser and per site, it does not follow
you to another machine, and private browsing modes may refuse it. Save a plan file for
anything you care about keeping.

## Undo and clearing

Removing a site asks first and tells you how many parcels go with it. Everything
destructive is also undoable for a few seconds through a button in the toast:

- Removing a site
- Removing a parcel
- Clearing parcels
- Clearing everything
- Loading a template

**Clear everything** wipes the sites, the parcels, the document details and the
autosaved copy in the browser. It asks you to type CLEAR first, and it is still
undoable straight afterwards.

Undo is one level deep on purpose. It exists to catch a misclick, not to be an edit
history.

## Plan files

Save plan writes a JSON file with the company name, every site, every parcel, the
document details and all settings. Open plan reads one back, and you can drag a plan
file anywhere onto the page.

The file is the real save. Keep it wherever you keep the rest of the client's
documentation. It is plain readable JSON, so you can diff two revisions in a text
editor to see what changed between rounds.

Plan files are treated as untrusted input on the way in. Every field is coerced to the
expected type, stripped of control characters and length capped before it touches the
app. If you extend the format, keep that going.

## Output

- **PDF** with client, site, reference and notes in the header. One site or every site,
  each on its own page. The PDF always renders on white even if you are working in dark
  mode
- **CSV** with every field, including both the raw host count and what it sized for. An
  all sites export adds a Site column so it pivots properly
- **Markdown** table to the clipboard

## Privacy

Everything happens in your browser. There is no backend and no API call. Nothing you
type gets sent anywhere, which matters if you are planning addressing for a client. The
only external request the page makes at all is to Google Fonts.

## Running it yourself

Download `index.html` and open it. That is the whole install.

To host it, copy these to any static web server:

```
/plat/index.html
/plat/site.webmanifest
/plat/icons/
```

`robots.txt` and `sitemap.xml` belong at your domain root, not in the tool folder, and
both contain `example.com` placeholders to replace. If you already have either file,
merge rather than replace.

`index.html` deliberately contains no absolute URLs, so a fork works anywhere without
editing. The tradeoff is the social preview card: crawlers do not resolve relative
image paths, so if you want a link to Plat to show a preview image, add a canonical
link and absolute Open Graph URLs for your own domain. There is a commented block near
the top of `index.html` showing exactly what to add.

If you would rather the page made no external request at all, download the IBM Plex
Mono and Manrope woff2 files, put them in the folder, and swap the `<link>` for a local
`@font-face` block.

## Accessibility

Site tabs are a real tablist: arrow keys move between them, Home and End jump to the
ends, Enter and Space select, Delete removes. Every dialog traps Tab so focus cannot
wander behind the overlay, and returns focus where it came from on close. Focus
outlines are visible throughout.

## Notes on the code

Four things worth knowing before you change anything.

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

**Undo snapshots run through the same serialiser as plan files.** Anything that survives
a save survives an undo, so a new field only has to be added in one place.

## Known gaps

- No IPv6. It would need a different model, since every LAN is a /64 regardless of host
  count and the sizing question does not exist
- One flat level of subnets. You cannot carve a parcel into children
- Undo is a single step, not a stack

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
