# CDN

images for RepublicaSRV, served at `https://republicamc.github.io/CDN/`

- `item/<material>.png`: 256×256 item renders (eg. `item/diamond_pickaxe.png`)
- `item/<material>/<0-13>.png`: damageable items with a durability bar, numbered by bar length (`Math.round(13 - damage * 13f / maxDamage)`)
- `advancement/<key>.png`: 104×104 advancement icons, frame + item (eg. `advancement/story/mine_diamond.png`)
- `frame/<task|goal|challenge>.png`: 26×26 obtained frame sprites

renders are from [Owen1212055/mc-assets](https://github.com/Owen1212055/mc-assets), thanks!
