# Prompts

## Data-oriented design

> Audit this codebase's performance through the lens of data-oriented design. Find the hot paths and the data they touch, then redesign them around how that data is laid out and accessed: contiguous memory, fewer pointers and allocations, data grouped by how it is used together rather than by which object owns it. Measure before and after each change, and keep only what is faster.

Adapted from [Jarred Sumner on X](https://x.com/jarredsumner/status/2117037940031496252)

## Structure of arrays

> Find the places in this codebase where hot loops walk a collection of structs or objects but only touch a few of their fields. For each one, decide whether a structure of arrays would beat the current array of structures, convert the ones where it would, and benchmark each conversion. Keep only what is faster.

Adapted from [Jarred Sumner on X](https://x.com/jarredsumner/status/2117037940031496252)
