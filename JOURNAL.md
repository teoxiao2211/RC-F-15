---
title: "RC F-15"
github: "https://github.com/teoxiao2211/RC-F-15"
description: "I will be modelling and building a fully functional rc F-15 EX fighter jet at a 1:16 scale. I will be using real airfoils and geometries found on the F-15ex to make the jet as aerodynamic and efficient as possible. A wind tunnel that I have build previously will assist in the airfoil remodel and editing to make it as aerodynamic as possible. I am building this jet as I have always wanted to own a large scale jet and I already have a FPV camera to mount onto it."
created_at: "2026-12-06"
total_time: "20h 30m"
---

# December 5, 2026: Research and canvas
<!-- fabricate:entry 4863 -->

Every project starts somewhere. For me, it was deciding what plane would be easy to build but also not too basic. I went online and saw this guy making an F-15 jet and instantly decided to build the F-15. It is a jet that isn't too complex in geometry but still looks sick and will fly well. I had no experience with modelling jets or planes before, I've only learnt how to model simple cups from industrial graphics at school so this was a challenge. I hopped online to find a good "blueprint" of the F-15ex that has a top, side and front view which I will use a references. I came across one that was simple but a bit pixelated but was still better than the rest so I went with this canvas.

![](https://fabricate.hackclub-assets.com/d2a113ef2c71740e44f6e6d8c2d768762b2530ab5671e722769197f76c6ceb17/image-png/f-15%20front.png)
![](https://fabricate.hackclub-assets.com/2365185faf661ccb1e940accaff5046a4759f08f54f403fee7e9e8922d653c00/image-png/F-15%20side.png)
![](https://fabricate.hackclub-assets.com/d448102c9f4d701bca0108a14dd65245dfeba1bc23f6a4b1e3a253abfa691a6e/image-png/f-15%20top.png)

**Total time spent: 1h**

# December 5, 2026 (entry 2): Scaling canvases in fusion
<!-- fabricate:entry 4864 -->

After getting the correct views of the F-15, I imported them into fusion 360 as a canvas and placed the side view on the YZ plane, the front view on the XY plane and the top view on the XZ plane. I didn't worry about scaling yet as I had no idea if a box was 1cm or 1mm. I just aligned them properly where the noses touched. By using the scale tool on the canvases, you can set the size. I drew a line that was 121cm (1:16 scale for the length) and adjusted the plane to that length. Doing the same for the other 2 sketches with their own lengths gives you 3 canvases but not aligned. I aligned the side ad top canvases by putting them in the middle and aligning their noses together.

![](https://fabricate.hackclub-assets.com/2d5b382115ced123cf362a6ef016ec629f6f512e44c779d5be0e16fd86fc4949/image-png/Screenshot%202026-09-18%20at%201.47.10%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/c312c2374818479e37092c3acadbfd51fd885ce5d214afa6fca5e5615797cc11/image-png/Screenshot%202026-09-18%20at%202.58.39%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/c29e191745125ec26db784f7d59a3e9a39c935296c1fb740210065be4407bc4f/image-png/Screenshot%202026-09-18%20at%2010.09.01%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/de86bde90498124e01998aad14416c932809ab480f562f9cdf32648cd36386d5/image-png/Screenshot%202026-09-18%20at%2010.19.09%E2%80%AFpm.png)

**Total time spent: 1h**

# December 5, 2026 (entry 3): nose cone
<!-- fabricate:entry 4866 -->

The nose is an uneven cone. This requires you to cut it into different cross sections so you can loft the different faces together to create the nose cone. I extruded the plane outwards to start a sketch near the back of the nose cone and went to the front view to draw the odd circle. Since the nose cone is already cut in the real F-15 to open and fix the radar, I will create that cross section first. By using the front canvas and side canvas to find its location and size, I was able to create the first "circle". Then, I made another circle near the tip of the nose as the second face of the loft with another extruded plane. This "mini circle" is the tip of the nose and now I have to make the guide rails for the loft. I need 2 rails on the top view and 2 rails on the side view to be combined into the final rails that make the nose cone. As the nose points downwards, I have to angle a plane to get the right shape of an angled rail. Since the rail has to touch without extending further from the 2 surfaces, I will have to use trial and error with project points to test the lofts. After 2 failed attempts of not connecting, I was able to get a clean loft

![](https://fabricate.hackclub-assets.com/485401c8b04f1f23ab0f45d42b6c3b35575e7470caef229f7a27e54efa49aacf/image-png/Screenshot%202026-09-21%20at%204.19.11%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/f05d393aa63bbb621d3f122323079ff77f64112f91d0ab45df6aeb5c3ababbdf/image-png/Screenshot%202026-09-21%20at%204.19.42%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/a081b58e145d64bb78d06416e7d260ff276e788e91d7a498132e829bbf48156e/image-png/Screenshot%202026-12-06%20at%206.00.12%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/bb09e675f92ce2352fdb97cc337102991c273ed2ab6bbaf1326db802f30c7ea9/image-png/Screenshot%202026-09-21%20at%205.59.26%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/05d18931082ddfb51c1d91aace267b31043f27b2ac301a00b52c786855138e50/image-png/Screenshot%202026-09-21%20at%206.03.06%E2%80%AFpm.png)

**Total time spent: 1h 30m**

# December 5, 2026 (entry 4): nose cone leading to a section under the canopy
<!-- fabricate:entry 4869 -->

This is the hardest part. I spent over 8 hours struggling to get a clean loft as the geometry. The lines wouldn't align properly and I had to get assistance from the graphics teacher. At that time, I didn't know why it didn't loft successfully but after assistance from the teacher, I figured out that the guide rail line for the side view was off my a fraction of a MM and this was due to the plane I projected on being a bit above the widest point of the previous face so it was above the touching point. I solved this problem by zooming in and redoing the projected points. another problem was figuring out how to correctly position the back face of loft. It needs to be curved to a fraction and I also had the same problem of the rail not properly touching the back face. This is a problem that caused me 3 days of frustrated trail and error before I gave up for a good term. I came back because after another term of modelling practice at school, i learnt new ways to model and new functions to help me. I was able to reconstruct the whole back face and successfully loft it together.

![](https://fabricate.hackclub-assets.com/da7aa88f949a0ae8a905fa293d8b694eec81c8757ef879c564cb3b4a8429f3f5/image-png/Screenshot%202026-12-06%20at%206.14.10%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/dabe575f1cd183f731e6bd3284985b84be1f7495c550f319898067bffa57b8e1/image-png/Screenshot%202026-12-06%20at%206.16.05%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/950cbb9cc6c68c6d87de408dcd811b00e0f8ae98fab757e18745b2870bb731dd/image-png/Screenshot%202026-12-06%20at%206.16.48%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/772d62fb6123467db4073dd1e1235bcd43430961d0961d5f2c6c999b53ce5444/image-png/Screenshot%202026-12-06%20at%206.17.06%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/05d15b23680ff4ada26cd7895e7d68621f2a319533461010a89b5a132d9b8880/image-png/Screenshot%202026-12-06%20at%206.19.06%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/5f0fc2cf36f3152a2098c0c42eb743010ccf86b300a9f52f608db78db859bbc0/image-png/Screenshot%202026-12-06%20at%206.19.15%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/77e6d83ece1da4cb3d8fa90f23191c57318936846c1f4c4fd1e55b0a51d599db/image-png/Screenshot%202026-12-06%20at%206.19.24%E2%80%AFpm.png)

**Total time spent: 8h**

# December 5, 2026 (entry 5): Forward fuselage and cockpit section
<!-- fabricate:entry 4870 -->

Up until this part, I actually had an idea of what to model but now I have 3 views of the plane and no idea what to model next The wings? no, it wouldn't connect properly as I need detachable wings for quick swaps incase they crash or aren't aerodynamic enough. So why not just build the rest of the cockpit section. This was hard as I needed to extrude it back until the air break section which goes into the main body. I faced the same problems as before but this time I knew what I was doing so I got through this part relatively quickly. It still took a good 3-4 hours as I needed to extrude the part all the way to the mid point of the fuselage.

![](https://fabricate.hackclub-assets.com/2f8308f92f8ea8836b603652e65609586e7e3b00f010eb4fbd0991cd1d107503/image-png/Screenshot%202026-11-30%20at%209.54.27%E2%80%AFam.png)
![](https://fabricate.hackclub-assets.com/4c3082a2a641ec9617e1366c8ec42b8a09e04e9a5793b014d266ff7fb7485557/image-png/Screenshot%202026-11-30%20at%209.54.13%E2%80%AFam.png)
![](https://fabricate.hackclub-assets.com/403f1fc70d4c0d293d74a2947d28091da500903de201ff99d79f2043c810c9bc/image-png/Screenshot%202026-12-06%20at%206.27.26%E2%80%AFpm.png)

**Total time spent: 3h 30m**

# December 5, 2026 (entry 6): Canopy
<!-- fabricate:entry 4871 -->

This will be hard, since the canopy isn't flush with the body, it is its own external dome which requires 2 sketches and guide rails to align it properly. I started by extruding the unwanted section out and started my sketches. I used the front view as guides for the rims of the canopy and the largest points. I added an angled and extruded plane for the first loop and did the same for the second one. The guide rails proved to be easier as the midpoint was where it will go and the highest points of a circle is also the midpoint. I still had to project sketches and make them individually as too many lofts can cause the software to think i'm going in a specific pattern and loft it weirdly so face one goes with face 3 then back to 2, very confusing.

![](https://fabricate.hackclub-assets.com/3d30c6bcb500ef08478439b5976823bf57713f6a954b6170df63c66955effd0b/image-png/Screenshot%202026-12-06%20at%206.28.12%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/6b4813a7c43af28ac332620f4935bced412d5328752e4fc10f11ff99f8e14d7d/image-png/Screenshot%202026-12-06%20at%206.30.11%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/d897e5c93cfe0b863cfd6c60641d6b230fffc405098e40fb3347c5e06c9e45b8/image-png/Screenshot%202026-12-06%20at%206.31.51%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/9ab18d42d72973cb87461ac7a446615507aa4afc1466659d1a01827ec118b919/image-png/Screenshot%202026-12-06%20at%206.32.06%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/d44e94d6db1f1f4019f6d2d54a93953c0b014619c614b7d307445d5c87f8bc79/image-png/Screenshot%202026-12-06%20at%206.32.17%E2%80%AFpm.png)

**Total time spent: 2h 30m**

# December 6, 2026: Body
<!-- fabricate:entry 5018 -->

After I made all the necessary changes to the f-15's nose and canopy, it was time to move onto the main body. I started my making a massive box starting from where the air intake starts to right before the engines. I only made one side in the mid point as the canvas was later figured out to not be symmetrical. This is a major problem as the plane might not be as accurate to the real jet as possible. I was able to fix this by just modelling one side before mirroring it over so it could be perfectly symmetrical. after making a rough sketch of the top view, I moved to the side to extrude off parts as the air intake angles downwards and the shape of the whole body isn't a perfect rectangle but more of a arched top and back, I just created a sketch on the side of the body and traced the top profile. As I didn't connect the main fuselage to the canopy and nose cone, I was able to "hide" that view and correctly extrude with no interference before adding it back. The air intakes were the main problem as the complex geometry of the air intakes. The intakes angle down for more air to flow inwards and unlike the f-15 A/C variants that feature a variable geometry intake, the f-15ex focuses on a more simpler design of a single shape. This shape causes the sides to be angled and extruded a long way back. Also the air intakes can't touch the canopy body. This is due to the cause of turbulent air leaving the body of the jet. From previous research and an experiment ran on a wind tunnel I built, there is a small clearance of air that leaves the planes body that is turbulent when flying. This turbulent air will go into the air intakes if not pushed away from the main body and the air will disturb the engines performance. Although my scale plane doesn't have compressor stages, the clearance wouldn't effect airflow too much but having it still helps a little. This causes the project to be much more complicated especially when building it.

![](https://fabricate.hackclub-assets.com/b4bd0bd415e471cacc3dbf4f3777f3feccb984e190eee452b05437359860e3f5/image-png/Screenshot%202026-12-07%20at%205.07.58%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/12c022cdc74386bef92bf5ccb20340b8820456cee86aa7ef82d54d0f32d825e3/image-png/Screenshot%202026-12-07%20at%205.14.10%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/9fa28371dad7dd15e36db8ed8f6226d76c4d9cc2bd4f84020b551447d1024664/image-png/Screenshot%202026-12-07%20at%205.15.17%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/ef3a8b009c483d2806c1d39b884296c7fa6bbe795b88c7d99fb757ea928b168f/image-png/Screenshot%202026-12-07%20at%205.16.31%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/afd0c302eee5f6a637184d2e6f973cdf691a3c89ed00a6ed1bb22fbaf7a95f02/image-png/Screenshot%202026-12-07%20at%205.15.56%E2%80%AFpm.png)
![](https://fabricate.hackclub-assets.com/6ce198e0d6f9277b3916fb67eafbd34d78dfa255fb111896db4da9a0fae74eb3/image-png/Screenshot%202026-12-07%20at%205.17.38%E2%80%AFpm.png)

**Total time spent: 3h**

