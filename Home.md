# TODO

## Minimum Viable Product for first release
- [x] Kernels calculated in EDKnrc (water, up to 6 MeV)
- [x] Two-source model
- [x] Fluence calculation
- [x] TERMA calculation
- [x] Voxel blocking (Jaws, MLC)
- [x] Varian Millennium 120 MLC
- [ ] Off-axis softening
- [x] Ray-marching convolution
- [x] No-tilt approximation
- [x] CUDA functions for hot code
- [x] Python bindings for CUDA functions
- [ ] Load RT plan files (RayStation)
- [ ] 3DCRT (Performance: < 5s per beam on RTX3080)
- [ ] VMAT (Performance: < 3min per beam on RTX3080)
- [ ] Varian Enhanced Dynamic Wedge
- [ ] TrueBeam 6MV model (WFF)
- [ ] TrueBeam 6MV model (FFF)
- [x] Load CT and structure set from file
- [x] Load CT Number to Mass Density LUT
- [ ] Orientation: Head First Supine
- [x] Apply density overrides
- [x] Mask calculation with External/Support structures
- [x] TERMA calculation masking
- [ ] Clean overall control (module level)
- [ ] Command line runner
- [ ] Write dose to RT dose file
- [ ] Robust logging
- [ ] Decent unit test coverage
- [ ] CUDA error handlers
- [ ] CUDA profiling
- [ ] Sphinx/Doxygen docs (readthedocs.io)


## Future Version Features
- [ ] Kernel tilting
- [ ] Kernel hardening (precomputed kernels)
- [ ] Material specific kernels (water, lung, bone)
- [ ] Electron contamination
- [ ] DDA for voxel tracing
- [ ] Cumulative vs. Differential kernel definition
- [ ] Adaptive dose interpolation
- [ ] Smarter handling of structure border voxels
- [ ] Max energy 10 MeV
- [ ] Varian HD120 MLC
- [ ] Couch rotations
- [ ] Feet first, prone, etc.
- [ ] Load RT plan files (Eclipse/Monaco/Precision/etc.)
- [ ] Model optimisation helpers
- [ ] Radixact
- [ ] Elekta
- [ ] Varian Halcyon
