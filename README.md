# sbx-pi-hetzner
Docker Sandboxes v3 mixin for adding Hetzner's models to Pi.

## Usage

Store your Hetzner inference token on the host before you create the
sandbox, because the credential is bound at creation:

```
sbx secret set hetzner
```

Then run the pi workload with this mixin on top:

```
sbx run sbx/pi:latest --kit docker.io/leoverto/sbx-pi-hetzner:latest --kit-arg pi.model=hetzner/zai-org/GLM-5.3-Flash
```

## Models

| pi model | Context | Images | Reasoning levels | € per 1M tokens (in / cached / out) |
|---|---|---|---|---|
| `hetzner/zai-org/GLM-5.3-Flash` | 1,048,576 | yes | low, high, max | 0.10 / 0.025 / 0.40 |
| `hetzner/zai-org/GLM-5.3` | 1,048,576 | no | low, high, max | 0.63 / 0.158 / 2.52 |
| `hetzner/Qwen/Qwen4-35B-A3B` | 1,048,576 | yes | off (`none`), low, high, xhigh | 0.055 / 0.01 / 0.33 |
| `hetzner/Aleph-Alpha/Bienenelfe-1` | 262,144 | no | off (`none`) to max | 0.07 / 0.018 / 0.28 |

Prices excluding VAT.

## References

- [Hetzner: Models and licenses](https://docs.hetzner.com/ai/inference-api/models/models-and-licences/)
- [Hetzner: Compatibility](https://docs.hetzner.com/ai/inference-api/api-usage/compatibility/)
- [Docker Sandboxes: Use kits](https://docs.docker.com/ai/sandboxes/customize/use-kits/)
- [Docker Sandboxes: Manage credentials](https://docs.docker.com/ai/sandboxes/configuration/credentials/)
