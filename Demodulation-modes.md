### AM:  Magnitude calculation with square root
DEMOD_AM1

E(t) = sqrt(I * I + Q * Q) with arm function --> moving average DC removal --> lowpass IIR 2nd order

DEMOD_AM2

E(t) = sqrtf(I * I + Q * Q) --> highpass IIR 1st order for DC removal --> lowpass IIR 2nd order

DEMOD_AM3

E(t) = sqrt(I * I + Q * Q) --> highpass IIR 1st order for DC removal --> no lowpass

### AM:  Approximate envelope detection (Lyons 2011: page 756)
DEMOD_AM_AE1

E(n) = |I| + |Q| --> moving average DC removal --> lowpass 2nd order IIR

DEMOD_AM_AE2

E(n) = |I| + |Q| --> highpass IIR 1st order for DC removal --> lowpass 2nd order IIR

DEMOD_AM_AE3

E(n) = |I| + |Q| --> highpass IIR 1st order for DC removal --> NO lowpass

### AM:  High speed Vector Magnitude estimation (Lyons 2011: page 651)
DEMOD_AM_ME1

E(n) = alpha * max [I, Q] + beta * min [I, Q] --> moving average DC removal --> lowpass 2nd order IIR

DEMOD_AM_ME2

E(n) = alpha * max [I, Q] + beta * min [I, Q] --> highpass 1st order DC removal --> lowpass 2nd order IIR

DEMOD_AM_ME3

E(n) = alpha * max [I, Q] + beta * min [I, Q] --> highpass 1st order DC removal --> NO lowpass
