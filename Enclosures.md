## General Recommendations

***The detector enclosure must be made from metal***, acting as a Faraday cage.

Important aspects when choosing a metal case:
- large enough to house a [[9 V battery|Batteries]], the circuit board, signal output connector and on/off switch      
  *minimum size recommendation*:
  * 8 x 4.5 x 3 cm³ (9V battery upright)     
    or    
  * 8 x 5.5 x 2 cm³ (9V battery flat)
- measuring objects inside the box (easier; proximity to the diodes is useful) or outside (more advanced)     
   _For measuring the energy spectra of alpha particles_ with the **alpha-spectrometer variant**, using a larger box with everything inside, including the radioactive object, is the recommended method!
- the circuit board should be firmly fixed in place with at least one screw
- mobile or stationary usage of the detector?

**_For beginners building the DIY particle detectors, a [[candy tin box|Enclosures#candy-tin-boxes]] and rather stationary usage on a table_** is generally advised - the case can be easily upgraded later.    
Tin boxes are easy to work with since the metal is typically very flexible and soft, but this can be also a downside. The larger the tin box, the more it is sensitive towards picking up vibrations (["microphony effect"](https://en.wikipedia.org/wiki/Microphonics)).
Therefore, if the detector is enclosed in a candy tin box, it should not be touched or moved during measurements. 
In particular, the alpha-spectrometer variant may be disturbed even in loud environments due to its larger amplification factor.    
If choosing instead sturdy and thick-walled metal enclosures like [[diecast aluminum|Enclosures#diecast-aluminum-enclosures]], the detectors will be immune to vibrations.

**_The enclosure must block all light completely from reaching inside._** In case of doubt about light-tightness, put a thick and dark towel or piece of cloth on top of the enclosure during measurements. Further context in the [[Diodes|Diodes#blocking-of-unwanted-radiation]] section.

#### Creating a "radiation window"

If you choose a small enclosure where radioactive objects cannot fit inside, it is a good idea to add a "window for radiation" in front of the diodes. This allows more particles to directly reach the diodes with less interaction/absorption in the dense metal walls of the enclosure. See below for some examples where holes have been added opposite to the diodes. In order to keep light still blocked, those holes must be covered again with thin layers of tape. A good combination is one layer for sticky metal tape (copper or aluminum) plus one layer of black electrical insulation/gaffa tape. If metal tape is not at hand, 2-3 layers of electrical tape may be required - depending on the tape and intensity of the surrounding light. Note thin invisible cracks may occur in the metal tape if it is being touched, the additional layer of plastic tape helps to prevent that.
  

### Candy Tin Boxes

Some tin box enclosure examples below. More in the picture [[Gallery]].    

<img src="https://github.com/ozel/DIY_particle_detector/raw/master/hardware/V1.1/documentation/DIY_Particle_Detector_in_candy-tin-box.jpg" height="370"><img src="https://github.com/ozel/DIY_particle_detector/raw/master/images/Alpha-spectrometer_with_ceramics_in_chocolate_box.jpeg" height="370">
<img src="https://github.com/ozel/DIY_particle_detector/raw/master/hardware/V1.2/documentation/Alpha_spectrometer_in_candy_box_open.jpg" height="282"><img src="https://github.com/ozel/DIY_particle_detector/raw/master/hardware/V1.2/documentation/Alpha_spectrometer_in_candy_box_closed.jpg" height="282">

Use a 9 mm [hole puncher](https://www.hoffmann-group.com/US/en/hus/Hand-and-assembly-tools/Hole-punches-deburrers-scrapers/Steel-wad-punch/p/832001-9?tId=504) to quickly and safely create a hole for the signal output BNC connector. Use a smaller hole puncher for the on/off switch and a bigger one to create a [[radiation window|Enclosures#creating-a-radiation-window]] if desired. Note that the hole will be always bigger than the nominal diameter of the hole puncher as tin box walls are usually quite soft. Put a piece of hard wood below the tin box when punching holes. If physical access with the puncher is diffcult because the tin box is small, bend the tin box metal outwards, punch the hole and bend the metal back inwards when finished.

### Diecast Aluminum Enclosures
Two small enclosures that are just big enough for housing everything (besides most specimens):
- [Multicomp G102MF](https://octopart.com/search?q=Multicomp+G102MF&currency=EUR&specs=0&in_stock_only=1&sort=median_price_1000&sort-dir=asc), fits the circuit board precisely using edge mount screws, BUT very tight fit together with the [[battery|Batteries]] (shown below on the left)
- [Deltron 480-0010](https://octopart.com/search?q=Deltron+480-0010&currency=EUR&specs=0&in_stock_only=1&sort=median_price_1000&sort-dir=asc), more available space but no existing mounting holes for the board (shown below on the right)

These diecast aluminum cases are so small that only tiny objects like a small stone or piece of uranium glass (e.g. a marble) will fit inside. If you want to measure barely radioactive objects, larger metal cases are much better. For measuring objects of low radioactive intensity, the diodes should be in direct contact with the specimens' surface which is possible if the metal case is large enough to house everything - including the specimen.
Alternatively, consider adding a [[radiation window|Enclosures#creating-a-radiation-window]] in order to improve the sensitivity of the detector.

<img src="https://github.com/ozel/DIY_particle_detector/raw/master/images/aluminum%20die-cast%20enclosures.jpeg" width="900">

(Note: The hole drilled into the lid on the left is a [[radiation window|Enclosures#creating-a-radiation-window]] covered with metal tape.)

An example of mounting the diodes on the backside of the PCB and adding a [[radiation window|Enclosures#creating-a-radiation-window]] to the underside:      
<img width=400 src=https://user-images.githubusercontent.com/26323856/86839223-72696980-c0a1-11ea-9b91-ab077a0ccf31.JPEG>
<img width=400 src=https://user-images.githubusercontent.com/26323856/86839227-739a9680-c0a1-11ea-8c79-271bf4ea06d0.JPEG>       
This is the best method to get the detector as sensitive as possible (since the diodes are very close to the windows this way).
It may be a bit more difficult to create a hole in the underside of those small die-cast cases, but it doesn't have to be square-shaped - it can be round as well, drilled with a larger diameter drill bit.

<img width=400 src=https://user-images.githubusercontent.com/26323856/86839219-709fa600-c0a1-11ea-848e-94c4675af830.JPEG>
<img width=400 src=https://user-images.githubusercontent.com/26323856/86839230-739a9680-c0a1-11ea-83c4-500694a403fa.JPEG>      

The switch is optional and just fits into the free space next to the battery.
<br><br>

Left side: diodes facing down towards [[radiation window|Enclosures#creating-a-radiation-window]], right side: diodes facing up (radiation window in the lid):     
<img width=400 src=https://user-images.githubusercontent.com/26323856/86839222-71d0d300-c0a1-11ea-912d-722952c6ea9f.JPEG>
<img width=400 src="https://github.com/ozel/DIY_particle_detector/raw/master/hardware/V1.1/documentation/DIY_Particle_Detector_in_cast-aluminium-case.jpg">

(Note: The right picture is featuring a previous version of the circuit board, V1.1, where the capacitor below U1 was called C6 instead of C5.)

#### Important remarks when using one of these two very small cases:
- consider ordering thinner circuit boards than the standard 1.6 mm PCB thickness,   
   better 1 or 0.8 mm as the available space is very tight.
- use thin [[9 V rechargeable NIMH accumulators|Batteries]] that come in plastic housings
- cut the component traces, also the ones of the amplifier chip U1, as short as possible and orient the capacitor C5 flat on the board as shown below (or use an SMD version).
- if the 9 V battery has itself a metal enclosure, make sure to prevent short circuits from the sharply cut pins.    
    e.g. apply enough insulation tape around the battery or add a thin sheet of plastic between board and battery.
- it is no problem if the lid of the enclosure doesn't close completely as long as no light reaches inside. About 1 mm of a slit between the lid and main part of the enclosure is tolerable. Put the soft white or black rubber seal in place, it helps with blocking all light. If all 4 screws are in place, that is enough for the metal case acting as a Faraday cage and provide electromagnetic shielding (blocking EMI) - a thin remaining slit between the lid and main part doesn't matter.
- route the connection wires along the edges/walls of the enclosure (they can pass along the curved edges of the battery)
- the on/off switch can be mounted on the second short side of the main case, on the opposite side to the signal output connector. It will be somewhat in the way above the diodes, but that does not matter when building the **electron-detector variant**. 
- In the case of the **alpha-spectrometer variant**, the BPX61 diode should be mounted on the opposite side of the circuit board, facing downwards. A hole with the outer diameter of the diode's metal case should be drilled into the bottom, serving as the [[radiation window|Enclosures#creating-a-radiation-window]]. Instead of covering that hole with sticky metal tape, consider shielding the BPX61 diode directly using an even thinner foil as explained [[here|Diodes#blocking-of-light-using-thin-foils]]. This is the most difficult build - using a bigger case that can fit the radioactive object is much easier.