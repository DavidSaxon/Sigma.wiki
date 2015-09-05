### Components of Sigma:

- Wrappers around existing build system(s) (CMake)
- To do lists
- Git Integration (and versioning records)
- Performance monitoring
- Code/Project visualisation
- Documentation linking to code run-time

### Requirements:

 - Inspect and modify program run-time
    - Monitor timed intervals
    - Monitor memory usage
    - Modify run-time variables
    - Communicate over socket? (boost asio?)
    
 - Hooks for embedding in other software
    - e.g. Omicron Dev Kit
    - Use Qt
    - Persistent mode which means it can stay open even after run-time has completed


### Libraries:

 - ChaosCore
 - Boost
 - Qt 