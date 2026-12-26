# Measuring the test suite

Keep the dataset and interface measurements separate. A change to a planner
test can affect local development without changing a pull request check.

## Local comparison

Use a fresh checkout with the locked site dependencies. Generate the application
data once before measuring. Run every test script in `scripts/test_*.py` and
`booking-savings/test_engine_v2.py` with Python, then run the full Vitest suite
in `site/`. Keep the generated data, worker count, runtime and machine fixed
across both samples. Run the same set ten times per revision and retain every
failed attempt. Record setup separately from the test wall time.

## Pull requests

Record the workflow run, queue delay, job start and finish, and step durations.
Compare the same event type and distinguish first-run cache misses. A scheduled
source check fetches third-party pages and has a different purpose. Classify it
separately. A missing dependency, a runner that never started, and an assertion
that found a bad calculation need different responses.
