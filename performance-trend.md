# Performance Trend Report

- Generated: `2026-11-09T08:56:07.235146700Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.5`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.615 | ms/op | 92881.002 | -6.480% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.117 | ms/op | 186472.191 | -1.612% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.306 | ms/op | 106000.497 | -1.508% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.167 | ms/op | 91224.273 | 1.647% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.002 | ms/op | 136.003 | 3.383% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.408 | ms/op | 852944.666 | 10.060% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 6.907 | ms/op | 14301555.027 | -7.616% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.127 | ms/op | 346704.204 | -0.025% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 18.255 | ms/op | 2348541.143 | 4.797% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 427.952 | ms/op | 48115288.000 | 2.328% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 4.280 | ms/op | 761238.915 | -4.498% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 7.889 | ms/op | 1525084.750 | -0.966% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 179.030 | ms/op | 28007836.000 | -0.774% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 2.116 | ms/op | 551043.429 | 0.215% |
