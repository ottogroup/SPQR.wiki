Direct response operators process data on a _per message_ base. They are called from a surrounding [runtime environment](https://github.com/ottogroup/SPQR/wiki/Direct-Response-Operator-Runtime-Environment) for each incoming [message](https://github.com/ottogroup/SPQR/wiki/Streaming-Data-Message), process its contents and return zero or _n_ results.

Typically, direct response operators are used to filter data streams or enhance contained messages by replacing, reformatting or adding attributes. 

To provide custom operators, each implementation must comply with the [DirectResponseOperator](https://github.com/ottogroup/SPQR/blob/master/spqr-base/src/main/java/com/ottogroup/bi/spqr/pipeline/component/operator/DirectResponseOperator.java) interface.

To learn how to build your own direct response operator, please follow the steps as described in the linked [tutorial](https://github.com/ottogroup/SPQR/wiki/Build-your-own-SPQR-Operator-(direct-response)).