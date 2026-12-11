# Deploying to Minikube

The Secret holds the PostgreSQL password, so the real `secret.yaml` is not committed.
Create it from the template first, otherwise the backend and PostgreSQL pods cannot start.

1. Create the Secret file, then replace both placeholder values in it:

   ```
   copy k8s\secret.yaml.example k8s\secret.yaml
   ```

   On Linux or macOS: `cp k8s/secret.yaml.example k8s/secret.yaml`

2. Deploy and check:

   ```
   minikube start
   kubectl apply -f k8s/
   kubectl get pods
   kubectl get svc
   ```

3. Open the application:

   ```
   minikube service frontend
   ```

`POSTGRES_PASSWORD` should contain only letters and digits, because it is also used inside the
backend's database URL. PostgreSQL keeps the password it was first started with.
