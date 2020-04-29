## Parsing VLS-128 Dual Packets in VeloView

The dual return mode packet structure has 8 columns of firing data followed by 4 columns of zeroes. Each pair of columns represents 32 pairs of returns, where the last and strongest return are provided. If the last is also the strongest, then the second-strongest return is given. If only one return was detected, the two resulting returns will be the same.

I sorted the greenway dual mode data by comparing distance and intensity/reflectivity of the left and right returns. On average, 53 out of 128 return pairs had `distLeft > distRight` and `intenLeft < intenRight`. This corresponds with the left return being the last, and the right return being the strongest. About 44 out of 128 pairs had equal distances and intensities, which means that either only one return was detected, or that both returns had zero distance and intensity (of these ~44 returns, 99.96% of them were nonzero). All other combinations were represented, but less frequently.

On average, 46 out of 128 left returns had zero distance but nonzero intensity, and 77 out of 128 returns had nonzero distance and intensity. For right returns, on average 106 of them had zero distance but nonzero intensity. Almost none of the returns had both zero distance and zero intensity.

