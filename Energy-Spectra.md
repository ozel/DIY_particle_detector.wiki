### Alpha Particle Spectra

Radioactive elements can be identified based on their individual and characteristic alpha particle energies.
Since alpha particles are very heavy (they are in fact Helium nuclei or positively charged Helium ions: 2 neutrons + 2 protons) in comparison with other sources of ionizing radiation, they interact strongly with matter.
That means they may have lost considerable amounts of energy before reaching the detector depending on the properties of the source material and the surrounding air.   
Alpha-spectra can be difficult to interpret because of this. A Simulation of the measurement helps to identify the radioactive elements and can compensate for specific effects - a very common method in nuclear and particle physics.   

A freely available program for simulating alpha spectra is AASI (Advanced Alpha-spectrometric SImulation), [download link](https://www.stuk.fi/web/en/services/aasi-program-for-simulating-energy-spectra-in-alpha-spectrometry/thank-you-for-your-registration-download-the-aasi-program).

Simulation steps:
1. Load the [detector settings file](https://github.com/ozel/DIY_particle_detector/blob/master/data_analysis_and_reference_measurements/diode_detector/sim/AASI_simulation_files/BPX61.det) from the repo, representing the BPX61 diode and properties of this particular amplifier circuit.
2. Define the source with a certain activity and select a radioactive element or a specific alpha particle energy.
3. Define any additional passive layers between source and detector: depth/width and _density_ of the surrounding air    
and for example guess the density and thickness of protective paint layers (in case of uranium glaze, the orange/red paint is usually covered by a thin transparent glaze).
4. Run the simulation
5. Compare the simulated energy spectrum with your measurement
6. Repeat and adapt steps 2.-5. until the shapes and positions of the peaks roughly match

It's important to approach the specimen as close as possible with the diode. If the BPX61 is in touch with the surface, the remaining air gap is about 2 mm. The [density of air](https://en.wikipedia.org/wiki/Density_of_air) - depending on temperature, atmospheric pressure and humidity - should be estimated as precisely as possible for best results. In professional settings, vacuum pumps are used in order to reduce the air density which shrinks the width of the peaks considerable and reduces overlaps in a spectrum (especially on the left-hand sides of peaks).

For further context, refer to the discussions of figures 4, 9, and 10 in the [paper](https://www.mdpi.com/1424-8220/19/19/4264/htm).

### Electron Energies

Beta decays produce electrons with continuous energy distributions.
The total decay energy is isotope specific but always shared between an anti-neutrino and an electron in each disintegration. As a consequence, characteristic electron energy lines do not occur like in measurements of alpha decays.   
Furthermore, with thin silicon diodes, most electrons from natural sources of radioactivity are only partially absorbed within the sensitive layer and are even capable to leave the relatively thin diode.

### Gamma/X-ray Photon Spectra
Thin layers of silicon, like the approximately 50 micrometers deep depleted region of a BPX61 diode when biased with about 8 V, absorb only a small fraction of gamma or X-ray photons. Above an energy of 100 keV, the detection probability is already below 0.5%  (C.f. figure 1 in the [paper](https://www.mdpi.com/1424-8220/19/19/4264/htm))
Therefore, characteristic gamma and x-ray energy lines may be only identified in the spectrum, if the radioactive object does not emit alpha and/or beta radiation else which is rarely the case.
Characteristic energy lines from X-ray photons may be observed if high enough. The lower/minimum detection threshold of the alpha-spectrometer was verified at about 33 keV using an X-ray machine.