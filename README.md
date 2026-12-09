# Valley Line

A low-poly railway game in [Three.js](https://threejs.org/). Seven towns, one railway: keep at least five of them alive until day 15.

**Play:** https://jtwebguy.github.io/valley-line-train/

## How it plays
- Each town makes one good (grain, coal, timber or fish) and needs two others. Either need keeps it going, so losing one supplier isn't fatal; getting both within a day makes the town thrive and drain at half speed.
- Lay a point-to-point line through the towns' rings. Each end gets a turning loop, so trains run out and back forever.
- Trains load goods that a town on the line needs and drop off what each town needs, automatically, as they pass.
- A town's supply meter drains every day; at empty it is abandoned.
- Deliveries earn 100 coins. Track costs 4 coins a metre, bridges 12, tunnels 20 (refunded when removed). Extra trains cost 1,600, up to 4.
- **Maintenance:** each morning you pay upkeep (60 coins per train plus a share of your track's cost). Trains and rails wear out at random: a Repair popup appears over the train or the stretch of track. Ignore it and a train breaks down, or the line closes there until you pay a bigger repair bill.
- Track over water or dips becomes a bridge; through tall hills, a tunnel with stone portals.

Single file (`index.html`), no build step.
