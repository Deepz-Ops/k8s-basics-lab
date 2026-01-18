# Task 5: Persistent Storage

## Scenario
Implement persistent storage for a database application.

## Requirements
- Create PersistentVolume (PV)
- Create PersistentVolumeClaim (PVC)
- Deploy a database (PostgreSQL/MySQL) using the PVC
- Verify data persists across Pod restarts
- Understand storage classes

## Your Tasks
1. Create PV and PVC
2. Deploy database with persistent storage
3. Add data to database
4. Delete and recreate Pod
5. Verify data persists

## Deliverables
- `pv.yaml`
- `pvc.yaml`
- `database-deployment.yaml`
- SOLUTION.md

## Success Criteria
- PVC bound to PV
- Database Pod uses PVC
- Data persists after Pod deletion
- Proper access modes configured
