Welcome to the SPQR wiki! You will find an in-depth project documentation accompanied by a set of tutorials revealing the ease of using SPQR in real-time streaming context. 

## From ASAP to SPQR
The first version of SPQR ("spooker") was released under the acronym _ASAP_. Due to trademark issues it was later changed. From a technical perspective changing the name came along with some simplifications when it comes to pipeline setup. A number of generalization attempts were removed to simplify and speed up the use of SPQR in different context. 

For example, the mailbox is not a [pipeline component](https://github.com/ottogroup/SPQR/wiki/SPQR-component-annotation) anymore that may be replaced by customized implementation on the fly but now uses the only available implementation based on [chronicles](https://github.com/OpenHFT/Java-Chronicle). Although it restricts flexibility it reduces complexity and leads to faster deployment processes. 

## Entry point
As an introduction to SPQR we recommend reading about the event processing paradigm that the framework follows: [pipelines](https://github.com/ottogroup/SPQR/wiki/Pipelines). You will learn about [micro pipelines](https://github.com/ottogroup/SPQR/wiki/Micro-Pipeline), [macro pipelines](https://github.com/ottogroup/SPQR/wiki/Macro-Pipeline), [data sources](https://github.com/ottogroup/SPQR/wiki/Source), [operators](https://github.com/ottogroup/SPQR/wiki/Operator) and [emitters](https://github.com/ottogroup/SPQR/wiki/Emitter).

If you want to start immediately, the [build and deployment instructions](https://github.com/ottogroup/SPQR/wiki/Build-and-Deployment-instructions) will guide you the way ;-)

## Performance
If you are interested in some performance numbers, please check out our [dedicated page](https://github.com/ottogroup/SPQR/wiki/Performance) which provides a little overview on numbers,