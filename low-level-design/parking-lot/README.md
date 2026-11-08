# Parking lot

**Medium · 45 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

Assign a vehicle to the nearest compatible space and issue a ticket that can be closed only once.

## Functional requirements

- Support compact and large vehicles.
- Prefer a compact space for a small car before falling back to a large space.
- Calculate the fee on exit and return the same receipt on retry.

## Non-functional requirements

- Keep allocation logarithmic in the number of spaces.
- Prevent simultaneous entrances assigning the same space.
