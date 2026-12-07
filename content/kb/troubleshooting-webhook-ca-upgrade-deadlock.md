---
title: "Troubleshooting: Longhorn Manager Pods Crash-Loop During Upgrade Due to Webhook CA Regeneration"
authors:
- "Sushant Gaurav"
draft: false
date: 2026-10-15
versions:
- "See Applicable Versions"
categories:
- "upgrade"
- "webhook"
- "certificate"
---

## Applicable versions

- Upgrading from Longhorn v1.11.2 or earlier to v1.11.3 or any v1.12.x release.

Longhorn v1.11.3 and v1.12.0 introduced an in-process bootstrap for the webhook TLS secrets. The first time a cluster runs one of these versions, the bootstrap replaces the webhook CA that was created by an earlier version. Clusters that were freshly installed on v1.11.3 or v1.12.0+, or that have already completed an upgrade to one of these versions, are not affected.

## Symptoms

- During the upgrade, all `longhorn-manager` pods enter a crash loop and the upgrade does not complete.
- Running volumes keep serving I/O because instance managers and engines are not restarted. However, the Longhorn control plane is unavailable, so operations such as attaching, detaching, creating or expanding volumes fail until the issue is resolved.
- The `longhorn-manager` logs show the following sequence:
    ```text
    level=warning msg="Failed to parse webhook CA secret longhorn-system/longhorn-webhook-ca" func=cert.loadHealthyCA file="bootstrap.go:148" error="parse CA private key: x509: failed to parse private key (use ParseECPrivateKey instead for this key format)"

    level=info msg="Regenerating webhook CA and leaf for namespace longhorn-system" func=cert.EnsureWebhookSecrets file="bootstrap.go:99"

    level=error msg="Upgrade failed: upgrade resources failed: Internal error occurred: failed calling webhook \"mutator.longhorn.io\": failed to call webhook: Post \"https://longhorn-admission-webhook.longhorn-system.svc:9502/v1/webhook/mutation?timeout=10s\": tls: failed to verify certificate: x509: certificate signed by unknown authority"
    ```
- Rolling back with Helm to the previous version (for example, v1.11.2) does not recover the cluster, because the downgraded managers reuse the regenerated webhook secrets. Do not roll back. Apply the [workaround](#workaround) on the target version instead.

## Details

In Longhorn v1.11.2 and earlier, the `longhorn-webhook-ca` secret is created by Rancher's dynamiclistener library, which always generates an ECDSA P-256 key stored in SEC1 format (`EC PRIVATE KEY`). Starting in v1.11.3 and v1.12.0, `longhorn-manager` manages this secret itself, and its parser accepts only an RSA key in PKCS#8 format.

On the first startup after the upgrade, `longhorn-manager` cannot parse the existing ECDSA key and treats the CA as unhealthy. It then generates a new RSA CA and a new serving certificate. This regeneration happens on every affected upgrade.

The regenerated CA must also be written to the `caBundle` field of the `longhorn-webhook-mutator` and `longhorn-webhook-validator` webhook configurations. If the upgrade step sends requests through the admission webhook while `caBundle` still contains the old CA, the API server rejects the webhook's certificate with `x509: certificate signed by unknown authority`. The upgrade fails, the manager exits, and every manager repeats the same failure on restart. Whether an upgrade ends in this deadlock depends on timing, so the CA regeneration does not always cause a crash loop.

After the CA has been regenerated as RSA, later upgrades reuse it, so this problem occurs at most once per cluster.

## Pre-Upgrade Verification

Before upgrading, check whether the existing `longhorn-webhook-ca` secret still holds the legacy ECDSA key:

```bash
kubectl get secret -n longhorn-system longhorn-webhook-ca \
  -o jsonpath='{.data.tls\.key}' \
  | base64 -d \
  | head -1
```

- `-----BEGIN EC PRIVATE KEY-----`: the cluster is affected. The upgrade will regenerate the webhook CA and may end in the crash loop described above. Keep the [workaround](#workaround) ready, and check the `longhorn-manager` pods right after the upgrade starts.
- `-----BEGIN PRIVATE KEY-----`: the CA has already been regenerated as RSA, and the cluster is not affected.

## Workaround

Delete the existing webhook configurations so that the managers recreate them with the regenerated CA. This needs to be done only once.

> **Note**: Between deleting the webhook configurations and the managers becoming ready, Longhorn admission validation and mutation are not enforced. Avoid creating or modifying Longhorn resources during this window.

1. Delete the mutating and validating webhook configurations:
    ```bash
    kubectl delete mutatingwebhookconfiguration longhorn-webhook-mutator
    kubectl delete validatingwebhookconfiguration longhorn-webhook-validator
    ```
2. Restart the `longhorn-manager` pods so that they recreate the webhook configurations with the current CA:
    ```bash
    kubectl -n longhorn-system delete pod -l app=longhorn-manager
    ```
3. Wait for all `longhorn-manager` pods to become ready:
    ```bash
    kubectl -n longhorn-system rollout status daemonset/longhorn-manager
    ```
4. Verify that the recreated webhook configuration trusts the regenerated CA. The subject should be `CN=longhorn-webhook-ca`, not `dynamiclistener-ca@...`:
    ```bash
    kubectl get mutatingwebhookconfiguration longhorn-webhook-mutator \
      -o jsonpath='{.webhooks[0].clientConfig.caBundle}' \
      | base64 -d \
      | openssl x509 -noout -subject
    ```
5. Verify that the upgrade has completed. The value should match the target version:
    ```bash
    kubectl -n longhorn-system get settings.longhorn.io current-longhorn-version \
      -o jsonpath='{.value}{"\n"}'
    ```

The managers retry the upgrade automatically on startup, so no further action is required.

## Related information

- Longhorn issue: [#14120](https://github.com/longhorn/longhorn/issues/14120)
- Change that introduced the in-process webhook TLS bootstrap: [#13012](https://github.com/longhorn/longhorn/issues/13012)

