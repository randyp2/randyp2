# Randy Pahang II

I like C++ and exploring high-performance systems. Most of what's on here exists because I got curious about how something worked and building it was the best way to find out.

CS @ UNLV, graduating May 2027. Currently a systems software intern at JT4, where I built a real-time telemetry simulator in C++23.

## Stuff I've built

**[Chess engine](https://github.com/randyp2/chess)** (C++20, in progress)<br>
Bitboards, 16-bit packed moves, and magic bitboards for O(1) sliding attacks. I wrote the magic number generator too.

**[TrafficControl](https://github.com/randyp2/TrafficControl)** (Go)<br>
TCP/UDP traffic generator that holds 200K payloads/s over loopback. Go's `time.Ticker` drops ticks when sends stall, so I wrote a deadline-based pacer. Median pacing error at 150K/s went from 6.22% to 0.0007%. [Benchmarks here](https://github.com/randyp2/TrafficControl/blob/main/docs/performance.md).

## What I use

C++ (17/20/23), C, Go, Python, Linux, CMake, GoogleTest

I've shipped Java/Spring Boot and TypeScript too, but C++ is what I keep coming back to.

[Website](https://randypahangii.com) · [LinkedIn](https://linkedin.com/in/randypahangii)
