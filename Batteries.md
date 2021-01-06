The detectors work with both, single-use 9 V batteries and rechargeable 9 V accumulators. Designated as [_PP3_ or _E-Block_](https://en.wikipedia.org/wiki/Nine-volt_battery).

The power consumption is very low, only a few milliamperes, see notes on [[runtime|Batteries#runtime-on-batteries]] below.      

*Rechargeable 9V NIMH accumulators and chargers are quite cheap these days, it is recommended to use them - they'll pay for themselves quickly in comparison to the price of single-use batteries.*

### Recommended rechargeable 9 V NIMH accumulators
- [GP17R9H => 9.6 V version](https://ind.gpbatteries.com/pub/media/uploads/pdf/rechargeable_NiMH/by_series/standard_series_cylindrical/GP17R9H.pdf) (recommended for the alpha-spectrometer, resulting in a slightly larger bias voltage)
- [GP17R8H => 8.4 V version](https://www.gpbmindustry.com/product-page/gp17r8h)

Those accumulators are rather thin (about 15.5 mm) in comparison to single-use 9 V batteries (around 17 mm thick).
These thin accumulators have a particular advantage when using small [[diecast aluminum enclusres|Enclosures#diecast-aluminum-enclosures]] where the available space is very tight.

**Reichelt.de** is at the moment one of the best-price suppliers for the [9.6 V NIMH accumulator](https://www.reichelt.de/gp-nimh-industry-cell-9-v-block-9-6-v-170-mah-gp-17-r9h-p199776.html) shipping worldwide. They also sell a [cheap charger](https://www.reichelt.de/ch/en/akku-charger-for-aa-aaa-9v-ni-mh-ni-cd-logilink-pa0168-p225265.html?&trstct=pol_2&nbc=1) and a [faster double-charger](https://www.reichelt.de/ch/en/microcontroller-regulated-plug-in-charger-powerline-2-p30664.html?&nbc=1&trstct=lsbght_sldr::225265).

### Runtime on batteries 
Both detector variants, the alpha-spectrometer and the electron-detector, consume about 4.4 mA of current (measured at 11.5 V = a freshly charged 9.6V NIMH accumulator). 
With the accumulators recommended above providing a nominal value of 170 mA*hour capacity, the minimum practically observed runtime is between 30 hours with old & used accumulators and somewhat above 40 hours for brand new accumulators.
Single-use batteries can provide longer run-times, up to 100 hours, largely depending on their discharge characteristic and nominal capacity.


### Note on using power supplies instead of batteries
The two detector circuits are both extremely sensitive to noise and wire-bound coupling of electromagnetic interference radiation introduced by a regular, mains-connected power supply. It is in principle possible to use something else than batteries or accumulators, but only if you know precisely what you are doing (additional filtering is required etc.). Personally, I am exclusively using rechargeable accumulators for reasons of simplicity.

### Note on using external batteries
If you want to connect batteries externally, outside of the [[metal enclosure|Enclosures]], be aware that this may as well introduce considerable electromagnetic noise (wires acting as an antenna).
Personally, I put the 9V battery always within the metal case for that very reason. It could work using a shielded cable (e.g. BNC style) but unshielded simple pairs of wires, connecting plus and minus, will almost certainly lead to problems.