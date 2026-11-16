# Performance Trend Report

- Generated: `2026-11-16T08:50:22.440317023Z`
- JVM: `OpenJDK 64-Bit Server VM`
- JDK: `25.0.5`
- JVM args: `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --enable-native-access=ALL-UNNAMED -Xms1g -Xmx1g -XX:+UseG1GC -Dfile.encoding=UTF-8 -Dconsole.encoding=UTF-8 -Dlogback.configurationFile=/home/runner/work/CloudSim-Benchmark/CloudSim-Benchmark/src/main/resources/cloudsim-benchmark-logback.xml`
- GC profiler: `gc`

| Benchmark | Mode | Score | Unit | Allocation/op | Delta vs baseline |
| :--- | :--- | ---: | :--- | ---: | ---: |
| batchMetaheuristicSchedule [algorithm=GWO, cloudletCount=100] | avgt | 0.608 | ms/op | 87552.990 | -1.205% |
| batchMetaheuristicSchedule [algorithm=HHO, cloudletCount=100] | avgt | 0.079 | ms/op | 176176.129 | -32.734% |
| batchMetaheuristicSchedule [algorithm=PSO, cloudletCount=100] | avgt | 0.259 | ms/op | 101152.421 | -15.466% |
| batchMetaheuristicSchedule [algorithm=WOA, cloudletCount=100] | avgt | 0.110 | ms/op | 85896.179 | -34.542% |
| objectiveFunctionCalculate [cloudletCount=1000] | avgt | 0.001 | ms/op | 88.002 | -39.644% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=100] | avgt | 0.207 | ms/op | 852968.337 | -49.429% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=500] | avgt | 4.317 | ms/op | 14301550.915 | -37.499% |
| realtimeSchedule [algorithm=MIN_LOAD, cloudletCount=50] | avgt | 0.068 | ms/op | 346680.111 | -46.324% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=100] | avgt | 12.901 | ms/op | 2345940.400 | -29.327% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=500] | avgt | 317.134 | ms/op | 48115288.000 | -25.895% |
| realtimeSchedule [algorithm=PSO_REALTIME, cloudletCount=50] | avgt | 3.295 | ms/op | 761093.368 | -23.013% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=100] | avgt | 5.158 | ms/op | 1525080.327 | -34.619% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=500] | avgt | 118.578 | ms/op | 28007768.000 | -33.767% |
| realtimeSchedule [algorithm=WOA_REALTIME, cloudletCount=50] | avgt | 1.432 | ms/op | 551018.331 | -32.305% |
