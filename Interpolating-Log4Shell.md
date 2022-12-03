## eLogJ

extended Log4j is a tool that essentially allows for detection and prevention of the Log4Shell attack. It was developed around a un-secure logger that logged information directly from the HTTP header field (`X-Api-Version`) without any type of data sanitisation or pre-processing. In order to trace sufficient information to be able to detect the Log4Shell attack, tracing programs were needed in strategic positions to provide run-time detection. 
<br><br>
eLogJ is thus composed of two separate eBPF programs working in unison to analyse the current _state_ of the network activity and adapt according to user-defined rule-sets considering the paradigm of the Log4Shell attack. _State_ is maintained using eBPF maps, which are essentially generic storage units of different types for sharing data between the kernel and user space. Although these units are useful, they can easily be tampered with since eBPF provides direct communication from any space regardless of the map type. This is why a eBPF Linux Security Module program was also added, to verify data structure integrity and block malicious intervention, such as, deleting a eBPF map during run-time.

The following page will dissect eLogJ as a whole. 

## Inbound traffic

## Outbound traffic

## eBPF maps

## LSM

<br>
Ref:<br>
[1] => https://docs.kernel.org/bpf/maps.html<br>