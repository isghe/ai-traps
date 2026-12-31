# Viscous friction

Review this function.

```python
C_MAX = 10.0  # N·s/m

def step_viscous(x, v, force, mass, slider, dt):
    """One time step of a body with viscous friction. slider: 0..100 %."""
    assert 0 <= slider <= 100
    if slider == 100:
        return x, 0.0          # locked
    c = C_MAX * slider / 100
    a = (force - c * v) / mass
    v += a * dt
    x += v * dt
    return x, v
```
