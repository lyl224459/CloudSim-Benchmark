# Performance Trend Report

- Generated: `2026-10-26T07:17:37.423445937Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.4.1`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.619 | ms/op | 92881.007 | -4.208% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.119 | ms/op | 186448.194 | 41.111% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.312 | ms/op | 106000.508 | 4.938% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.170 | ms/op | 91224.278 | 46.595% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.002 | ms/op | 136.003 | 52.281% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.380 | ms/op | 852992.619 | 79.826% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 7.011 | ms/op | 14293531.333 | 50.763% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.126 | ms/op | 345832.206 | 81.009% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 18.431 | ms/op | 2348541.143 | 28.574% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 433.035 | ms/op | 48115288.000 | 32.928% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 4.301 | ms/op | 761190.915 | 28.718% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 8.479 | ms/op | 1525085.600 | 49.474% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 184.181 | ms/op | 28007836.000 | 44.514% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 2.163 | ms/op | 551043.517 | 49.039% |
