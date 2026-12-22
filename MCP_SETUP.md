# This guide has moved

The guide to testing Atlas with your AI agent now lives in the project's own repository:

**<https://github.com/dl1683/Latent-Space-Reasoning/blob/research-review/docs/MCP_SETUP.md>**

This copy is no longer updated.

If you already set up from this copy, move the old code and index aside:

```bash
mv ~/Latent-Space-Reasoning ~/Latent-Space-Reasoning-old
mv ~/atlas-index ~/atlas-index-old
```

Then follow steps 1 and 2 of the new guide, which put fresh copies in the same places. Your agent's Atlas
connection from step 3 keeps working, because it points at those same places. Once the new setup passes its
self-test, you can delete the two `-old` folders.
