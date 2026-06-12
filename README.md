# K8s Monitoring Runbook

## CPU Yüksek Kullanım Alarmı

### Belirti
- CPU kullanımı threshold üzerinde
- Grafana'da CPU spike görülüyor

### Adımlar

**1. Hangi pod CPU yiyor?**
kubectl top pods

**2. Log'lara bak**
kubectl logs POD_ADI --tail=100

**3. HPA var mı kontrol et**
kubectl get hpa

**4. Manuel scale et**
kubectl scale deployment DEPLOYMENT_ADI --replicas=3

**5. Gerekirse restart**
kubectl rollout restart deployment DEPLOYMENT_ADI

---

## Memory Yüksek Kullanım Alarmı

### Adımlar

**1. Durumu tespit et**
kubectl top pods

**2. OOMKilled mı?**
kubectl describe pod POD_ADI

**3. Restart et**
kubectl rollout restart deployment DEPLOYMENT_ADI

---

## Pod CrashLoopBackOff

### Adımlar

**1. Log'lara bak**
kubectl logs POD_ADI --previous

**2. Rollback yap**
kubectl rollout undo deployment DEPLOYMENT_ADI
