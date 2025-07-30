# 🏍️ PSO Raceline Optimizer (Unity/C#)

This module implements a **Particle Swarm Optimization (PSO)** algorithm to compute an optimized racing line for a closed race track. The goal is to minimize a cost function that evaluates the path's **distance**, **smoothness**, and **cornering strategy**, while keeping the line within the track boundaries.

---

## ✨ Core Concepts

**Particle Swarm Optimization (PSO)** is a population-based metaheuristic inspired by the movement of flocks or swarms. In this context, each "particle" represents a candidate racing line encoded as a list of floating-point ratios between the inner and outer boundaries of the track.

Each ratio defines a point on the track:

```csharp
Vector2.Lerp(track[i].inner, track[i].outer, ratio)
```

Particles iteratively adjust their positions (ratios) based on:

- Their own best-known solution (cognitive component),
- The global best-known solution (social component),
- Their previous velocity (inertia).

---

## ⚙️ Constructor Parameters

```csharp
public PSO(
    float smoothnessWeight = 10f,
    float distanceWeight = 0f,
    float racingBiasWeight = 0.21f,
    float inertiaStart = 0.6f,
    float inertiaEnd = 0.1f,
    float cognitiveWeight = 1.7f,
    float socialWeight = 1.7f,
    float maxVelocity = 0.01f,
    int patience = 1000
)
```

| Parameter                     | Purpose                                           |
| ----------------------------- | ------------------------------------------------- |
| `smoothnessWeight`            | Penalizes sharp turns by adding curvature cost    |
| `distanceWeight`              | Encourages shorter overall raceline length        |
| `racingBiasWeight`            | Encourages biasing line based on upcoming corners |
| `inertiaStart` / `inertiaEnd` | Control PSO inertia decay over time               |
| `cognitiveWeight`             | Influence of particle’s personal best             |
| `socialWeight`                | Influence of global best                          |
| `maxVelocity`                 | Limits change in particle position per step       |
| `patience`                    | Controls early stopping                           |

---

## 🧠 Cost Function

The optimizer minimizes a weighted sum of:

- **Distance Cost**: Total length of the raceline
- **Smoothness Cost**: Penalizes large curvature angles between segments
- **Cornering Cost**: Rewards positioning on the ideal side of the track depending on corner direction (inside/outside biasing)

```csharp
cost = distanceCost * distanceWeight
     + corneringCost * racingBiasWeight
     + smoothnessCost * smoothnessWeight;
```

---

## 🚀 Key Methods

### `float[] Optimize(...)`

Runs the full PSO loop to find the optimal ratio values.

```csharp
var bestRatios = pso.Optimize(trackSegments, corners);
```

Includes enhancements:

- Periodic reset of the worst particle
- Perturbation of stagnating particles
- Early stopping based on recent improvement trends

---

### `List<Vector2> GenerateRaceline(...)`

Constructs the final raceline using the optimized ratios.

```csharp
List<Vector2> raceline = pso.GenerateRaceline(track, bestRatios);
```

Adds loop closure to ensure the last point connects to the first.

---

### `List<Vector2> SmoothRaceline(...)`

Refines the raceline using midpoint interpolation for improved visual smoothness.

---

### `List<Vector2> ClampToTrack(...)`

Ensures all raceline points lie within track boundaries by projecting them onto the segment between inner and outer borders.

---

## 🧪 Example Usage

```csharp
var pso = new PSO(smoothnessWeight: 10f, distanceWeight: 0f, racingBiasWeight: 2.1f);
var bestRatios = pso.Optimize(track, corners, cornerTrack);
var rawLine = pso.GenerateRaceline(track, bestRatios);
var smoothed = pso.SmoothRaceline(rawLine, iterations: 2);
var finalLine = pso.ClampToTrack(track, smoothed);
```

Try to use interface class instead of directly calling.

---

## 📂 Running the Optimizer

The `Program.cs` entry point lets you run PSO on `.bin` track files located in the `Input` directory. The executable will prompt you to select a file or run all:

```plaintext
Select a .bin file to process:
1: Track1.bin
2: Track2.bin
3: Run all files
Enter your choice (1 to 3):
```

For each selected file:

- It calls `PSOInterface.Run(...)` to generate an optimized raceline.
- The output is saved under `Output/<TrackName>/<TrackName>.bin`.
- A debug image is generated using `EdgeDataVisualizer.DrawEdgesToImage(...)`.

Make sure the `Input` folder contains valid `.bin` files.

---

## 📌 Notes

- `CornerDetector.CornerSegment` is used to determine corner directions and severities.
- The raceline is optimized as a loop — the first and last positions are kept in sync.
- Anti-stagnation logic ensures exploration by resetting bad particles and perturbing stuck ones.

