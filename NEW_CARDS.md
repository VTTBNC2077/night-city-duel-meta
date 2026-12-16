# New cards not in the engine

Found by the daily meta scan on 2026-12-17 from the official card database (cyberpunktcg.com/cards, served by api.netdeck.gg/api/cards/cyberpunk, 160 cards total). Names compared against the RAW block in night-city-duel-app/src/engine/cards.ts. Effects still need coding with Nik.

## Edgerunners: Burn Bright previews (6)

All are marked not yet legal in standard or sealed.

### Rebecca: Guns and Giggles
- Set: Edgerunners: Burn Bright #017 (Rare)
- Type: Unit | Colour: Red | Cost: 3 | Power: 4 | RAM: 2 | Sell tag: no
- Tags: Maine's Crew, Merc
- Legality: standard not-legal, sealed not-legal
- Rules text:
  > [CHROME 2] When this Unit wins a fight, you may discard a MAINE'S CREW or WEAPON card to ready this Unit.
- Draft RAW line: `017 Rebecca: Guns and Giggles|Unit|Red|3|4|RAM2|-|[CHROME 2] When this Unit wins a fight, you may discard a MAINE'S CREW or WEAPON card to ready this Unit.`

### Zhuo: Maine's Answer
- Set: Edgerunners: Burn Bright #028 (Uncommon)
- Type: Gear | Colour: Red | Cost: 4 | Power: 2 | RAM: 4 | Sell tag: yes
- Tags: Kang Tao, Weapon
- Legality: standard not-legal, sealed not-legal
- Rules text:
  > (Equip to a friendly Unit or face-up Legend.)
  > [CHROME 2] When you play "ZHUO: MAINE'S ANSWER" to this Unit or Legend, this Unit may attack ready Units the first time it attacks this turn.
- Draft RAW line: `028 Zhuo: Maine's Answer|Gear|Red|4|2|RAM4|sell|(Equip to a friendly Unit or face-up Legend.) [CHROME 2] When you play "ZHUO: MAINE'S ANSWER" to this Unit or Legend, this Unit may attack ready Units the first time it attacks this turn.`

### Gloria Martinez: On the Clock
- Set: Edgerunners: Burn Bright #043 (Uncommon)
- Type: Unit | Colour: Yellow | Cost: 2 | Power: 0 | RAM: 2 | Sell tag: no
- Tags: Medtech
- Legality: standard not-legal, sealed not-legal
- Rules text:
  > When you reveal a Gear to sell it, give another friendly Unit +2 power this turn.
  > {Defeated} Give another Unit with cost 3 or less {Adrenaline} this turn. (A Unit with Adrenaline can attack the turn it's played.)
- Draft RAW line: `043 Gloria Martinez: On the Clock|Unit|Yellow|2|0|RAM2|-|When you reveal a Gear to sell it, give another friendly Unit +2 power this turn. {Defeated} Give another Unit with cost 3 or less {Adrenaline} this turn. (A Unit with Adrenaline can attack the turn it's played.)`

### Wired Reaver
- Set: Edgerunners: Burn Bright #057 (Common)
- Type: Unit | Colour: Yellow | Cost: 4 | Power: 5 | RAM: 3 | Sell tag: no
- Tags: Ganger, Maelstrom
- Legality: standard not-legal, sealed not-legal
- Rules text:
  > {Spend} [BREACH] If you do, a Rival discards 1. If the card's cost equals the value of a friendly Gig, that Rival discards 1 more. (This Unit steals a Gig with value equal to its power.)
- Draft RAW line: `057 Wired Reaver|Unit|Yellow|4|5|RAM3|-|{Spend} [BREACH] If you do, a Rival discards 1. If the card's cost equals the value of a friendly Gig, that Rival discards 1 more. (This Unit steals a Gig with value equal to its power.)`

### Dorio Gunnarsdóttir: Cold Steel
- Set: Edgerunners: Burn Bright #083 (Rare)
- Type: Unit | Colour: Green | Cost: 5 | Power: 5 | RAM: 2 | Sell tag: no
- Tags: Maine's Crew, Merc
- Legality: standard not-legal, sealed not-legal
- Rules text:
  > {Play} If a Rival controls at least 2 more Gigs than you, defeat a spent rival Unit with power equal to a rival Gig.
  > {Blocker}
- Draft RAW line: `083 Dorio Gunnarsdóttir: Cold Steel|Unit|Green|5|5|RAM2|-|{Play} If a Rival controls at least 2 more Gigs than you, defeat a spent rival Unit with power equal to a rival Gig. {Blocker}`

### Lucyna Kushinada: Arasaka Prodigy
- Set: Edgerunners: Burn Bright #126 (Common)
- Type: Unit | Colour: Blue | Cost: 2 | Power: 1 | RAM: 1 | Sell tag: no
- Tags: Arasaka, Netrunner
- Legality: standard not-legal, sealed not-legal
- Rules text:
  > This Unit can't attack.
  > {Spend} [BREACH] If you do, draw 1. Then, discard 1. (This Unit steals a Gig with value equal to its power.)
- Draft RAW line: `126 Lucyna Kushinada: Arasaka Prodigy|Unit|Blue|2|1|RAM1|-|This Unit can't attack. {Spend} [BREACH] If you do, draw 1. Then, discard 1. (This Unit steals a Gig with value equal to its power.)`

## Promos not in the engine (4)

These are older Set 1 / Edgerunner Open promos. Some are standard legal. Cards with no rules text have incomplete official data.

### Rebecca: Having a Moment
- Set: Set 1 Promos #007 (Nova Rare)
- Type: Legend | Colour: Red | Cost: - | Power: - | RAM: - | Sell tag: no
- Tags: none listed
- Legality: standard not-legal, sealed legal
- Rules text:
  > (not published in the official database yet)
- Draft RAW line: `007 Rebecca: Having a Moment|Legend|Red|-|-|-|-|`

### Guts: Rebecca's Carnage
- Set: Edgerunner Open S 1 #055 (Nova Rare)
- Type: Gear | Colour: Red | Cost: 2 | Power: 2 | RAM: - | Sell tag: yes
- Tags: none listed
- Legality: standard legal, sealed legal
- Rules text:
  > (not published in the official database yet)
- Draft RAW line: `055 Guts: Rebecca's Carnage|Gear|Red|2|2|-|sell|`

### David Martinez: Built Different
- Set: Set 1 Promos #003 (Nova Rare)
- Type: Legend | Colour: Blue | Cost: - | Power: - | RAM: - | Sell tag: no
- Tags: none listed
- Legality: standard legal, sealed legal
- Rules text:
  > (not published in the official database yet)
- Draft RAW line: `003 David Martinez: Built Different|Legend|Blue|-|-|-|-|`

### Lucyna Kushinada: Fresh Beginnings
- Set: Set 1 Promos #004a (Nova Rare)
- Type: Legend | Colour: Blue | Cost: - | Power: - | RAM: 2 | Sell tag: yes
- Tags: Maine's Crew, Merc, Netrunner
- Legality: standard legal, sealed legal
- Rules text:
  > {Call}: Draw 1. If you control 2 or more min Gigs, draw 2 instead.
- Draft RAW line: `004a Lucyna Kushinada: Fresh Beginnings|Legend|Blue|-|-|RAM2|sell|{Call}: Draw 1. If you control 2 or more min Gigs, draw 2 instead.`
