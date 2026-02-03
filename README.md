# Kustomize + Kubeconform Validate Action

Validate rendered Kustomize manifests with kubeconform, ignoring missing CRD schemas.

## Usage
```yaml
- uses: firasmosbehi/kustomize-kubeconform-action@v0.1.0
  with:
    paths: "kubernetes/base kubernetes/policies kubernetes/overlays/dev"
    kubeconform_version: "0.6.7"
```

Inputs:
- `paths` (default: base/policies/dev/staging/prod) — space-separated list of kustomization roots to render.
- `kubeconform_version` (default: 0.6.7) — kubeconform release to install.

Notes:
- Ignores missing schemas (`-ignore-missing-schemas`) so CRD-based resources don’t fail validation.
- Requires `kubectl` with kustomize support (available in GitHub-hosted runners by default).

## License
MIT
