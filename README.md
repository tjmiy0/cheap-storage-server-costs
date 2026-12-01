# Cheap Storage Server: $5/TB, $280/Month or $79 per Drive — Which Saves Money, and What Do the Hidden Fees Add to Year One? (Full Price Table)

FranTech sells a terabyte of block storage for $5.00 a month. OMC Cloud's cheapest single-tenant storage server costs $280 a month for 4TB. GigeNET prices a 14TB enterprise drive at $79 a month on top of the machine it sits in. Three products, three very different bills, all answering the same search.

This article works out the cost per usable terabyte for each approach, adds the charges that never appear in the headline price (OVHcloud's installation fee equals a full month's rent), and shows where bandwidth stops matching capacity. If you just want the answer for your own case, the block below is it.

> **Quick pick**
> - **Backups, Nextcloud, a media library or a seedbox mirror under about 2TB:** a 1TB slab is $5.00/month, but it only works attached to a KVM slice, and the cheapest slice is $3.00/month. Budget roughly $8/month for the first terabyte. 👉 [See current block storage slab pricing](https://my.frantech.ca/aff.php?aff=7343)
> - **4TB or more that has to be yours alone, with a compliance paper trail:** a single-tenant server starting at $280/month, or OVHcloud's Advance-STOR line from $313/month plus a $313 install fee.
> - **A rack you plan to replicate yourself:** per-drive pricing around $79 per 14TB drive works out cheaper only after you accept that three-way replication cuts usable space to about a third.

## What $5 a terabyte buys at FranTech

FranTech sells storage as detached volumes called Block Storage Slabs, priced in 256GB chunks at $1.25 a month. That works out to a flat $5.00 per terabyte at every size, which is the lowest published per-TB number in this comparison.

| Slab size | Monthly | Per TB | Notes | Order |
| --- | --- | --- | --- | --- |
| 256GB | $1.25 | $5.00 | Entry chunk size | [Order a 256GB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 512GB | $2.50 | $5.00 | Two chunks | [Order a 512GB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 1TB | $5.00 | $5.00 | The size FranTech quotes directly | [Order a 1TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 2TB | $10.00 | $5.00 | Eight chunks | [Order a 2TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 5TB | $25.00 | $5.00 | Twenty chunks | [Order a 5TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 10TB | $50.00 | $5.00 | Maximum size for one slab | [Order a 10TB slab](https://my.frantech.ca/aff.php?aff=7343) |

The order form sells slabs in 256GB chunks at $1.25 each; 1TB and 10TB are the two sizes FranTech quotes as fixed points. Anything in between is a multiple of the chunk price.

A few limits matter more than the price:

- **A slab cannot be rented on its own.** It needs an accompanying KVM Dedicated Server Slice in the same facility. Buy a slab and nothing else, and you have a volume with no machine to mount it on.
- **Eight slabs per slice, 10TB per slab.** That caps a single machine at 80TB of attached block storage, in theory. In practice you would run into the slice's own limits well before that.
- **Downgrades are not possible.** Shrinking a slab means ordering a new one and moving the data yourself. Order small if you are unsure, then upgrade.
- **Migration is hot.** Slabs can be detached and reattached to another slice in the same facility through the Stallion control panel, without a reboot. That is a real advantage over local disk when you outgrow a slice.

The performance story on the slab page is an InfiniBand RDMA storage fabric with NVMe read and write cache layers, plus 40Gbit+ throughput. Nothing on that page states how many copies of your data exist. Treat a slab as one volume: keep a second copy somewhere else, or ask support what protection it carries, before it becomes the only place your archives live.

## The slice you have to rent first

FranTech's Las Vegas order form lists eleven AMD Ryzen KVM slices, each with one IPv4, a /48 IPv6 block and a 1000Mbit unmetered port. The cheapest is $3.00 a month with 512MB of RAM and 10GB of NVMe, which is enough to mount a slab and run rsync or restic. It is not enough to run Plex.

| Plan | RAM | CPU | NVMe | Monthly | Order |
| --- | --- | --- | --- | --- | --- |
| LV RYZEN KVM 512MB | 512MB | 1 core | 10GB | $3.00 | [Start with the 512MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 1GB | 1GB | 1 core | 20GB | $5.00 | [Order the 1GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 2GB | 2GB | 1 core | 40GB | $10.00 | [Order the 2GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 4GB | 4GB | 1 core | 80GB | $20.00 | [Order the 4GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 8GB | 8GB | 2 cores | 160GB | $38.00 | [Order the 8GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 12GB | 12GB | 3 cores | 240GB | $56.00 | [Order the 12GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 16GB | 16GB | 4 cores | 320GB | $75.00 | [Order the 16GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 20GB | 20GB | 5 cores | 400GB | $95.00 | [Order the 20GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 24GB | 24GB | 6 cores | 480GB | $115.00 | [Order the 24GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 28GB | 28GB | 7 cores | 560GB | $130.00 | [Order the 28GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 32GB | 32GB | 8 cores | 640GB | $145.00 | [Order the 32GB slice](https://my.frantech.ca/aff.php?aff=7343) |

These are "starting from" prices on the Las Vegas form. FranTech's front page advertises virtual servers from $2.00 a month, which does not match the $3.00 entry on the cart, so the two figures likely come from different locations or configurations. Confirm the number on the configuration page before you pay.

The arithmetic that matters: one slice at $3.00 plus one 1TB slab at $5.00 gives you a terabyte for $8.00 a month, or $8 per TB including the compute. Fill the eight-slab limit with 8TB and you are at $43 a month, about $5.38 per TB. That is roughly half what RamNode charges for a 1TB storage VPS at $17 a month, and a fraction of a dedicated box. 👉 [Open the order form to price a slice plus storage](https://my.frantech.ca/aff.php?aff=7343)

## Cost per terabyte across the market

The table below uses each provider's own published figures. "Raw" means the capacity before replication is applied; where a provider does not state redundancy, the usable number is unknown.

| Provider | What you get | Entry price | Per raw TB | Per usable TB |
| --- | --- | --- | --- | --- |
| FranTech | Block storage slab attached to a slice | $5.00/mo + $3.00/mo slice | $5.00 | Single volume, redundancy not stated |
| RamNode | Storage VPS, 160GB to 4TB | $4/mo to $64/mo | $25 down to $16 | Same as raw, one disk per VPS |
| OMC Cloud | Single-tenant server, 4TB to 24TB | $280/mo to $490/mo | $70 down to $20.42 | Raw, RAID policy not stated |
| GigeNET | Per-drive add-on to a dedicated server | $79 per 14TB drive | $5.64 | About $16.90 after three-way replication |
| OVHcloud | Advance-STOR 2024, 44TB and up | $313/mo + $313 install | About $7.11 at 44TB | Raw |

Two patterns are worth pulling out.

**Per-TB prices fall as capacity rises, on every product.** RamNode's 160GB plan is the worst value in its own lineup at $25 per TB; the 4TB plan is $16. OMC goes from $70 per TB for 4TB down to $20.42 for 24TB. The entry tier is always the expensive tier per gigabyte, which is the argument for buying only slightly more than you need rather than starting at the bottom and upgrading monthly.

**The cheapest raw TB is not the cheapest usable TB.** GigeNET's $5.64 per raw TB looks unbeatable until you apply Ceph's default three-way replication, which leaves about a third of the raw capacity usable. That puts it at roughly $16.90 per usable TB, essentially the same as RamNode's large VPS tiers at $16 to $17. Scaling raw capacity with big drives does not automatically beat a plain VPS on price; it beats it on control, on IOPS, and on the ability to run your own filesystem.

FranTech's $5.00 per TB sits below both, and the reason is structural: a slab is one volume on somebody else's fabric, not a replica set you maintain. You are not paying for two extra copies. Do not assume they exist.

## The fees that decide year one

Headline prices hide the biggest differences in this market. Three examples, all from current provider pages:

**OVHcloud charges an installation fee equal to the monthly price.** Advance-STOR 2024: from $313/month with a $313 installation fee. HGR-STOR-1 2024: from $1,729/month with a $1,729 installation fee. The high-end NVMe configuration: from $2,163/month with a $2,163 installation fee. Year one therefore costs 13 months of rent, not 12: about $4,069 on the entry model, $22,477 on the HGR-STOR-1. A second starting price of $338/month also appears on the same page for a different configuration, so read the spec sheet rather than the "from" figure.

**IONOS makes its fast port the expensive option.** The standard 1Gbit port includes unlimited outbound traffic. Upgrading to 10Gbit costs $230/month and includes only 20TB of outbound data, with excess billed at $0.0047/GB, or about $4.70 per TB. Push 100TB out of a 10Gbit server in a month and the bill is $230 plus $376 in overage, $606 for a server whose disk is the part you actually wanted. For a storage box serving files to the internet, the free 1Gbit port is usually the right call.

**Small line items add up.** IONOS charges $5/month per extra IPv4 address, Acronis backup from 6.5 cents per GB per month ($65 per TB), Plesk $5/month, and Windows Server licensing from $38/month at 4 to 8 cores up to $228/month at 48 cores. On a $30/month server, the Windows licence alone doubles the bill.

FranTech's own fine print has a similar shape: the slab price is meaningless without the slice, downgrades are impossible, and a single slab stops at 10TB.

## When the bandwidth bill outgrows the disk bill

Capacity and transfer are sold separately, and the ratios vary wildly. RamNode pairs 160GB of disk with 2TB of monthly transfer, and 4TB of disk with 150TB. OMC gives every plan 30TB on a 1Gbps port, so its 24TB server can move barely more than one full copy of its own contents per month. FranTech's slices carry a 1000Mbit unmetered port, and traffic to a slab goes through the slice it is attached to, which is the most forgiving arrangement in this group for media serving and seedbox use.

Self-hosted replication is where people get caught. GigeNET includes a 1Gbps private network between servers and charges $20/month per server for 10Gbps, and its documentation is explicit that replication traffic must ride the private network or it eats your public quota. With three nodes syncing constantly, that is not a small correction.

## When a cheap storage server is the wrong buy

- **You have less than about 100GB of backups.** A $4/month 160GB VPS covers it. So does object storage, at a lower price and with no maintenance.
- **You want to build a Ceph cluster.** Three nodes is the minimum, three-way replication leaves a third of the raw space, and Ceph degrades as disks fill. GigeNET's own worked example: three nodes with 42TB each give you roughly 42TB before headroom, so plan on 30 to 35TB of real data. Erasure coding at 4+2 keeps about two thirds and survives two lost drives, but surviving the loss of a whole node takes six nodes or more.
- **You planned to run MinIO.** The open-source edition is no longer maintained and ships as source code only. GigeNET points people at SeaweedFS, Garage or Ceph's RADOS Gateway instead. Building an S3 service on an unmaintained project is a decision you will revisit.
- **You want a NAS replacement for a small office.** A dedicated storage server gives you full root and dedicated disks, but nothing is managed for you. If nobody on staff wants to own ZFS scrubs and disk replacements, the savings are theoretical.

## Which one to order

- **Under 2TB of backups, archives, Nextcloud or a media library:** a slab plus the smallest slice. $8/month for the first terabyte, $43/month at 8TB. Check what redundancy a slab carries before it holds your only copy. 👉 [Order a slice and add block storage](https://my.frantech.ca/aff.php?aff=7343)
- **1TB to 4TB on one machine, with root and a normal filesystem:** a storage VPS in RamNode's $17 to $64 range is simpler and bundles the transfer you need. FranTech's slab route is cheaper, but you are managing the attachment.
- **4TB or more with a single-tenant requirement, or with compliance documentation:** a dedicated storage server from OMC at $280/month, or OVHcloud with ISO 27001 on the High Grade line. Add 13 months of rent to the OVHcloud figure, not 12.
- **A replicated cluster you operate:** per-drive pricing from GigeNET at $79 for 14TB, then do the replication math before you believe the $5.64 number.

Before you pay, confirm two things on the configuration page: the price for the location you selected, and the billing period. FranTech's cart shows "starting from" prices that differ from the figure on its front page, and every provider in this comparison prices by the month except where hourly billing is stated. 👉 [Check current FranTech storage pricing and availability](https://my.frantech.ca/aff.php?aff=7343)
