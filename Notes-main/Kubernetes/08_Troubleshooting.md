# 08. Troubleshooting

## Connecting to Test or Stage from your laptop
`kubectl` runs on your laptop and talks to the remote cluster. You need AWS credentials, cluster permission and usually VPN.

```bash
aws eks update-kubeconfig --name <cluster> --region <region> --profile <profile>
kubectl config current-context        # confirm which cluster you're on
kubectl get pods -n <namespace>
```

These environments are shared: stick to read commands (`get`, `describe`, `logs`) unless you're meant to change something.

## Order of checking


```bash
kubectl get pods                      # 1. what is the status?
kubectl describe pod <pod>            # 2. read "Events" at the bottom
kubectl logs <pod>                    # 3. what did the app say?
kubectl logs <pod> --previous         #    logs of the container that crashed
```

Other useful commands:

```bash
kubectl exec -it <pod> -- sh          # open a shell (if the image has one)
kubectl get endpoints order-api       # which Pod IPs is the Service using?
kubectl top pods                      # CPU/memory (needs metrics server)
kubectl port-forward pod/<pod> 8080:8080   # call one Pod from your laptop
```

## Common problems

| Status / symptom | Meaning | Check |
|---|---|---|
| CrashLoopBackOff | App starts, crashes, restarts again and again | `logs --previous`: missing config, bad connection string, exception at startup |
| ImagePullBackOff | Can't download the image | Image name, tag, registry permission |
| Pending | No node can take the Pod | `describe pod`: not enough CPU/memory requested capacity |
| OOMKilled | Over the memory limit | Memory leak, large data loads, limit too low |
| Running but not Ready (0/1) | Readiness probe failing | Probe path and port, database connection |
| Service not responding | No Pods behind it | `get endpoints`: selector/label mismatch, Pods not ready, wrong `targetPort` |

## Interview Q&A
**A Pod is in CrashLoopBackOff. What do you do?** `describe pod` for events and exit reason, then `logs --previous` for the error, then check config, secrets and probes.

**Pod is running but the API is unreachable?** Check readiness, the Service endpoints, selector labels and `targetPort`.

**Pod is Pending?** Usually not enough free CPU or memory for its requests; check events.
