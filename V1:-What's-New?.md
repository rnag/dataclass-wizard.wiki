The upcoming major release, **V1**, is a complete, ground-up rewrite of the Dataclass Wizard's core logic. This release addresses critical inefficiencies and simplifies the library’s usage while making the documentation easier to follow and understand. The overarching goal of V1 is to optimize how the library processes data, enhance performance and provide a more intuitive and "magical" experience for users.  

## Current Issues in Dataclass Wizard  

There are several inefficiencies and flaws in how the current version of Dataclass Wizard works, particularly in deserialization:  

1. **Deserialization Process**  
   Currently, deserialization iterates over the keys of the JSON object (`o`) rather than the fields of the target dataclass. This approach is flawed because:  
   - **Key Count Mismatch**: The number of keys in a JSON object is often greater than or equal to the number of fields defined in the dataclass. Iterating over the dataclass fields would be inherently more efficient since the expected keys are predefined.  
   - **Missed Optimizations**: By knowing the dataclass fields upfront, several optimizations can be implemented during class instantiation.  

2. **Serialization**  
   While the serialization process in the current version works, there are areas for improvement. Updates for this will be revealed as development progresses.  

## Improvements in `V1`  

The `V1` rewrite introduces numerous optimizations and architectural changes to address these issues:  

1. **Iterating Over Dataclass Fields**  
   Instead of looping over JSON keys, `V1` now iterates directly over the fields defined in the dataclass. This change provides several advantages:  
   - **Reduced Operations**: Since the dataclass fields are predefined, unnecessary runtime checks and iterations are eliminated.  
   - **Eliminates Mapping Overhead**: No need for runtime dictionaries to map fields to parsers. All mappings are determined at class generation time, reducing memory and execution overhead.  

2. **Code Generation for Parsing**  
   The new version dynamically generates parsing functions for each field based on its type annotations. This eliminates the need for multiple `@dataclass`-decorated classes to extend generic parser classes. The result is cleaner, leaner, and faster code.  

3. **Positional Argument Support**  
   With `V1`, the Dataclass Wizard shifts gear to pass positional arguments (when possible) to a dataclass’s `__init__` method during instantiation. This approach significantly speeds up class creation and improves the overall performance of the `from_dict` function.  

4. **Memory and Execution Efficiency**  
   By leveraging precomputed field mappings and type-specific parsers, `V1` reduces runtime overhead and speeds up deserialization end to end. This makes the library faster, more lightweight, and scalable for larger datasets.  

## Long-Term Goals  

While `V1` currently focuses on improving deserialization, work is underway to bring similar optimizations to the serialization process. The goal is to maintain the same level of simplicity and intuitiveness for users while optimizing performance.  

## Why `V1` Is a Game-Changer  

The existing version of Dataclass Wizard has several inefficiencies that make usage less optimal and can lead to slower execution times. With `V1`, these issues are resolved, and the library is reimagined for better performance, usability, and clarity. The new release simplifies the de/serialization process while preserving the flexibility and ease of use that Dataclass Wizard is known for.  

In short, `V1` represents a significant leap forward in both performance and design, setting a strong foundation for future development.  

## Performance Improvements

The upcoming major release, `v1`, will deliver significantly improved performance in both serialization and deserialization.

Based on personal tests and benchmarks, the `v1` configuration makes Dataclass Wizard approximately **2x faster** than `pydantic`! It also positions Dataclass Wizard alongside other high-performance serialization libraries in Python.

The minor release [`v0.33.0`] offers `v1` opt-in (optimizing **de-serialization only** at this point).

> [!TIP]
> Not all features are fully supported just yet -- see [Progress Overview](https://github.com/rnag/dataclass-wizard/wiki/V1:-Progress-Overview) for completed work so far.


[`v0.33.0`]: https://pypi.org/project/dataclass-wizard/0.33.0/