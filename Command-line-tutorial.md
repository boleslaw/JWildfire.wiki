#Command line tutorial #
* In the unzipped/root directory, run java with lib and . in the classpath

```bash
java -Djava.ext.dirs=.:lib org.jwildfire.create.tina.batch.HeadlessBatchRendererController
Please include the following parameters: 
	filename,height,width,quality,[optional:rng]
Example: HeadlessBatchRendererController file1.flame,1024,1280,2000
Example: HeadlessBatchRendererController file1.flame,1024,1280,2000,ZIGGURAT
You Passed: []
```

* Example, assume you have 2 flames in /dev/shm
```bash
java -Djava.ext.dirs=.:lib org.jwildfire.create.tina.batch.HeadlessBatchRendererController "/dev/shm" 1024 1280 50
file: test2.png
file: test1.png
Done
7058 ms
```

From this one can conceive creating a web service that 
* Takes flame xml posts and stores them in some directory
* At some point later provides the resulting image for download
* Some pool of hosts distributes the workload via a round robin vip.

(perhaps in a datacenter or cloud or a host with more memory/compute)
