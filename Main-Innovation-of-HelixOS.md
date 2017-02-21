Eliminating zero day attacks based on rootkits.
We changed the architecture of the Operating System, in such a way that there is no super user that can do anything! No user with capabilities like root in linux/unix or administrator in windows exisits.  This is something unique to HelixOS. 

To achieve this, we significantly limited the power of root in HelixOS. In this way, if anyone manages to hack HelixOS and achieve root, he won't be able to do too much on the system. 
The core idea is that the super user is actually not required for the average user, nor for normal use of the system. It is a relic from Linux and Unix systems, which required a super user to maintain a server, and allow a sys admin to fix system errors remotely. It is not needed for the daily usage - as evidence mobile devices are sold without this capability being provided to the end user, but the ROOT user is there, lurking under the surface, and allowing any rootkit to exploit it, and via it gain full control of the device. This is actually the root cause for insecurity of Android based systems (and other OSs as well).

Eliminating super user automatically blocks zero day attacks based on rootkits. We did the first step in this direction, by limiting user impersonation to the bare minimum required for normal system operation.

# **Main protected asset**
Business data stored on the device.

