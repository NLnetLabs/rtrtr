##############
 Threat Model
##############

RTRTR is an RPKI data proxy, designed to collect Validated ROA Payloads,
Validated ASPA Payloads, and Validated BGPsec payloads from one or more
sources in multiple formats and dispatch it onwards. It provides the
means to implement multiple distribution architectures for RPKI such as
centralised RPKI validators that dispatch data to local caching RTR servers.

RTRTR receives data from trusted data sources (e.g. a Routinator instance)
and passes it on to other trusted devices (e.g. a router). The data RTRTR
retrieves are trusted.

We have created a threat model for RTRTR [#f1]_, where we outline the
assumptions of the system that RTRTR runs on, and the guarantees
RTRTR provides given that those assumptions are met. The model concludes
with a description of threats posed by adversaries with different
capabilities.

*********************************
 Goals, Assumptions & Guarantees
*********************************

RTRTR should:

-  be able to provide complete, non-malformed, validated payloads to routers
   for data thus retrieved, provided that the input data is not malformed.

-  keep resource (memory, file system, etc.) consumption within reasonable
   bounds.

General assumptions:

-  The user uses an authentic copy of RTRTR.
-  RTRTR runs unpriviliged and sandboxed using the provided `systemd.service file <https://github.com/NLnetLabs/rtrtr/blob/main/pkg/common/rtrtr.rtrtr.service>`_
   (or an equivalent you provide).
-  RTRTR is only used with trusted data sources.
-  An adversary does not have administrative control over the host system
   RTRTR runs on.
-  Advances in cryptoanalytic attacks against the cryptographic primitives
   used by the RPKI (i.e. RTR-TLS or RTR over SSH) have not occurred.

RTRTR guarantees the following:

-  When the payload source is set up in a reasonable manner, data and
   updates from payload sources will be processed by RTRTR and transported
   to the targets in a reasonable time.

*******************************
 What an adversary can achieve
*******************************

With the aforementioned assumptions and guarantees in mind, the following are
examples of things an adversary with various capabilities can achieve.

An adversary with control over one or more of the payload data sources could:

-  Provide malformed data to RTRTR to stop it from operating correctly,
   provide malformed data to the router, or otherwise disrupt routing operations.

An adversary with network access on-path between one of the payload data
sources and RTRTR could:

-  In the case of RTR without TLS or JSON over HTTP: craft arbitrary RTR
   responses, provide malformed data to RTRTR, and disrupt routing operations,
-  In the case of RTR-TLS or JSON over HTTPS: disrupt the flow of data to
   RTRTR, leading to RTRTR using potentially stale data and serving that to
   the targets.

An adversary with network access on-path between RTRTR and one of the
targets could:

-  In the case of RTR without TLS: craft arbitrary RTR responses, provide
   malformed data to routers, and disrupt routing operations,
-  In the case of RTR-TLS: disrupt the data flow to the target, leading
   to the usage of potentially stale data by the target.

***********************************
 Example violations of assumptions
***********************************

The following are examples of the implications associated with violating some
of the aforementioned assumptions.

An adversary who compromises the host system could:

-  stop, modify, and manipulate RTRTR,
-  modify the RTRTR configuration,
-  add, modify or remove sources, thus allowing for injection or removal
   of valid RPKI payloads,
-  bypass RTRTR and provide incorrect data as validated RPKI payload to
   routers.

.. rubric:: Footnotes

.. [#f1]

   Based on the `threat model for restic
   <https://github.com/restic/restic/blob/master/doc/design.rst#threat-model>`_.
