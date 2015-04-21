Although performance numbers should always be taken with a pinch of salt, this page collects some of our findings.

* Source-to-Emitter
One of the very first test cases on this topic tries to measure the message throughput for a very simple pipeline set up: read messages from a random event generator and pass it on to an emitter.

For this test case the event generator produces a fixed number of items. The emitter receives a [count-down latch](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/CountDownLatch.html) which is decremented for each incoming item. 

The test case can be found at _[MicroPipelineTest#test\_performance1()](https://github.com/ottogroup/SPQR/blob/master/spqr-micro-pipeline/src/test/java/com/ottogroup/bi/spqr/pipeline/MicroPipelineTest.java)