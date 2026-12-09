# Valley Line

A low-poly railway game in [Three.js](https://threejs.org/). Seven towns, one railway: keep at least five of them alive until day 15.

**Play:** https://jtwebguy.github.io/valley-line-train/

## How it plays
- **Tutorial:** a guided first game from the start screen: read the town tags, extend the line to a new town, close the builder and start the clock.
- **Dynamic light (Auto):** each in-game day runs from dawn through a moving sun to dusk and a starry night with lit windows and headlamps. Day, Dusk and Night stay as fixed options.
- **Two maps:** the green **Valley**, and the **Desert** (sand dunes, red mesas to tunnel through, a canyon river and palm oases, adobe towns trading water, copper, dates and salt). Open the desert directly with `#desert` on the URL.
- **Three difficulty modes**, picked on the start screen:

  | | Easy | Medium | Hard |
  |---|---|---|---|
  | Starting coins | 4,000 | 3,000 | 2,500 |
  | Track per metre (ground / bridge / tunnel) | 3 / 8 / 12 | 4 / 12 / 20 | 5 / 16 / 28 |
  | Extra train | 1,000 | 1,600 | 2,200 |
  | Upkeep per train per day | 30 | 60 | 90 |
  | Repairs (train / rails / bridge or tunnel) | 50 / 40 / 75 | 100 / 75 / 150 | 150 / 110 / 225 |
  | Breakdowns | fewer | standard | more |
  | Town empties without supplies in | 6.5 days | 5 days | 4 days |

- Each town makes one good (grain, coal, timber or fish) and needs two others. Either need keeps it going, so losing one supplier isn't fatal; getting both within a day makes the town thrive and drain at half speed.
- Lay a point-to-point line through the towns' rings. Each end gets a turning loop, so trains run out and back forever.
- Trains load goods that a town on the line needs and drop off what each town needs, automatically, as they pass.
- A town's supply meter drains every day; at empty it is abandoned.
- Deliveries earn 100 coins. Track costs 4 coins a metre, bridges 12, tunnels 20 (refunded when removed). Extra trains cost 1,600, up to 4.
- **Maintenance:** each morning you pay upkeep (60 coins per train plus a share of your track's cost). Trains and rails wear out at random: a Repair popup appears over the train or the stretch of track. Ignore it and a train breaks down, or the line closes there until you pay a bigger repair bill.
- Track over water or dips becomes a bridge; through tall hills, a tunnel with stone portals.

Single file (`index.html`), no build step.
