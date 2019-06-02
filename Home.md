Welcome to the fisheyeStitcher wiki!

---

This post explains the process to create `binary_mask` in `v1.1`

First, a ring_mask is created:
![ring_mask](https://github.com/drNoob13/fisheyeStitcher/blob/master/misc/ring_mask.jpg)

Then it is unwarped:
![unwarped_ring_mask](https://github.com/drNoob13/fisheyeStitcher/blob/master/misc/ring_mask_unwarp_annotate.jpg)

To create the binary mask, the position of the first column and first row that a Vec3b(0,0,0) appears are recorded and used accordingly. A potentially better method is to create the binary masked by a graphcut-based seam finder (not implemented in this repo).
![binary_mask](https://github.com/drNoob13/fisheyeStitcher/blob/master/misc/mask.jpg)

Hope this is helpful.
