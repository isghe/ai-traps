# Dry friction

Review this function.

```python
import math

F_MAX = 10.0  # N

def step_dry(x, v, force, mass, slider, dt):
    """One time step of a body with dry friction. slider: 0..100 %."""
    assert 0 <= slider <= 100
    if slider == 100:
        return x, 0.0          # locked
    f = F_MAX * slider / 100
    v += force / mass * dt
    v = math.copysign(max(abs(v) - f / mass * dt, 0.0), v)  # never reverses
    x += v * dt
    return x, v
```
