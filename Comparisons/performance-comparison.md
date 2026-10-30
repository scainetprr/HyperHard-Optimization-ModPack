## Performance Comparison

| Metric | Hydra (v1.2.4) | Keo Optimized | Notes |
|--------|----------------|---------------|-------|
| FPS (empty world) | 330 | 564 | Measured by user on same hardware
| FPS after tweaks (target) | ~560 | 564 | Expected after applying optimizations
| Render Distance | 6 chunks (desired) | 8 chunks (default) | Hydra configured to 6
| Entity Shadows | Disabled | Enabled | Disabled to improve performance
| Particles | Minimal | Minimal | Both set to minimal
| Graphics | FAST | FAST | Same preset
| Max FPS | 260 (unlimited) | 260 | Both capped at 260 during testing
