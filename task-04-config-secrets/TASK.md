# Task 4: ConfigMaps and Secrets

## Scenario
Manage application configuration using ConfigMaps and sensitive data using Secrets.

## Requirements
- Create ConfigMap for application configuration
- Create Secret for database credentials
- Mount ConfigMap as environment variables
- Mount Secret as volume
- Update application without rebuilding image

## Your Tasks
1. Create ConfigMap with app settings
2. Create Secret with DB credentials
3. Update Deployment to use ConfigMap and Secret
4. Verify configuration is injected correctly

## Deliverables
- `configmap.yaml`
- `secret.yaml`
- Updated `deployment.yaml`
- SOLUTION.md

## Success Criteria
- ConfigMap values accessible as env vars
- Secret mounted as files in Pod
- Secrets are base64 encoded
- Application uses injected configuration
