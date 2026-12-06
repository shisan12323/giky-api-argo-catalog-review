# Giky Catalog Review for Argo Workflows

Use a saved [Giky API](https://gikyapi.com/) public catalog to review a proposed media model's per-image or per-second prices in a repeatable workflow step. The template emits the selected model's base rates and any catalog conditions or input-image fees as JSON. The review runs without credentials, network calls to Giky, or generation tasks.

## Run in a cluster you are authorized to use

Use Argo Workflows 4.1 or later. Create the ConfigMap in the same namespace as your workflows using a reviewed public catalog snapshot.

```sh
kubectl -n argo create configmap giky-public-snapshot --from-file=catalog.json=./catalog.json
argo template create -n argo manifests.yaml
argo submit -n argo --from workflowtemplate/giky-catalog-review \
  -p snapshot-configmap=giky-public-snapshot -p model-slug=YOUR_MODEL_SLUG -p resolution=720p
```

Omit `resolution` to show all rows for one model. A valid model with no matching resolution yields an empty list. A missing model, malformed snapshot, or invalid price fails the step. Treat the result as saved catalog metadata. Estimate usage, optional fees, and totals separately.

Small review inputs can also come from the `inline-catalog` workflow parameter. Use the ConfigMap when rendering a full snapshot.

The release includes a synthetic fixture and a verification workflow.
