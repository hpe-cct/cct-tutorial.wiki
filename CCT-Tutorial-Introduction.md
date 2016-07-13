# Welcome to the cct-tutorial wiki!

## Introduction

The Cognitive Computing Toolkit, or "CCT" for short, is a software platform for developing autonomous, adaptive, massively-parallel applications that execute on digital, multi-core processors, such as GPUs, distributed across a local network. Its design is motivated by the need to process vast amounts of “rich” media in real time. It is designed to scale to millions of cores.

CCT differs from most other parallel programming paradigms (such as MPI, actors, transactional memory) by exposing the parallelism implicitly in the programming model rather than through explicit mechanisms and data structures. The model contains no threads, locks, message queues, critical sections, or races. It is a deterministic, massively-parallel programming model. It is also a declarative dataflow programming model, meaning that a Cog application describes the structure of the computation, not sequential actions. Since learning and adaptation (as opposed to hardwired feed-forward behavior) are prime objectives of CCT, this is both unavoidable and desirable.

While the CCT API simplifies GPU programming, often simple things can be restrictive. For those use cases where the CCT API does not allow the user to represent their model efficiently, CCT provides an escape: GPUOperators. The GPUOperator facility allows user’s Scala code to specify an operator at a low level that is closer to the OpenCL language that supports CCT’s intrinsic operators. Thus, for those users with knowledge of GPU memory and thread architectures, CCT offers expanded programming flexibility.

This wiki provides an informal tutorial about programming on CCT using a series of simple examples, most of which can be obtained from the cct-tutorial repository on GitHub. This wiki also discusses the CCT programming API at a high level.

The Download and Set Up wiki page (coming soon) explains how to install CCT on a single machine (or cluster?).

Is there access to the Scaladoc of the complete API?
