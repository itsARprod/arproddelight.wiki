## Lactose Intolerance
<img width="180" height="180" alt="effect icon" src="https://github.com/user-attachments/assets/ea7c4e66-d01b-41bf-b7e8-624b2f712050" />

**In-game description:** _"Prevents Milk and simmilar items from clearing effects, removed on sleep"_

### Effect
Prevents Milk and simmilar items from clearing all entity effects. When a player sleeps, the effect is removed.

### Sources
* Drinking too much Coffee

## Refreshing
<img width="180" height="180" alt="image" src="https://github.com/user-attachments/assets/6e703a8d-9634-4bb1-a34d-8686810a2565" />

**In-game description:** _"Slowly removes harmful effects and grants saturation"_

### Effect
Every $x$, the effect clears **one** other negative effect from the entity, restoring $y$ saturation points.
The formula for $x$ and $y$ with effect level $l$ is as follows:

$x = \frac{5s}{l + 1}$

$y = 2 + l$

| Effect Level | Interval (𝑥) | Saturation (𝑦) |
|---|---|---|
| 0 | 100t = 5s | 2 |
| 1 | 50t = 2.5s | 3 |
| 2 | 25t = 1.25s | 4 |
| ... |  |  |

### Sources
| Item | Duration | Level |
|---|---|---|
| Chewing Gum | 03:00 | 0 |
| Bird's Milk | 00:15 | 0 |
| Mint Chocolate | 01:15 | 0 |
| Banana Milkshake | 00:30 | 0 |