TASK 4 — DOCUMENT TIMING AND RESULTS
Project: Digital Controller (Simulated)
Input: practice-data.csv (16 records, 6 fields)
Working output: task4_working_output.csv
Validation: task4_validation_results.csv
Waveform: task4_timing_waveform.png
Report: task4_simulation_report.pdf

LOGIC INFERRED FROM SUPPLIED PRACTICE DATA
output = NOT(reset) AND enable AND input_a AND input_b.
The output is 1 only for supplied case T08. All other supplied records produce 0.

TIMING ASSUMPTIONS (ILLUSTRATIVE, NOT MEASURED)
The supplied files contain no clock, timestamp, or delay specification. For the explanatory waveform only,
input vectors are applied at 0, 20, 40, 60, and 80 ns. A 5 ns combinational response delay is assumed.
These are documentation assumptions, not measured device timing and not physical signoff.

VALIDATION
T01 uses supplied normal case T08.
T02 is a clearly labeled synthetic missing-input test (input_b absent).
T03 is a clearly labeled synthetic constraint test (input_a=2; allowed binary domain is (0, 1)).
Negative tests are rejected before output calculation; no output is fabricated for invalid inputs.

REPRODUCTION
1. Keep the original practice-data.csv unchanged.
2. Review data-dictionary.csv for the supplied field meanings.
3. Apply the Boolean rule above to each valid row.
4. Compare observed_output with expected_output in task4_working_output.csv.
5. Review task4_validation_results.csv and the waveform image.
All files are fictional practice materials. No real account or production system was accessed.

LIMITATIONS
This is a functional, truth-table-based simulation/documentation exercise. No HDL, clock input,
propagation-delay measurement, gate-level simulation, FPGA/ASIC implementation, or physical signoff
was supplied or performed. The 5 ns delay and vector intervals are assumptions for visualization only.
