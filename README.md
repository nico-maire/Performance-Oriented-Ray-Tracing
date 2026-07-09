# Performance-Oriented Ray Tracing

## Title & Description

A high-performance, from-scratch 3D Ray Tracing engine written in modern C++. The primary goal of this project is to explore and implement advanced performance optimizations, spatial partitioning, and parallel computing techniques to accelerate the rendering equation.

Instead of relying on external rendering APIs, this engine implements its own core mathematics, ray-object intersections, and image output generation to serve as an empirical laboratory for High-Performance Computing (HPC).

## Architecture & Technical Implementation

The system is divided into modular components to cleanly separate the mathematical core from the parallelization logic and the benchmarking harness:

* **Core Mathematics & Utilities**:


* Custom, low-overhead algebraic structures (`vec3.hpp`) and random number generation (`random.hpp`, `random_par.hpp`).


* Custom `Ray` and `Camera` abstractions with dynamic viewport computations (`camera.hpp`, `camera_viewport.hpp`).




* **Acceleration Data Structures (Spatial Partitioning)**:


* **BVH (Bounding Volume Hierarchy)**: Implemented in `bvh.hpp` and `bvh.cpp` to reduce intersection test complexity from $O(N)$ to $O(\log N)$.


* **AABB (Axis-Aligned Bounding Boxes)**: Efficient bounding box logic (`aabb.hpp`) to encapsulate scene objects and materials (`object.hpp`, `material.hpp`).




* **Rendering & Output Pipeline**:


* A decoupled `RenderingEngine` and `Renderer` that manages scanlines and pixel sampling.


* Custom `PPM_Writer` (`ppm_writer.hpp`, `ppm_writer.cpp`) to generate uncompressed `.ppm` image files directly from the raw color matrices (`raw_image.hpp`), avoiding third-party image processing overhead.




* **Input & Configuration Parsing**:


* `SceneParser` and `ConfigParser` to dynamically load complex 3D environments (`res/scene_scripts/`) and rendering parameters (`res/config_scripts/`) at runtime.





## Performance Optimizations & HPC Integration

This engine is built to scale across multiple cores and compute nodes:

* **Parallel Execution (`par/`)**: A dedicated parallel implementation (`image_par.cpp`, `image_par.hpp`) designed to distribute the rendering workload efficiently.


* **HPC Cluster Ready**: Includes SLURM deployment templates (`slurm_template.sh`) and remote execution scripts (`build.sh`, `run-test-jd.sh`) for testing scalability on supercomputing clusters.


* **Automated Profiling**: Integrated Valgrind support (`valgrind.sh`) for memory leak detection and profiling.


* **Data Analysis Pipeline**: A Python-based analysis suite (`analyze_best.py`, `compare.py`, `validate_pipeline.py`) that extracts execution times (`extract_time.py`) and plots speedup, execution time, and energy consumption graphs (`grafica_speedup.png`, `grafica_tiempo.png`, `energia_renderizado.png`).



## Directory Structure

* `common/`: Core ray tracing engine, math utilities, BVH, and parsers.


* `par/`: Parallelized rendering implementations.


* `res/`: Scene configuration scripts (`scene1.txt` - `scene5.txt`) and engine parameters.


* `scripts/`: Python analytics, deployment, generation, and remote SLURM scripts.


* `utcommon/` & `utpar/`: Comprehensive Unit Testing suites (`test_camera.cpp`, `test_bvh.cpp`, `test_renderer.cpp`, etc.).


* `docs/` & `memoria/`: Academic reports (Typst/LaTeX), spreadsheets, and generated performance graphs.



## Tech Stack

* **Language**: C++ (Compiled with CMake / Make).


* **Build System**: `CMake` with `CMakePresets.json` for reproducible builds.


* **Testing**: C++ Unit Tests (`utcommon` and `utpar`).


* **Tooling**: `.devcontainer` for isolated VS Code environments, `.clang-format` and `.clang-tidy` for static analysis and code consistency.


* **Data Analysis**: Python 3 (Pandas/Matplotlib) for processing `results_scalability.csv` and `results_optimization.csv`.



## Installation & Usage

1. **Clone the repository:**

```bash
git clone https://github.com/nico-maire/Performance-Oriented-Ray-Tracing.git
cd Performance-Oriented-Ray-Tracing

```

2. **Environment Setup (Optional but recommended):**
Open the project in VS Code and use the provided Devcontainer (`.devcontainer/Dockerfile`) to ensure all C++ compilers, CMake, and Python dependencies are installed.


3. **Build the project:**

```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build .

```

*(Note: Always build in `Release` mode to enable compiler optimizations necessary for accurate performance profiling).*

4. **Run the Ray Tracer:**

```bash
# Example execution using a provided config and scene script
./raytracer ../res/config_scripts/config1.txt ../res/scene_scripts/scene1.txt

```

5. **Run Unit Tests:**

```bash
# Execute the testing suites
./utcommon_tests
./utpar_tests

```

6. **Generate Performance Analytics:**

```bash
# Run the Python analysis pipeline to generate speedup and time graphs
python3 ../scripts/analysis/analyze_best.py

```
