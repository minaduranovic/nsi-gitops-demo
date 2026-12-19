# NSI — GitOps demo

Mali demonstracijski projekat za seminarski rad: kontinuirana rekoncilijacija
Kubernetes resursa uz Argo CD i revizijski trag u Git repozitoriju.

**Status:** pripremljeni manifesti i protokol; eksperimenti još nisu izvršeni.
Ne koristiti na produkcijskom klasteru. Svi eksperimenti su lokalni.

## 1. Preduslovi (macOS)

Pokrenuti Docker Desktop. Ako su Homebrew i Docker već instalirani:

```sh
brew install kind kubectl argocd
docker info
kind version
kubectl version --client
argocd version --client
```

## 2. Git repozitorij

Napraviti novi GitHub repozitorij, bez osjetljivih podataka, npr. nsi-gitops-demo.
Kopirati sadržaj ovog foldera i u argocd/application.yaml zamijeniti
USERNAME/REPO stvarnim nazivom repozitorija. Koristiti main granu.
Ako je repozitorij privatan, prije sinhronizacije sigurno dodati pristup u Argo CD;
ne stavljati tokene ili lozinke u Git.

```sh
git init -b main
git add .
git commit -m "Initial GitOps desired state"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

## 3. Lokalni klaster i Argo CD

```sh
kind create cluster --name nsi-gitops --wait 120s
kubectl --context kind-nsi-gitops get nodes
kubectl --context kind-nsi-gitops create namespace argocd
kubectl --context kind-nsi-gitops apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl --context kind-nsi-gitops -n argocd rollout status deployment/argocd-server --timeout=300s
kubectl --context kind-nsi-gitops -n argocd get pods
```

Za reproducibilnost zabilježiti verzije kind, Kubernetes i stvarnu verziju
Argo CD-a (image tag); za konačno ponavljanje instalaciju vezati za isti release.

```sh
kubectl --context kind-nsi-gitops -n argocd get deployment argocd-server -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl --context kind-nsi-gitops -n argocd port-forward svc/argocd-server 8080:443
```

U drugom terminalu dohvatiti početnu lozinku za lokalni admin nalog:

```sh
argocd admin initial-password -n argocd --kube-context kind-nsi-gitops
```

Otvoriti https://localhost:8080; lokalni certifikat je self-signed.
Lozinku ne unositi u dokumentaciju, Git ili screenshotove.

## 4. Registracija aplikacije

Nakon što je Git repozitorij spreman i repoURL ispravan:

```sh
kubectl --context kind-nsi-gitops apply -f argocd/application.yaml
kubectl --context kind-nsi-gitops -n argocd get application gitops-demo
kubectl --context kind-nsi-gitops -n gitops-demo get deployments,pods,services
```

Argo CD upravlja folderom manifests; ne primjenjivati njegove datoteke direktno
s kubectl apply, osim ako je to namjerno dio odvojenog eksperimenta.
U korisničkom interfejsu čekati Synced i Healthy.

Za prikaz web stranice (poseban terminal):

```sh
kubectl --context kind-nsi-gitops -n gitops-demo port-forward svc/gitops-demo 8081:80
```

Otvoriti http://localhost:8081. Za pregled svih testova pogledati experiments/protocol.md.

## 5. Čišćenje

Samo nakon završetka eksperimenata i spremanja dokaza, obrisati isključivo
namjenski lokalni klaster:

```sh
kind delete cluster --name nsi-gitops
```

## Dokumentacija

- https://kind.sigs.k8s.io/docs/user/quick-start/
- https://argo-cd.readthedocs.io/en/stable/getting_started/
- https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/
