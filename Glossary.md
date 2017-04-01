**Fault**: hardware or software defect. (disguish between hardware fault and software fault)

**Failure**: a fault that is not mitigated.

**Masking**: a value of a signal is the same as the value induced by the fault, it is considered masked. Masking can occur in digital logic [e.g. gate logic].

**Error**: a fault whose value is different from the signal value.

**Precision**: repeatability or fineness of control - the variance (dartboard example: darts clustered around a point not necessarily on the bull's-eye).

- Adrian: should precision always imply some sort of nondeterminism? 
- Phillip: different than reliability.
- nondeterministic (can't say anything about the distribution even) != probabilistic
- numerical imprecision
- Adrian: should the definition involve something statistical? 
- Phillip: Precision = variance?

**Accuracy**: difference from the correct value - how close the expected value is from the correct value (dartboard example: darts' proximity to center of dart board).

**Reliability**: Probability that a system has been functioning correctly, continuously over a time interval. Denoted as a function (R(t))

**Approximate Computing**: TODO

**Fault-Tolerance**: operate system to ensure accurate result is attained with no variance in the presence of faults. 
- Q. why don't we refer to this as error tolerance? We don't care about masked faults.