# OpenFermion adapter for the qpu service

Passes a `FermionOperator` to the qpu service's `chemistry-simulation` tool, exactly as OpenFermion prints it, and
returns the service's answer unchanged. It holds no logic of its own: OpenFermion prints, the service computes.

## Use

```python
from openfermion import FermionOperator
from openfermion_qpu import run

answer = run(FermionOperator("0^ 0", 1.0) + FermionOperator("1^ 1", 0.5))
```

Keyword arguments are forwarded as the tool's own parameters. The endpoint is the `endpoint=` argument, else the
`QPU_MCP_URL` environment variable, else `https://qpu.uuidna.com/api/mcp`. A failed request, or an error from the
service, raises `RuntimeError` carrying the service's message.

## Test

```bash
python -m unittest discover -s tests
```

The tests need `openfermion` and run against a local stub, so they call nothing outside this machine. `QPU_LIVE=1`
adds one call to the live service.

## Licence

This adapter is licensed under Apache-2.0 ([LICENSE](../LICENSE)). The qpu service, its source and everything it
returns are licensed CC-BY-NC-ND-4.0; calling the service means accepting that licence ([NOTICE](../NOTICE)).

## QPU capacity

The QPU register's capacity, read live and multiplied out level by level (122 qubits in one UUID, 32 in a handle, 2^32 handles): see [QPU-CAPACITY.md](QPU-CAPACITY.md) and `node qpu-capacity.mjs`.

## Donate or partner

Donations, and partnerships that apply for grants together with us, go through psg.bg: [psg.bg/grants](https://psg.bg/grants) holds the partnership application. The author can also be supported directly through the links in [.github/FUNDING.yml](.github/FUNDING.yml).
