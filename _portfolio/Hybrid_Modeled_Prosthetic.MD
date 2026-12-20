---
title: "Hybrid-Modeled Prosthetic"
excerpt: "Customized device to help a nurse operate ultrasound probes."
header: 
  image: assets/img/Ellie_Final2.jpeg
  teaser: assets/img/Ellie_Testing.jpeg

---

---
 
## Ellie's Need
 
Ellie is a nurse who works in the Adult Emergency Department at Vanderbilt. She is one-handed: her left hand only has its carpals and metacarpals and is missing its phalanges. She has full range of motion with her left wrist, but without functional fingers she is unable to grasp objects with her left hand. Her right hand is fully functional and she has mastered many nursing skills with the use of one hand.
 
She is seeking to become ultrasound IV trained, a skill that will require additional assistance from her left hand. Ultrasounds are used to locate deeper or harder-to-find veins in patients for testing or medication administration. The ultrasound is operated via a handheld probe and manually scanning the patient's arm. However, Ellie currently has no effective way to hold the probe while simultaneously carrying out other necessary tasks with her other hand.


| ![Ellie's hand](/assets/img/Ellie_Hand.jpeg) | ![Ultrasound probe](/assets/img/Ellie_Ultrasound_Probe.jpeg) |
| :---: | :---: |
| *Ellie's hand* | *Ultrasound probe*|

---
 
## Top-Down and Hybrid Modeling
 
My CAD projects thus far have been built using bottom-up modeling, where I make parts separately and put them together in an assembly file. However, top-down modeling involves designing new parts inside the assembly, which allows designs to be referenced off of existing part geometry. Hybrid modeling involves a mix: parts made outside and inside of the assembly. 

Top-down modeling was incredibly beneficial for this project because we were able to obtain 3D models of Ellie's hand and the ultrasound probes she would be using. Easy referencing of part geometry is essential in efficiently building highly customized designs like these. For example, I could use the probe to cut a contour on my probe mount, and I used the 3D scan of Ellie's hand to create a precisely dimensioned harness.

# Design Rationale and Iterations
 
### First iteration: adjustable straps and fitted harness
 
I initially wanted to avoid bulkiness as much as possible. My first design was completely elastic, with a harness around her hand and straps to hold the probe. I wanted the design to be comfortable and adjustable, so I tried to avoid making rigid parts. I had noticed in class, when she showed us an xi-ray of her hand, that she had retained all of the metacarpals on her left hand, providing structure and support to her palm. Therefore, a well designed harness contoured to the shape of her hand could comfortably slide onto her hand yet be tight enough to hold up a probe. Additionally, the lack of bulk would permit full range of motion of her wrist. To customize the fit, I utilized the Hybrid Design workspace in Fusion 360 to create a glove in the exact shape of her hand, like a mold, then cut a cross-back harness out of the glove. To hold the probe, I added two straps with buttons for an adjustable fit.
 
| ![Harness front](/assets/img/Ellie_Harness_Front.jpeg) | ![Harness back](/assets/img/Ellie_Harness_Back.jpeg) |
| :---: | :---: |
| *Front of harness* | *Back of harness*|
 
### Testing the harness
 
The complex geometry of the harness was not easily translated into FFF. Once I was able to remove all of the supports on the harness, it was quite rough and misshapen. Not only was the surface uncomfortable against skin, but extensive supports had conflicted with the contour of the model. Though this same design could have been completed by printing flat pieces of TPU and wrapping them around her hand afterwards, I wanted to make the most of top-down modeling and the 3D scan of Ellie's hand we had the opportunity to model off of.
 
<p align="center">
  <img src="/assets/img/Ellie_Testing.jpeg" alt="Ellie testing design" width="400">
</p>
<p align="center"><em>Ellie trying on my first design.</em></p>
 
As I expected, the harness was not very comfortable for Ellie, and she commented that multiple straps would be difficult to deal with while busy with patients. After testing with different models, Ellie decided that her main preferences were as follows:
 
- Full range of motion on her wrist
- Device centered on palm
- At least two degrees of motion: perpendicular to her arm and parallel
- Simple to use
 
### Second design: rotating detent mount and elastic strap
 
For my second design, I still wanted to incorporate straps that could make the probe holder more adjustable, because she'd mentioned that she'd be traveling between hospitals that might use different machines. However, I realized that the harness's function could be fulfilled simpler and more comfortably with a simple elastic strap. I found a wide elastic strap with rubber for grip. The challenge this time was to figure out a design that would allow her to rotate the probe easily. The simplest design would allow her to turn the probe and have it stay in place without her having to take extra steps to secure it.
 
I took inspiration from my car phone mount for a rotating detent mechanism: a ball pushed outwards by a spring holds the probe mount in place, but with slight force the probe mount rotates. The spring and ball catch on the next divot, and the probe mount stays at its rotation angle. I added two of these spring and ball holes perpendicular for extra stability. To keep the adjustable strap idea, I added a button and a pinch point on the probe mount, and printed a custom TPU strap. The TPU strap attached to the button, then widened for stability, then narrowed into a string with bumps that caught on the pinch point.
 
### Iteration 1: mount and base in PLA
 
My first iteration was to test the detent mechanism and give me an idea of sizing, so I printed only the mount and the base in PLA for simplicity.
 
<p align="center">
  <img src="/assets/img/Ellie_Detent_Test.jpeg" alt="First detent try" width="400">
</p>
<p align="center"><em>Testing out the detent design.</em></p>
 
With this, I noted the following for my next iteration:

- I'd have to find an effective way to attach the mount to the base while still allowing rotation.
- For stability, I wanted to test using two straps in an X-formation, similar to the harness.
- I hadn't left enough clearance for the balls in their channels and it was a tight fit, so they weren't able to provide effective resistance on the mount. 
- The mount itself would be pretty small; I'd need to secure probes that were wider than the mount itself. 
 
### Iteration 2: Tough 1500 resin
 
My second iteration used FormLabs SLA Resin Printer, which would produce models with more precisions and different supports than FFF printing. Tough 1500 resin also has higher impact resistance than PLA. This time, I added the features, including a double cantilever snap joint to attach the mount to the base and a button to attach the strap. I also printed out strap iterations in 90A TPU. 
 

| ![First iteration](/assets/img/Ellie_First_Detent1.jpeg) | ![First iteration](/assets/img/Ellie_First_Detent2.jpeg) |
| :---: | :---: |
| *First iteration with features* | 

This iteration helped me to have a better understanding of how all the parts fit together. I adjusted the positioning of the pinch point, the contour of the mount, and the height of the lid. Additionally, I found that the crossed straps didn't provide the support needed to effectively turn the mount on the base--a wide singular strap would be more effective at preventing the base from rotating.

### Final model
 
For my final model, I printed in PLA on FFF 3D printers due to time constraints. This final model included a slight curve on the mount to better fit the probe, a better-placed pinch point, and a single slot for a wide strap. I obtained a wide elastic strap to wrap around her hand, which would be permanently sewn at the correct size for simplicity. I also iterated the TPU straps until they best fit the two probes we had. This model incorporated my initial adjustable strap idea, an effective and simple turning mechanism, and the comfort of an elastic band.
 

| ![Final iteration](/assets/img/Ellie_Final1.jpeg) | ![Final iteration](/assets/img/Ellie_Final2.jpeg) | ![Final iteration](/assets/img/Ellie_Final_Closeup2.jpeg) |
| :---: | :---: | :---: |
| *Final iteration* | 

## Assembly instructions
1. Print the mount and the base in a rigid material, and the strap in an elastic material. Remove supports.
2. Obtain two springs (about 5mm in diameter and 15mm in length) and two steel 5mm balls.
3. Place the springs in the bores, then press the balls in, compressing the springs. 
4. Slide on the probe mount lid, using the teeth to hold the ball in. This step can be finicky, so option also is to tape a piece of paper to keep the balls in place temporarily.
5. Depending on the version, let the cantilever snap in place or screw in an M4 screw (loose enough to allow for rotation).
6. Attach the desired strap by hooking the keyhole onto the button, across from the pinch point on the mount. Your probe mount is now assembled!
7. Pull the elastic strap onto to the desired position on hand.
8. Loop the strap tightly over the probe or desired object and press firmly into pinch point, letting the bumps catch.
9. Turn by rotating the object to the desired position. If needed, press the probe mount gently into palm before turning.


<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf7051a70f106455d4?mode=embed" width="800" height="600" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe> 

---
## Material Choice
 
The final design uses three materials: PLA for the mount and base, TPU for the straps that hold the probe, and a wide elastic strap with a rubber grip that wraps around Ellie's hand. 

**Skin contact.** The elastic strap rests on the skin of her hand for the longest time, so I chose a wide, soft strap. A wide strap spreads out pressure, and the rubber keeps the device from sliding. The PLA base sits against her palm, sized for comfort. PLA is rigid and its printed surface has layer lines, but I ensured the side against her skin wouldn't have supports to maximize smoothness. 
 
**Wipe compatibility.** Ellie works in an emergency department, so the device will be wiped between patients. Hospital wipes use different disinfectants, including alcohol with quaternary ammonium compounds, bleach, and hydrogen peroxide. A fabric elastic strap is porous. It absorbs liquid, stays damp, and is hard to wipe clean, which makes it the weakest part of this design for wipeability. The PLA and TPU parts have solid surfaces that can be wiped, but layer lines can hold residue, and repeated exposure to disinfectants can change the strength or surface of a printed material. For these reasons I would replace the elastic with silicone, which is smooth, non-porous, and easier to wipe.
 
---
 
## Limitations and Next Steps
 
There are many ways that this design could improve, which includes but isn't limited to the following:
 
- I'd replace the cantilever lever to attach the mount to the base with something sturdier, like a screw. The cantilever was too small and broke off, and I used heat set inserts to add an M4 screw, which was more stable but stuck out. This could definitely be incorporated into the design in a smoother fashion.
- I'd raise the position of the ball bores a little higher for stability.
- I'd replace the elastic band that I used with a silicone material that would be easier to wipe off.
- I'd use a more elastic material than 95A/80A TPU for the straps, so that it could be more universal and hold the probes tighter.
- I definitely preferred the strength, the precision, and general look of the resin print, which I wasn't able to use for the final iteration due to time constraints. Future iterations would be done with VPP. 

Of course, future iterations would be dependent on Ellie's feedback, which I am looking forward to receiving. This project was an wonderful opportunity to explore and demonstrate the applicability of design thinking and digital fabrication. The process of investigating the challenge, brainstorming solutions, iterating and receiving feedback, and prototyping for a real individual need is always incredibly immersive and I learn so much from the hands-on experience. I hope that I can continue to develop these skills and work on similar projects in the future!
 
---

## Gallery
 
| | | |
| :---: | :---: | :---: |
| <img src="/assets/img/TPU_Straps.jpeg" alt="TPU Strap iterations" width="250"> | <img src="/assets/img/TPU_iterations.jpeg" alt="Iterations" width="250"> | <img src="/assets/img/Ellie_Final_Closeup.jpeg" alt="Close-up of final iteration" width="250"> |
| *TPU Strap iterations* | *Device iterations* | *Close-up of final iteration* |
 

