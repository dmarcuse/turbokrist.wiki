# GPUs
This is a page where the best settings and expected results for several GPUs is shown, feel free to update this.
# List
| GPU                                | Expected Speed | Suggested Worksize |
| :---:                              | :---:          | :---:              |
| NVIDIA GeForce GTX 760*            | 160-230 MH/s   | 2^20 (1048576)     |
| NVIDIA GeForce GTX 760 Ti (OEM)*   | 140-200 MH/s   | 2^20 (1048576)     |
| NVIDIA GeForce GTX 750 Ti (OC)     | 300-340 MH/s   | 2^20 (1048576)     |
| NVIDIA GeForce MX 150              | 250-260 MH/S   | 2^20 (1048576)     |
| Intel(R) HD Graphics 620           | 40-60   MH/S   | 2^20 (1048576)     |
| NVIDIA GeForce GTX 970             | 900-950 MH/s   | 2^24 (16777216)    |
| AMD Radeon R9 390**                | 1.2-1.4 GH/s   | 2^24 (16777216)    |
| AMD Radeon RX580**                 | 1.41-1.44 GH/s | 2^25 (33554432)

\*_Speeds are closer to 150 MH/s on Windows, and 200+ MH/s on Linux._

\*\*_The proprietary AMD drivers were used. The open-source Linux drivers tend to have much worse OpenCL performance._

## Warning
These values represent other users' experiences. While they generally indicate a good work size to start with, playing with `-w` might still get you a better hash rate.

# Info
For GPU use the name showed with `-l`.

For speed use the average speed you are getting.

For `-w` put the power of 2 you found by doing [[this|Mining Krist]] (2^x) also calculate it and put it in brackets, so others don't need to calculate it.