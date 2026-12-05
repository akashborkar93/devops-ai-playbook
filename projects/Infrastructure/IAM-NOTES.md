# IAM Notes – EKS Demo Infrastructure

Reference for the IAM roles, trust policies and permissions that Terraform creates in `projects/Infrastructure`. Written from the Terraform code in `modules/eks/main.tf` (applied on `project-demo`).

---

## 1. Summary

| # | Resource | Type | Used by | Managed policies attached |
|---|----------|------|---------|---------------------------|
| 1 | `eks-cluster-cluster-role` | IAM role | EKS control plane | `AmazonEKSClusterPolicy` |
| 2 | `eks-cluster-node-role` | IAM role | Worker nodes (EC2) | `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly` |
| 3 | `eks-cluster-ebs-csi-irsa` | IAM role (IRSA) | EBS CSI controller service account | `AmazonEBSCSIDriverPolicy` |
| 4 | OIDC identity provider for `oidc.eks.us-east-1.amazonaws.com/id/<cluster-id>` | IAM OIDC provider | Trust for IRSA roles | n/a |

Terraform does **not** create IAM users, groups or access keys. The CLI identity (`user/skycloud`) was created outside this code.

---

## 2. Cluster role – `eks-cluster-cluster-role`

**Purpose:** lets the EKS control plane manage AWS resources on your behalf (ENIs, security groups, load balancers).

**Trust policy (who can assume it):**
- Principal: `eks.amazonaws.com` (service)
- Action: `sts:AssumeRole`

**Permissions:** `arn:aws:iam::aws:policy/AmazonEKSClusterPolicy` (AWS managed).

**Used by:** `aws_eks_cluster.eks` via `role_arn`.

---

## 3. Node role – `eks-cluster-node-role`

**Purpose:** the IAM role every EC2 worker node runs under. Any pod on a node that doesn't have IRSA inherits these permissions through the instance metadata service.

**Trust policy:**
- Principal: `ec2.amazonaws.com` (service)
- Action: `sts:AssumeRole`

**Permissions (AWS managed):**

| Policy | Why it's needed |
|--------|-----------------|
| `AmazonEKSWorkerNodePolicy` | Lets the kubelet register the node and read cluster info |
| `AmazonEKS_CNI_Policy` | Lets the VPC CNI (`aws-node`) create and manage pod ENIs and IPs |
| `AmazonEC2ContainerRegistryReadOnly` | Lets nodes pull images from ECR |

**Note:** this role has **no EBS permissions**. Volume operations go through the EBS CSI IRSA role (section 4).

**Used by:** `aws_eks_node_group.node_group` via `node_role_arn`.

---

## 4. EBS CSI IRSA role – `eks-cluster-ebs-csi-irsa`

**Purpose:** gives only the EBS CSI controller permission to create, attach, detach and delete EBS volumes. This is what lets PersistentVolumeClaims (for example, the Postgres StatefulSet) get storage.

**Trust policy (who can assume it):**
- Principal: the cluster's OIDC provider (federated)
- Action: `sts:AssumeRoleWithWebIdentity`
- Condition: `StringEquals` on `<oidc-issuer-host>:sub` = `system:serviceaccount:kube-system:ebs-csi-controller-sa`

The condition matches the exact namespace and service account name. No other pod can assume this role.

**Permissions:** `arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy` (AWS managed).

**Wiring:** `aws_eks_addon.ebs_csi` passes the role ARN as `service_account_role_arn`. EKS annotates the `ebs-csi-controller-sa` service account with that ARN.

**Why not the node role:** attaching the EBS policy to the node role would give every pod on the node EBS permissions. See `Issues.md` (EBS Volume Permission Issue) for the Kubernetes 1.32+ IRSA requirement.

---

## 5. OIDC identity provider

**Resource:** `aws_iam_openid_connect_provider.eks`

- **URL:** the cluster's OIDC issuer (`oidc.eks.us-east-1.amazonaws.com/id/<cluster-id>`)
- **Client ID (audience):** `sts.amazonaws.com`
- **Thumbprint:** taken from the TLS certificate of the issuer (`data.tls_certificate.eks`)

**Purpose:** lets IAM verify service-account tokens signed by this cluster. Required by every IRSA role. Future add-ons (AWS Load Balancer Controller, External Secrets, external-dns) will reuse it.

---

## 6. Access to the cluster (not Terraform-managed)

- The Kubernetes API is authenticated with IAM. `kubectl` maps the `skycloud` IAM user to `system:masters` (cluster admin).
- EKS creates this mapping for the identity that created the cluster. It isn't defined in Terraform.
- Access entries (the newer EKS access API) are not configured in Terraform. The cluster's authentication mode is the default.

---

## 7. Things to review later

1. **Node role is broad for the demo.** Node-level permissions are minimal for EKS, but any pod without IRSA inherits them. Add IRSA roles for future controllers instead of extending the node role.
2. **No least-privilege custom policies.** All three roles use AWS managed policies. Custom, scoped policies could replace them if you need tighter control.
3. **Cluster admin is the creator's IAM user.** Consider adding explicit EKS access entries for named admin roles, and removing the implicit admin mapping later.
4. **Trust policy for the OIDC provider uses the cluster's issuer.** If the cluster is recreated, the provider and the IRSA trust policies are recreated with it; old tokens won't work.
5. **No IAM permissions boundary** or SCP is applied in this code.

---

## 8. Quick checks

```bash
# List roles created by Terraform
aws iam list-roles --query "Roles[?contains(RoleName, 'eks-cluster')].RoleName"

# Show trust policy for the EBS CSI role
aws iam get-role --role-name eks-cluster-ebs-csi-irsa --query Role.AssumeRolePolicyDocument

# Show attached policies for a role
aws iam list-attached-role-policies --role-name eks-cluster-node-role

# Confirm the EBS CSI service account is annotated with the IRSA role
kubectl -n kube-system get sa ebs-csi-controller-sa -o jsonpath='{.metadata.annotations}'
```
