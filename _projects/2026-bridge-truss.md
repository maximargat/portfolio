---
layout: project
title: Pedestrial Bridge Problem (ENGRD2020)
description: Statics Truss / Statically Indeterminate System Design Challenge
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/IMG_8128.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

**Project Description.**

This end-of-semester project tasked me with designing a truss for a pedestrian bridge. It must abide by the below design requirements, while supporting a 30kN uniformly distributed load across its length (equal to a 170lb per foot of bridge), and its own weight. Though the problem called for a truss, I would not have been able to use simplified truss analysis because we did have to take deformation and the weight of the truss itself into account. Aside from this, we were also tasked with using as little material as we could.

**Requirements**

| Requirement | Detail |
|------------|--------|
| Bridge Span | 12.0 m |
| Truss Height | 2.0m - 3.0m |
| Min. Factor of Safety | 2.0 |
| Max. Allowable Vertical Deflection | 25mm |
| End Support Conditions | Pin / Roller |
| Structural Configuration | Planar, Pin-Jointed Truss |

**Initial Thoughts**

I drew up a bridge with a truss of three triangles being 60 degrees from the vertical, but realized the math would be too complicated. Then, I drew up a simple bridge with a truss of all diagonal members being at 45 degrees, reaching 3.0m high, and a beam onto which the load was applied. I chose this because it would minimize the length of the top member, protecting it against buckling. 45 degrees is also as "vertical" as the height limit allowed me to go, with vertical truss members being desirable because smaller angles require higher tensions to achieve the same vertical force component (and cause unnecessary stress elsewhere). I also drew fully vertical zero-force-members to hold up the beam, which I initially removed to make the math easier. I figured that I would add them back later if I needed them (which I didn't need to do). This design worked very well for me, and I stuck with it.

**Material Choice**

For this design, I decided to use rolled-steel I beams, as those would be standardized and commercially available, and perform similarly in tension / compression. The textbook also contains an appendix with all sizes and their geometric properties, which made my life a lot easier.

**The math, setup**

I decided to start with a simple truss analysis. I knew the reactions at each end must be 15kN, and went from there. However, this ended up leading me astray, because I realized that the bottom beam would in fact deflect, and the deflection at midspan impacts how much force the truss exerts on that joint. I couldn't make those assumptions, so I had treat this as a statically indeterminate problem. I split it into a beam with a distributed load and an unknown point load from the truss in the middle, and solved the problem using the unit work method, as well as the compatibility equation of point F needing to deflect the same amount on the truss and the beam.

After working out the virtual forces in terms of X (force acting up on the beam's midpoint, down on truss point F), I managed to work out a equation relating deflection, X and I (second moment of area) of the beam. Since I needed to know the truss cross section areas to solve for X, I guessed that deflection would be 15mm, X would be somewhere about 15kN and went with those numbers, solved for I and picked the lightest I beam with an Ix over that. With this X, I also figured out cross sections to use for the truss members, taking account buckling. Luckily, I used X=18kN and a factor of safety of 3 in case X was higher, and because I had then been neglecting the weight of the truss members. This gave me a complete design that I then verified.

**Verification**

I did a truss analysis with just the "dead weight" of the members, which I would then add with whatever X ended up contributing. To analyze weight, I just added half of each member's weight to each pin it attached to. Then, I used the compatibility equation of truss deformation = beam deformation, both in terms of X, to solve X = 20.21kN. With that, I checked the beam deflection both at midspan and halfway between the supported midpoint and either support. The max ended up being 4.05mm at x = 3m / 9m, well under the 25mm I was allowed.

To make sure the truss didn't snap / buckle, I set an allowed normal stress of 80MPa, which was just under a third of steel's yield strength before picking the cross sections. Similarly, I solved for a P_critical (compression before buckling) of at least 3x what the beam faced. Though my calculated final tension / compression values were greater than what I used to pick the shapes, they never exceeded 50% greater, so I knew I was still above a factor of safety of 2.0x.

I then made sure that the max normal stress in the beam wasn't too high, adding the stress due to tension (assumed to be distributed evenly) and the stress due to internal moment (calculated to be highest at x=2.3 / 9.7m). The max normal stress ended up being 44.5MPa, which 5.6x the yield strength for structural steel.


**Reflection**

I think I managed to strike a very good balance between strength and cost. I figured out that the beam's deflection without the truss would have been something like 80mm, so the truss does a lot of the work, meaning I didn't choose too thick of a bottom beam. When I was selecting truss elements, I commonly found myself looking for the lightest possible thing on the page, having to go to the S Beams twice because everything on the wide flange beams page was overkill. Because of this, I think that this truss shape is pretty optimized for what it has to do. 

I didn't account for stress due to thermal expansion because the other end of the bridge was supported by a roller. Realistically, however, such a bridge would be supported with two pins or two fixed connections. Because of this, I wouldn't make the road surface out of concrete, but rather something like wood / steel "planks". Cold weather would pull the bridge apart, and concrete performs far worse under tension than compression, or than the steel would. A planks type design would just have the holes between the planks marginally thinner / wider instead of carrying stress.









[See all my work for this project →](/projects/2026-bridge-truss/work/)
