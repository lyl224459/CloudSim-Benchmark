# Performance Trend Report

- Generated: `2026-11-02T08:45:06.296267220Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.5`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.658 | ms/op | 87601.071 | 6.350% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.119 | ms/op | 186448.194 | 0.289% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.311 | ms/op | 106000.506 | -0.419% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.165 | ms/op | 91224.268 | -3.378% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.002 | ms/op | 136.002 | -4.140% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.371 | ms/op | 852944.604 | -2.318% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 7.477 | ms/op | 14293532.000 | 6.640% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.127 | ms/op | 346608.206 | 0.216% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 17.419 | ms/op | 2348539.200 | -5.488% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 418.217 | ms/op | 48115288.000 | -3.422% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 4.481 | ms/op | 761215.286 | 4.192% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 7.966 | ms/op | 1525084.750 | -6.059% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 180.427 | ms/op | 28007836.000 | -2.038% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 2.111 | ms/op | 551043.429 | -2.369% |
