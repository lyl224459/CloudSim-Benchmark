# Performance Trend Report

- Generated: `2026-11-30T10:55:56.778621739Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.5.1`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.618 | ms/op | 92881.007 | 15.362% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.119 | ms/op | 186448.195 | 23.917% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.314 | ms/op | 106000.512 | 35.905% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.166 | ms/op | 91224.271 | 24.117% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.002 | ms/op | 136.002 | 11.242% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.382 | ms/op | 852968.623 | 20.977% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 7.163 | ms/op | 16369531.657 | 28.445% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.128 | ms/op | 346680.209 | 22.293% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 18.892 | ms/op | 2348546.286 | 25.391% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 440.920 | ms/op | 48115288.000 | 19.058% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 4.307 | ms/op | 761190.915 | 12.309% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 8.056 | ms/op | 1525084.750 | 22.152% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 180.788 | ms/op | 28007836.000 | 20.876% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 2.116 | ms/op | 551043.429 | 21.469% |
