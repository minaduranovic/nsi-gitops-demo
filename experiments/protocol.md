# Eksperimentalni protokol

Svaki test pokrenuti iz stabilnog stanja (Synced i Healthy). Mjeriti odvojeno
usklađivanje specifikacije i dostupnost aplikacije. Zabilježiti vrijeme u UTC,
commit SHA, stanje Argo CD-a, broj željenih i spremnih replika i screenshotove.
Ne unositi izmišljene rezultate. Ponoviti testove najmanje tri puta ako vrijeme dozvoli.

## E1 — Početni deployment
Registrirati aplikaciju kroz Argo CD. Očekivanje: resursi iz Git-a postaju
dostupni, 2 replike i status Synced / Healthy.

## E2 — Promjena željenog stanja
U manifests/deployment.yaml promijeniti replicas: 2 u replicas: 4,
zatim commit i push. Očekivanje: 4 replike bez ručnog kubectl apply.
Zabilježiti vrijeme push-a do Synced i vrijeme do 4 spremne replike.
Sačuvati SHA ovog commita za E4.

## E3 — Configuration drift i self-healing
Kad su 4 replike spremne, namjerno promijeniti live specifikaciju:
```sh
kubectl --context kind-nsi-gitops -n gitops-demo scale deployment gitops-demo --replicas=1
```
Očekivanje: Argo CD vraća željeni broj 4 iz Gita. Posmatrati stanje u oba
terminala/UI; OutOfSync može biti kratkotrajan. Zabilježiti odstupanje i oporavak.
Brisanje pojedinačnog poda nije dovoljan dokaz Argo CD self-healinga jer
Kubernetes Deployment controller sam kreira zamjenski pod.

## E4 — Rollback kroz Git
Izvršiti git revert SHA commita iz E2 (ako su kasnije rađene izmjene koje
utiču na iste linije, prvo riješiti eventualni konflikt) i git push.
Očekivanje: desired state se vraća na 2 replike i postoji novi commit,
tako da prethodna i povratna promjena ostaju u historiji.

## E5 — Pruning (opcionalno)
Dodati zaseban ConfigMap naziva gitops-prune-test u manifests i commit/push.
Nakon što se pojavi u klasteru, ukloniti njegov manifest i ponovo commit/push.
Očekivanje: Argo CD briše ConfigMap. Ne brisati resurs od kojeg aplikacija zavisi.

## Dokazi
```sh
git log --oneline
kubectl --context kind-nsi-gitops -n argocd get application gitops-demo
kubectl --context kind-nsi-gitops -n gitops-demo get deploy gitops-demo -o wide
kubectl --context kind-nsi-gitops -n gitops-demo get pods
```

## Rezultati

Popuniti results.csv isključivo stvarnim mjerenjima.
Za E3 vrijeme početka je trenutak izvršavanja scale; za E2/E4 trenutak
uspješnog push-a; za E1 registracija Application resursa. Sync označava
usklađivanje željene konfiguracije, a Healthy stanje spremnosti; ne poistovjećivati ih.
