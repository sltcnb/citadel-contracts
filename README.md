# citadel-contracts

The shared contract surface every [Citadel](https://github.com/sltcnb/citadel) tool depends on.

This package defines what a forensic event looks like, what a parser has to implement, and what an analysis module has to return. Babel, Sluice, Anvil and the rest depend on this package and never on each other, so a parser written against these contracts works anywhere in the suite without pulling the suite in.

It has no required dependencies.

## Install

```bash
pip install git+https://github.com/sltcnb/citadel-contracts
```

Python 3.11 or newer. Imports as `citadel_contracts`.

## What is in here

| Module | Contents |
|---|---|
| `parser.py` | `BasePlugin`, the contract every Babel parser implements |
| `module.py` | The analysis module contract used by Anvil |
| `validator.py` | `validate_forensic_event`, the runtime check |
| `mapping.py` | `MappingSpec`, declarative field mapping and source detection |
| `finding.py` | Finding objects produced by analysis modules |
| `capabilities.py` | Capability declarations that drive the Citadel UI |
| `sdk.py` | Helpers for authoring a parser |
| `logship.py`, `redis_conn.py` | Log shipping and Redis connection helpers |
| `contracts/` | The versioned JSON Schemas themselves |

## Validating an event

```python
from citadel_contracts import validate_forensic_event

validate_forensic_event(event)  # raises if the event does not satisfy the schema
```

## Writing a parser

```python
from citadel_contracts import BasePlugin

class MyPlugin(BasePlugin):
    supported_mime_types = ["application/x-my-log"]
    handled_filenames = ["my_app.log"]

    def parse(self, path, ctx):
        yield {...}  # a ForensicEvent
```

Anything you yield is validated against `contracts/forensic_event/v1.json` before it reaches the bus.

## Mapping specs

`MappingSpec` turns a YAML description of a log source into a detector and a field mapper, so a new cloud or identity source is a config file rather than Python. Babel's `cloud_audit` parser is built entirely this way.

```python
from citadel_contracts.mapping import MappingSpec
from citadel_contracts import detect_spec, apply_mapping

spec = MappingSpec.from_dict(yaml.safe_load(open("aws_cloudtrail.yaml")))
```

## Versioning

Schemas are versioned in the path (`contracts/forensic_event/v1.json`). A breaking change gets a new version directory rather than an edit in place. Stream naming for the Redis bus is specified in `bus_topics.md`.

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Run, modify and self-host it for any noncommercial purpose. Commercial use needs written authorization from the copyright holder; see [LICENSING.md](LICENSING.md).

This is a source-available license, not an OSI-approved open source license.

## Related

[Citadel](https://github.com/sltcnb/citadel) · [Babel](https://github.com/sltcnb/babel) · [Sluice](https://github.com/sltcnb/sluice) · [Anvil](https://github.com/sltcnb/anvil)
