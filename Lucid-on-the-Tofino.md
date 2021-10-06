# Compiling to the Tofino

There are three steps to running a Lucid program on a Tofino switch or Tofino ASIC simulator: 

1. compile from Lucid to Tofino-P4; 

2. compile from Tofino-P4 to a Tofino binary; 

3. run the Tofino binary and a control plane on your Tofino switch or simulator. 

This section shows how to do all 3 steps for the simple example Lucid program ``/examples/p4/hello_world``.

First, to compile the ``hello_world`` example to P4, do: 

```
dpt % cd examples/p4/hello_world                                                    
hello_world % make                                                                  
```

This will generate a directory, ```examples/p4/hello_world```, with the following contents: 
- ``hello_world.dpt`` -- the Lucid source program.
- ``harness.p4`` -- the P4 program that uses the Lucid program. 
- ``DPT_harness.p4`` -- the P4 program with the compiled Lucid program inlined into it. 
- ``logs/`` -- various compiler log and analysis files. 
- ``hello_world.p4tapp`` -- a p4tapp project that includes ``DPT_harness.p4`` with additional scaffolding to compile and run on the Tofino. 


To compile this to the Tofino, there are two options. First, you can take the ``DPT_harness.p4`` file and compile it to the Tofino on your own, using your favorite scripts, etc. 

Alternately, you can use p4tapp to compile the generated project: 
```
jsonch@ubuntu:~/dpt/examples/p4/hello_world$ cd build/hello_world.p4tapp
jsonch@ubuntu:~/dpt/examples/p4/hello_world/build/hello_world.p4tapp$ make 
```

This will generate another build directory in ``hello_world.p4tapp`` with the output of the Tofino's compiler.

Using p4tapp, you can also run and test the compiled program on the Tofino ASIC simulator or an actual Tofino. 

For the ASIC simulator, open two terminal windows and ``cd`` to the p4tapp directory. e.g., for ``hello_world``, go to: ``dpt/examples/p4/hello_world/build/hello_world.p4tapp``

In the first window, set ``$SDE`` in your local version of the barefoot SDE and do ``make runsim``. 

This will use p4tapp to start the Tofino ASIC simulator, bf_switchd agent, and a Lucid-specific control plane. P4tapp can spool the output of all three processes to the terminal and also write the output to ``*.p4tapp/logs``. You can configure print and log settings in the ``p4tapp.json`` file. By default, the Lucid p4tapp template just prints output from the control script. 
```
jsonch@ubuntu:~/dpt/examples/p4/hello_world/build/hello_world.p4tapp$ make runsim
`./find_p4tapp.sh` . sim -r
using SDE from environment variable $SDE
---running target: sim---
[MAIN] >>> Running on Tofino simulator.
[MAIN] >>> creating 14 veth pairs (if they don't already exist)
[MAIN] >>> writing asic sim log to /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp/logs/asicSim.txt
[MAIN] >>> printing asic sim log? False
[MAIN] >>> . ./set_sde.bash; ./run_tofino_model.sh -p DPT_harness -c /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp/build/DPT_harness.conf -f /tmp/tmpfxcyzc4p
[MAIN] >>> Starting switchd...
[MAIN] >>> writing switchd sim log to /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp/logs/switchd.txt
[MAIN] >>> printing switchd log? False
[MAIN] >>> RUNNING COMMAND (from $SDE):. ./set_sde.bash; ./run_switchd.sh -c /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp/build/DPT_harness.conf
[MAIN] >>> Switchd startup complete.
[MAIN] >>> writing control log to /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp/logs/control.txt
[MAIN] >>> Starting controller
[MAIN] >>> RUNNING COMMAND: /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp//control/control.py -s /home/jsonch/bf_sde/bf-sde-9.2.0/ -i DPT_harness
[CONTROL] >>> NODELAY:
[CONTROL] >>> False
[CONTROL] >>> using $SDE in /home/jsonch/bf_sde/bf-sde-9.2.0/
[CONTROL] >>> Connecting to localhost port 7777 to check status on these devices: [0]
[CONTROL] >>> Waiting for device 0 to be ready
[CONTROL] >>> using BF python2 libs from: /home/jsonch/bf_sde/bf-sde-9.2.0//install/lib/python2.7/
[CONTROL] >>> WARNING: No route found for IPv6 destination :: (no default route?)
[CONTROL] >>> LOADED TM CLIENT MODULE
[CONTROL] >>> starting ControlManager for p4 program DPT_harness
[CONTROL] >>> setting up gRPC client interface...
[CONTROL] >>> binding to the P4 program (DPT_harness)...
[CONTROL] >>> INITIALIZED TM CLIENT
[CONTROL] >>> CONNECTED TO TM
[CONTROL] >>> platform type: SIMULATOR
[CONTROL] >>> grpc startup complete
[CONTROL] >>> setting up multicast to recirc group
[CONTROL] >>> mc id: 1066 ports: [196]
[CONTROL] >>> 

```

Once the control is running, use p4tapp to replay a test trace into the Tofino simulator: 

```
jsonch@ubuntu:~/dpt/examples/p4/hello_world/build/hello_world.p4tapp$ make pcaptestsim
`./find_p4tapp.sh` . sim -t
using SDE from environment variable $SDE
---trace replay test---
starting agents...
agents running ...
replaying trace...
[wire.py 196 196] wire from 196 --> 196
trace json: /media/psf/Home/Desktop/gits/dpt/examples/p4/hello_world/build/hello_world.p4tapp/trace.json
trace pcap: trace.pcap
tx veth: veth1
rx veth: veth1
----tcpreplay output----
Actual: 1 packets (170 bytes) sent in 0.000016 seconds
Rated: 10625000.0 Bps, 85.00 Mbps, 62500.00 pps
Flows: 1 flows, 62500.00 fps, 1 flow packets, 0 non-flow
Statistics for network device: veth1
        Successful packets:        1
        Failed packets:            0
        Truncated packets:         0
        Retried packets (ENOBUFS): 0
        Retried packets (EAGAIN):  0

----tcpreplay output----
tcpdump: listening on veth1, link-type EN10MB (Ethernet), capture size 262144 bytes
1 packet captured
2 packets received by filter
0 packets dropped by kernel

done replaying. exiting.
```

P4tApp starts a python script, ``wire.py`` to model the recirculation port with DPID 196. Then, it generates and replays the packet trace defined by ```*.p4tapp/trace.json``` into the tofino simulators veth interfaces. Finally, it writes the output of the tofino simulator to ``trace.pcap.out.pcap``. 

At this point, you can check the logs in ```*.p4tapp/asicSim.txt``` to see how the packet was processed by the switch. 

If you are on a physical tofino switch, you should be able to use `` `./find_p4tapp.sh` . hw -r`` to start switch_d and the control script without the ASIC simulator.

# P4 Harness programs
The Lucid compiler translates a Lucid program into P4 objects (e.g., tables, headers, parsers) that get inlined into a *p4 harness program*. The harness program is a P4-Tofino program that has been annotated with a few pragmas (7) to specify where the Lucid-generated objects should go. At the end of compilation, the Lucid compiler runs a linking phase that: 1) replaces the P4 pragmas with Lucid-generated objects and 2) slightly transforms the ingress pipeline. 

## P4 pragmas
To understand the pragmas used in a P4 harness program, its probably easiest to reference the harness program in the hello world example: ``dpt/examples/p4/hello_world/harness.p4``

Most pragmas are always put in the same spot in every program. In the future, we will extend the Lucid compiler to automatically insert these pragmas, but for now you have to do it manually. 

- ``@DPT_HEADERS`` -- Specifies where generated header definitions go. This can go at the top of the program. 

- ``@DPT_HEADER_INSTANCES`` and ``@DPT_METADATA_INSTANCES`` -- Specifies where generated header and metadata instances go in the header and metadata structs passed to ``Ingress``.  ``@DPT_HEADER_INSTANCES`` must be placed between the ethernet and ipv4 headers. For example, in ``hello_world/harness.p4``, we have:

```
struct header_t {
    ethernet_h ethernet;
    @DPT_HEADER_INSTANCES
    ipv4_h ip;
}
```
**Warning: Lucid currently expects the ingress header instance to be named ``hdr`` and the metadata instance to be named ``md``.**

- ``@DPT_PARSER`` -- Specifies where Lucid-generated parse objects go. Place this before your parser definitions.

- ``@DPT_OBJECTS`` -- Specifies where Lucid-generated tables and other P4 objects go. Place this at the beginning of your ingress block, before the ``apply`` block. 

- ``@DPT_EGRESS`` -- Specifies where Lucid's egress logic goes. Put this at the beginning of the egress apply block. 

- ``@DPT_DISPATCH`` -- Specifies where the tables that implement Lucid's event handlers go. This **must** be placed somewhere in the Ingress apply block that causes it to be executed on every packet. 

## Interacting with Lucid from P4

A P4 harness program interacts with a Lucid program by generating entry events (i.e., giving input to the Lucid program) and handling exit events (i.e., processing output from the Lucid program). 


**input** A P4 harness program provides input to Lucid by generating an entry event. This boils down to populating a compiler-generated *input event metadata instance* before the ``@DPT_DISPATCH`` pragma. 

**output** The generation of an exit event in a Lucid program populates a compiler-generated *output event metadata instance* that is accessible after the ``@DPT_DISPATCH`` pragma. 

In general, the metadata instance for an event ```myevent(myparam1, myparam2, ...)``` in Lucid are accesible in P4 as ``md.dpt_myevent``, with fields ``md.dpt_myevent.myparam1``, ``md.dpt_myevent.myparam2``, ``...``.

For example, in ``hello_world.dpt``, we have one entry event and one exit event: 
```
entry event pktin(int ip);
exit event continue(int ip);
``` 

In ``harness.p4``, we generate a ``pktin`` event and handle a ``continue`` event with: 
```
    action dispatch_setup(){
        md.dpt_pktin.ip = md.hdrcpy.src_addr;
        md.dptMeta.eventType = pktin;
    }
    action handle_dispatch_result() {
        hdr.ip.src_addr = md.dpt_continue.ip;
        ig_tm_md.ucast_egress_port  = TEST_OUT_PORT; 
    }
    apply {
        dispatch_setup();
        @DPT_DISPATCH
        handle_dispatch_result();
    }
```

**Notes:**

1. When we generate an entry event, we tell Lucid which event we are generating by setting ``md.dptMeta.eventType = pktin;``. ``pktin`` is a Lucid-generated event id constant, there is one such constant for every entry and exit event. 

2. When an exit event is generated, the Lucid code sets ``md.dptMeta.exitEventType`` to the exit event's id. If there are more than 1 type of exit event, the P4 program should use this field and the event id constants to determine which event has been generated. 

# P4tapp projects
**TODO**
This section gives more details on how to customize a P4tapp project. This is not strictly necessary to use a Lucid program, but (in my experience) makes it easier. 

# Lucid compiler bugs and limitations

Here is a subset of known bugs and limitations. All of these things are being worked on.

- Delayed and remote events have not yet been rolled back into the compiler. 

- Complex expressions with multiple terms are not broken down in an efficient way. For example, ``int x = a + b + c + d;`` will compile to a sequence of instructions that takes 3 stages: 
```
int tmp1 = a + b; 
int tmp2 = tmp1 + c;
int a = tmp2 + d;
```
This should actually be compiled to something that takes two stages: 
```
int tmp1 = a + b; 
int tmp2 = c + d;
int a = tmp1 + tmp2;
```

- Function calls and branching on complicated expressions has not been thoroughly tested. Significant use of these abstractions might produce produce buggy or inefficient code. 

- Booleans are not completely implemented and probably somewhat buggy. If you are trying to compile a prototype to P4, life will be easier if you just use integer 0/1 values instead of booleans. 

- The ``match`` and ``printf`` statements have not yet been implemented in the compiler backend. Match is high priority. Printfs are simply ignored by the compiler. 

- Using global objects or functions as an argument of an event or function has not been tested and may not work. 
