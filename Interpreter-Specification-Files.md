An interpreter specification file is a json file containing information for configuring and running instances of the interpreter. This page documents and explains each of the possible fields.

## Top-level Fields
The specification file should consist of a single json object, with entries drawn from the fields below. All fields listed here are optional, except for "max time" and "events". Any fields not listed here will be silently ignored.

### "switches"
An integer representing the number of switches in the network. Switches are numbered from 0 (inclusive) to this value (exclusive). The default value is 1.

### "max time" 
The maximum number of steps the interpreter should take. Required field.

### "externs" 
A json object with one field for each `extern` value in the network. The value for that field should be a list of **lucid values** (see below), with one entry for each switch in the network. The first entry will be the value for switch 0, the second for switch 1, etc.

### "events"
A list of **lucid events** (see below). These events will be generated during simulation at the time given by their `timestamp` field. Note that if a timestamp field for an event is not specified, it will default to the 0 (for the first entry), or to the timestamp of the previous event plus the value of `default input gap` (for all other entries).

### "default input gap"
An integer representing how much time should pass between consecutive input events if no timestamp field is specified. Note that this has no effect during simulation, merely when generating the events in the "events" list above. The default value is 0.

### "generate delay"
An integer representing the amount of time it takes to generates an event. During simulation, events which are generated with a delay of less than this value will only appear after this amount of time has passed. Events with a delay field larger than this value are unaffected. The default value is 600 (this is a good approximation of the actual Tofino's delay).

### "propagate delay"
The same as "generate delay", but for events generated at other switches. Not currently implemented; we currently use "generate delay" for both.

### "random delay range"
An integer representing the maximum amount of random delay to add to generated packets. A random integer from 0 (inclusive) to this number (exclusive) will be added to the delay of every packet when it is generated. The default value is 1 (i.e. no randomization).

### "random propagate range"
The same as "random delay range", but for events generated at other switches. Not currently implemented; we use "random delay range" for both.

### "random seed"
A seed for the random number generator. If none is provided, the simulator will generate one based on the current time.

### "python path"
A path to your Python installation's `libpython3.*.dylib` file, e.g. `"/Users/[you]/opt/anaconda3/lib/libpython3.9.dylib"`. Lucid will attempt to locate this file automatically, so this field is only required if it fails to do so.

## Lucid Values
Currently, three types of lucid values can be represented as json values:
* Integers (of any size) are represented by regular json integers
* Booleans are represented by regular json booleans
* Multicast groups are represented by lists of integers

## Lucid events
The specification of an event in json is an object with the following fields:

### "name"
A string containing the name of the event to generate. Required field.

### "args"
A list of *lucid values* containing the arguments to the event. Required field.

### "timestamp"
An integer representing the time this event should appear. Note that these events are not "generated", and thus are not subject to generation delay or random delays. If this field is omitted, it defaults to the timestamp of the previous entry in the event list plus the value of "default input gap" (or to 0, for the first entry in the list).

### "locations"
A list of integers representing the switches this event should appear at. The default value is [0] (i.e. it appears only at switch 0).
