# Task 12: RBAC and Security

## Scenario
Implement Role-Based Access Control for secure cluster access.

## Requirements
- Create ServiceAccount
- Create Role with specific permissions
- Create RoleBinding
- Create ClusterRole and ClusterRoleBinding
- Test permissions with different ServiceAccounts

## Your Tasks
1. Create ServiceAccount
2. Create Role for namespace-scoped permissions
3. Create RoleBinding
4. Create ClusterRole for cluster-wide permissions
5. Test RBAC policies

## Deliverables
- `serviceaccount.yaml`
- `role.yaml`
- `rolebinding.yaml`
- `clusterrole.yaml`
- `clusterrolebinding.yaml`
- SOLUTION.md

## Success Criteria
- ServiceAccount has limited permissions
- Role grants specific namespace permissions
- ClusterRole grants cluster-wide permissions
- Unauthorized actions are denied
