# Performance Trend Report

- Generated: `2026-11-23T10:05:29.664373088Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.5`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.536 | ms/op | 87552.874 | -11.864% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.096 | ms/op | 176344.157 | 22.149% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.231 | ms/op | 101152.377 | -10.612% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.134 | ms/op | 85896.219 | 22.356% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.001 | ms/op | 88.002 | 43.637% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.316 | ms/op | 852968.515 | 52.955% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 5.577 | ms/op | 14287577.067 | 29.177% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.105 | ms/op | 346656.170 | 54.150% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 15.067 | ms/op | 2346072.000 | 16.783% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 370.339 | ms/op | 48115288.000 | 16.777% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 3.835 | ms/op | 761238.182 | 16.388% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 6.595 | ms/op | 1525082.737 | 27.873% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 149.564 | ms/op | 28007836.000 | 26.132% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 1.742 | ms/op | 551024.833 | 21.634% |
