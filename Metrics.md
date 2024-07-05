A metric identifies one specific measurand<sup>[[1]](#vim)</sup> that is repeatedly measured over time. A specific metric shall not be provided by two different sources.

## Selecting good metric names

Metrics have a unique name which is composed of fragments separated by dots (`.`).
While there is no rigid specification for metric names, each fragment should be self-descriptive.
Components of multiple metrics form a tree, presenting a hierarchy with the first component containing the largest set of metrics.
Typically, the last fragment specifies a measured quantity, where the others specify a system component or location.
> The measured quantity is a property of a phenomenon, body, or substance, where the property has a magnitude that can be expressed as a number and a reference.<sup>[[1]](#vim)</sup>

While fragments should be concise if possible, `snake_case` should be used if multiple words are necessary for a single fragment.
An example name would be `elab.ariel.package0.dram.power`, where `elab` is the name of a laboratory, `ariel` a hostname, `package0` for the first socket, `dram` for the memory within the socket, and `power` is the measured quantity.
The hierarchy in the naming, allows to easily refer to a set of metrics, e.g. all metrics for `elab.ariel`.

Metric names can contain all alphanumerical characters and some others.
Invalid characters are `/`, `\`, ` ` (space), `*`, and `#`.
The metric name must not be longer than 255 bytes.
While a larger set of names are still valid choices, a good metric name should match the following regular expression:

```
([a-zA-Z][a-zA-Z0-9_]+\.)+[a-zA-Z][a-zA-Z0-9_]+
```

Examples for good names are:
 - elab.ariel.power
 - elab.ariel.package0.dram.current
 - taurus.taurusi4101.package0.power
 
Of course there are exceptions.
Sometimes it can be helpful to add a modifying postfix, e.g. for different variants of the same quantity, e.g. wideband measurement.

<sup><a name="vim">[1]</a> [Manual (vim) International vocabulary of metrology - Basic and general concepts and associated terms (VIM)](https://jcgm.bipm.org/vim/en/index.html) Vocabulaire international de metrologie - Concepts fondamentaux et generaux et termes associes (VIM), JCGM, JCGM, 2012</sup>