# Terraform provider availability

## Current public status

As of 2026-08-12, the public
[Terraform provider repository](https://github.com/PyriteCloud/terraform-provider-pyrite)
has no published release and its README remains based on provider
scaffolding. Do not present it as an installable, production-ready provider
without first verifying a published version, source address, installation path,
and documentation.

## Verified source-only surface

The public source currently registers only:

```text
pyrite_project
```

Do not generate `pyrite_service`, `pyrite_service_environment`, or other Pyrite
Terraform resource blocks unless an installed provider version and its public
documentation confirm them.

Do not provide provider configuration, resource arguments, or import commands
from this source snapshot. Use the installed version's public documentation
only after a supported release becomes available.
