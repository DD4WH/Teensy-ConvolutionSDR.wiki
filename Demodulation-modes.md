### AM:  Magnitude calculation with square root
DEMOD_AM1

E(t) = sqrt(I * I + Q * Q) with arm function --> moving average DC removal --> lowpass IIR 2nd order

* 43.44% processor use
* excellent sound when tuned exactly to carrier

DEMOD_AM2

E(t) = sqrtf(I * I + Q * Q) --> highpass IIR 1st order for DC removal --> lowpass IIR 2nd order

* 43.12% processor use
* excellent sound when tuned exactly to carrier

DEMOD_AM3

E(t) = sqrt(I * I + Q * Q) --> highpass IIR 1st order for DC removal --> no lowpass

* 42.18% processor use
* excellent sound when tuned exactly to carrier

### AM:  Approximate envelope detection (Lyons 2011: page 756)
DEMOD_AM_AE1

E(n) = |I| + |Q| --> moving average DC removal --> lowpass 2nd order IIR

* 42.78% processor use
* very good sound when tuned exactly to carrier, slight hiss
* wobbling sound with strong carrier signals

DEMOD_AM_AE2

E(n) = |I| + |Q| --> highpass IIR 1st order for DC removal --> lowpass 2nd order IIR

* 41.07% processor use
* very good sound when tuned exactly to carrier, slight hiss
* wobbling sound with strong carrier signals


DEMOD_AM_AE3

E(n) = |I| + |Q| --> highpass IIR 1st order for DC removal --> NO lowpass

* 40.18% processor use
* very good sound when tuned exactly to carrier, slight hiss
* wobbling sound with strong carrier signals


### AM:  High speed Vector Magnitude estimation (Lyons 2011: page 651)
DEMOD_AM_ME1

E(n) = alpha * max [I, Q] + beta * min [I, Q] --> moving average DC removal --> lowpass 2nd order IIR

* 43.48% processor use
* excellent sound when tuned exactly to carrier

DEMOD_AM_ME2

E(n) = alpha * max [I, Q] + beta * min [I, Q] --> highpass 1st order DC removal --> lowpass 2nd order IIR

* 41.63% processor use
* excellent sound when tuned exactly to carrier

DEMOD_AM_ME3

E(n) = alpha * max [I, Q] + beta * min [I, Q] --> highpass 1st order DC removal --> NO lowpass

* 40.67% processor use
* excellent sound when tuned exactly to carrier

