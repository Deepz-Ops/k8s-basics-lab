# Task 3: Expose with Services

## Scenario
Expose your Deployment using different Service types.

## Requirements
- Create ClusterIP Service for internal access
- Create NodePort Service for external access
- Understand Service discovery
- Test connectivity between Pods using Service DNS

## Your Tasks
1. Create ClusterIP Service
2. Create NodePort Service  
3. Test internal Service discovery
4. Access application externally via NodePort

## Deliverables
- `service-clusterip.yaml`
- `service-nodeport.yaml`
- SOLUTION.md

## Success Criteria
- ClusterIP Service accessible from within cluster
- NodePort Service accessible from outside cluster
- Service DNS resolution works
- Proper selectors match Deployment Pods
