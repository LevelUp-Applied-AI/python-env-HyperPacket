==================================================
SYSTEM INFORMATION
==================================================
OS:         Linux 6.17.0-14-generic
Version:    #14~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Thu Jan 15 15:52:10 U
Machine:    x86_64
Processor:  x86_64
Python:     3.12.3 (main, Jan 22 2026, 20:57:42) [GCC 13.3.0]

Benchmark 1 — sum(range(5,000,000))
  Result:  12,499,997,500,000
  Time:    0.0899 seconds

Benchmark 2 — list comprehension (n=1,000,000)
  First 5: [0, 1, 4, 9, 16]
  Time:    0.0515 seconds

Benchmark 3 — string join (n=100,000)
  Length:  588,889 characters
  Time:    0.0126 seconds

==================================================
SUMMARY
==================================================
  sum benchmark:    0.0899s
  list benchmark:   0.0515s
  string benchmark: 0.0126s

Copy this output into docs/compute-log.md
Add your total RAM at the bottom of that file.
RAM: 64GB