# Performance Trend Report

- Generated: `2026-12-07T10:47:59.515677426Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.5.1`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.616 | ms/op | 92881.002 | -0.356% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.117 | ms/op | 186472.191 | -1.837% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.309 | ms/op | 106000.504 | -1.664% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.178 | ms/op | 91224.289 | 6.706% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.002 | ms/op | 136.002 | 0.076% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.379 | ms/op | 852920.617 | -0.838% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 7.375 | ms/op | 14287579.657 | 2.965% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.132 | ms/op | 346680.215 | 3.190% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 18.334 | ms/op | 2348541.143 | -2.957% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 421.672 | ms/op | 48115288.000 | -4.365% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 4.288 | ms/op | 761214.915 | -0.440% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 8.036 | ms/op | 1525084.750 | -0.259% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 177.932 | ms/op | 28007836.000 | -1.580% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 2.120 | ms/op | 551043.458 | 0.172% |
