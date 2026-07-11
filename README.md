# Log-Report-Fixed
log-report — fixed Terminal-Bench 2 (Harbor) task

This is a repaired version of the dynamo/log-report Harbor task. The task asks
an agent to parse an Apache-style access log and write a small JSON summary
report. The original version of this task shipped with six defects that made it
unreproducible, insecure, and ungradeable; this repo fixes all of them.

What the task asks the agent to do

See instruction.md. In short: read /app/access.log, and
write /app/report.json containing total_requests, unique_ips, and
top_path.

Defects found and fixed

#DefectFix1task.toml's artifacts field was a string ("/app/out.json") instead of an array, and pointed at a file the solution never writes.Changed to artifacts = ["/app/report.json"], matching what solution/solve.py actually produces.2environment/Dockerfile used a floating, unpinned base image (FROM python:latest).Pinned to python:3.12-slim@sha256:423ed6ab25b1921a477529254bfeeabf5855151dc2c3141699a1bfc852199fbf.3The agent image leaked the reference solution — environment/solution_hint.py was a verbatim copy of solution/solve.py, COPY'd straight into /app in the agent's own container.Removed the COPY line and deleted environment/solution_hint.py entirely.4The verifier (tests/test_outputs.py) only checked that /app/report.json exists and is non-empty — any garbage file would pass.Rewrote it to assert the actual computed values (total_requests == 6, unique_ips == 3, top_path == "/index.html"), one test per instruction.md criterion.5tests/test.sh wrote reward.txt to /app/reward.txt (wrong path) and never produced ctrf.json despite pytest-json-ctrf being installed.Now writes to /logs/verifier/reward.txt and /logs/verifier/ctrf.json via pytest --ctrf.6instruction.md was vague ("save your findings so they can be reviewed") and inconsistent with what the verifier actually required.Rewritten with three numbered, unambiguous success criteria that match the verifier exactly.

As a minor hardening measure, task.toml's allow_internet was also flipped
from true to false, since this is a purely local text-processing task and
doesn't need network access at runtime.

Checked and confirmed not defects: environment/access.log is well-formed,
solution/solve.py's oracle computes the correct answer for that log (6
requests, 3 unique IPs, /index.html as the top path), and memory_mb: 2048
is ample for running pytest.

Repo layout

log-report/
├── README.md                    (this file)
├── task.toml                    task metadata, artifact declaration, resource limits
├── instruction.md               what the agent is told to do
├── environment/
│   ├── Dockerfile                agent environment image
│   └── access.log                input log the agent parses
├── solution/
│   ├── solve.py                  reference solution (oracle)
│   └── solve.sh                  entrypoint the oracle agent runs
└── tests/
    ├── test.sh                   verifier entrypoint (writes reward.txt + ctrf.json)
    └── test_outputs.py           pytest checks, one per instruction.md criterion

Running it

You'll need Docker and the Harbor (tb) harness:

bash# reference solution -> should score reward 1
harbor run -p log-report -a oracle

# no-op agent -> should score reward 0
harbor run -p log-report --agent nop

Reward and CTRF output land in /logs/verifier/reward.txt and
/logs/verifier/ctrf.json inside the container.

Verifier behavior (evidence)

This was also exercised directly (running the same mkdir → pytest --ctrf → write reward.txt sequence that tests/test.sh runs) since Docker wasn't
available in the environment used to prepare this fix:


Oracle solution → all 3 tests pass → reward.txt = 1.
No-op agent (no report.json produced) → all 3 tests fail on missing
file → reward.txt = 0.
Deliberately bugged solution (off-by-one on total_requests) →
1 test fails on the wrong value, 2 pass → reward.txt = 0.


The last case is the important one: the old verifier only checked that the
file existed, so a bugged-but-present report would have passed. The fixed
verifier catches it.
