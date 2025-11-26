# Data Backup & Recovery Guide

## Introduction

Your research data is invaluable. This guide provides comprehensive strategies for backing up your Open Notebook data and recovering from disasters. Whether you're running a personal instance or managing production research, understanding backup and recovery is critical.

### Why Backups Matter

Open Notebook stores all your research materials, notes, conversations, and configurations in the SurrealDB database. Without proper backups, you risk:
- **Data Loss**: Hardware failure, accidental deletion, or corruption
- **Service Interruption**: Time spent recovering before resuming research
- **Research Integrity**: Lost notes, sources, or analysis chains
- **Compliance Issues**: Inability to demonstrate data preservation for regulations

### Who Should Read This

- System administrators managing Open Notebook deployments
- Users running Open Notebook on personal servers
- Teams using Open Notebook for collaborative research
- Anyone concerned about data protection and disaster recovery

### Key Concepts

**Recovery Time Objective (RTO)**: How quickly you need service restored (minutes, hours, days)
**Recovery Point Objective (RPO)**: How much data loss is acceptable (last backup, last hour, etc.)
**3-2-1 Rule**: Keep 3 copies of data, on 2 different storage types, 1 off-site

---

## Quick Start: Simple Daily Backup

### 5-Minute Setup

The fastest way to protect your data:

```bash
#!/bin/bash
# Save as: backup-open-notebook.sh

BACKUP_DIR="$HOME/backups/open-notebook"
DB_CONTAINER="open-notebook"  # Your container name

mkdir -p $BACKUP_DIR

# Backup SurrealDB data
docker exec $DB_CONTAINER surql --conn ws://localhost:8000 --user root --pass root \
  --output json \
  EXPORT > $BACKUP_DIR/backup-$(date +%Y%m%d-%H%M%S).json

# Keep only last 7 days of backups
find $BACKUP_DIR -name "backup-*.json" -mtime +7 -delete

echo "Backup completed: $BACKUP_DIR"
```

### Run It Daily

```bash
# Add to crontab (runs daily at 2 AM)
0 2 * * * /path/to/backup-open-notebook.sh
```

### Verify It Works

```bash
# Check backup file exists and has content
ls -lh ~/backups/open-notebook/
head -c 200 ~/backups/open-notebook/backup-*.json
```

That's it! You now have daily backups.

---

## Comprehensive Backup Strategies

### Strategy 1: Docker Volume Backups

**Best For**: Docker Compose deployments, most reliable

```bash
#!/bin/bash
# Complete Docker volume backup

BACKUP_DIR="/backups/open-notebook"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
CONTAINER="open-notebook"

mkdir -p $BACKUP_DIR/$TIMESTAMP

echo "Starting backup at $TIMESTAMP..."

# Stop the container gracefully (optional but safer)
docker-compose down --remove-orphans

# Backup the volumes
docker run --rm \
  -v open-notebook_surreal_data:/data \
  -v $BACKUP_DIR/$TIMESTAMP:/backup \
  alpine tar czf /backup/surreal-data.tar.gz -C /data .

docker run --rm \
  -v open-notebook_notebook_data:/data \
  -v $BACKUP_DIR/$TIMESTAMP:/backup \
  alpine tar czf /backup/notebook-data.tar.gz -C /data .

# Restart services
docker-compose up -d

echo "Backup completed: $BACKUP_DIR/$TIMESTAMP"
ls -lh $BACKUP_DIR/$TIMESTAMP/
```

### Strategy 2: SurrealDB Export (Database-Level)

**Best For**: Portable backups, version control

```bash
#!/bin/bash
# Export entire SurrealDB as JSON

BACKUP_DIR="/backups/open-notebook"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

mkdir -p $BACKUP_DIR

# Export SurrealDB data
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  --output json \
  EXPORT > $BACKUP_DIR/surrealdb-export-$TIMESTAMP.json

# Compress for storage
gzip $BACKUP_DIR/surrealdb-export-$TIMESTAMP.json

echo "Database export completed: $BACKUP_DIR/surrealdb-export-$TIMESTAMP.json.gz"
```

### Strategy 3: Automated Backup with Verification

**Best For**: Production deployments, reliability critical

```bash
#!/bin/bash
# Production-grade backup with verification

set -e  # Exit on error

BACKUP_DIR="/backups/open-notebook"
BACKUP_SUBDIR="$BACKUP_DIR/$(date +%Y/%m/%d)"
TIMESTAMP=$(date +%H%M%S)
BACKUP_FILE="$BACKUP_SUBDIR/backup-$TIMESTAMP.json.gz"
LOG_FILE="$BACKUP_DIR/backup.log"

mkdir -p $BACKUP_SUBDIR

# Function for logging
log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

log "Starting backup..."

# Check if database is accessible
if ! docker exec open-notebook surql --conn ws://localhost:8000 --user root --pass root "SELECT 1;" > /dev/null 2>&1; then
  log "ERROR: Cannot connect to database"
  exit 1
fi

# Perform backup
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  --output json \
  EXPORT | gzip > $BACKUP_FILE

log "Backup file created: $BACKUP_FILE"

# Verify backup integrity
if ! file $BACKUP_FILE | grep -q "gzip"; then
  log "ERROR: Backup file is not a valid gzip file"
  rm $BACKUP_FILE
  exit 1
fi

# Check file size (warn if suspiciously small)
SIZE=$(stat -f%z "$BACKUP_FILE" 2>/dev/null || stat -c%s "$BACKUP_FILE" 2>/dev/null)
if [ $SIZE -lt 1000 ]; then
  log "WARNING: Backup file seems small ($SIZE bytes)"
fi

log "Backup verified: $(ls -lh $BACKUP_FILE | awk '{print $5}')"

# Cleanup old backups (keep 30 days)
log "Cleaning up old backups (>30 days)..."
find $BACKUP_DIR -name "backup-*.json.gz" -mtime +30 -delete

log "Backup completed successfully"
```

---

## Data Export Workflows

### Export for Analysis

Export your notes and metadata for external analysis:

```bash
# Export as JSON with formatting
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  --output json \
  EXPORT | jq . > open-notebook-export.json
```

### Export Specific Notebooks

```bash
# Export single notebook (requires query)
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  --output json \
  'SELECT * FROM notebook WHERE id = "specific-id"' > notebook-export.json
```

### Cross-Instance Data Transfer

Transfer notebooks between Open Notebook instances:

1. **Export from Source Instance**:
```bash
docker exec source-instance surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  --output json \
  EXPORT > transfer.json.gz
```

2. **Import to Destination Instance**:
```bash
# Restore the exported data (see Recovery Procedures section)
gunzip transfer.json.gz
docker exec destination-instance surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  --output json < transfer.json
```

---

## Automated Backup Scheduling

### Linux/Mac: Cron Jobs

```bash
# Edit crontab
crontab -e

# Add these lines:

# Daily backup at 2 AM
0 2 * * * /path/to/backup-open-notebook.sh

# Weekly backup at 3 AM Sunday (keep separately)
0 3 * * 0 /path/to/backup-weekly.sh

# Monthly backup at 4 AM first day
0 4 1 * * /path/to/backup-monthly.sh
```

### Linux: Systemd Timer

Create `/etc/systemd/system/open-notebook-backup.service`:

```ini
[Unit]
Description=Open Notebook Backup
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-open-notebook.sh
User=backup
StandardOutput=journal
StandardError=journal
```

Create `/etc/systemd/system/open-notebook-backup.timer`:

```ini
[Unit]
Description=Open Notebook Daily Backup Timer
Requires=open-notebook-backup.service

[Timer]
OnCalendar=daily
OnCalendar=02:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable it:

```bash
sudo systemctl enable --now open-notebook-backup.timer
sudo systemctl status open-notebook-backup.timer
```

### Cloud: Automated Snapshots

#### AWS ECS with AWS Backup

1. Enable AWS Backup for ECS task storage
2. Create backup plan with daily snapshots
3. Set retention to 30+ days
4. Test restoration monthly

#### Docker Desktop: Time Machine (Mac)

Enable Time Machine for the docker volumes directory:

```bash
# Docker volumes typically at: ~/Library/Containers/com.docker.docker/Data/vms/0/
```

---

## Backup Verification & Testing

### Verify Backup Integrity

```bash
#!/bin/bash
# Verify all backups are valid

BACKUP_DIR="/backups/open-notebook"

echo "Verifying backups in $BACKUP_DIR..."

for backup in $BACKUP_DIR/backup-*.json.gz; do
  echo -n "Checking $(basename $backup)... "

  if gunzip -t $backup 2>/dev/null; then
    echo "✓ OK"
  else
    echo "✗ CORRUPTED"
  fi
done
```

### Test Recovery Procedure

**Monthly**: Test your recovery process

```bash
#!/bin/bash
# Test recovery on separate container

BACKUP_FILE="/backups/open-notebook/backup-latest.json.gz"
TEST_CONTAINER="open-notebook-test"

# Create test container
docker run -d --name $TEST_CONTAINER \
  -e SURREAL_URL="ws://localhost:8000/rpc" \
  surrealdb/surrealdb:latest

# Wait for it to be ready
sleep 5

# Restore from backup
gunzip -c $BACKUP_FILE | docker exec -i $TEST_CONTAINER surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root

# Verify data integrity
docker exec $TEST_CONTAINER surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  'SELECT COUNT() FROM notebook;'

# Cleanup
docker stop $TEST_CONTAINER
docker rm $TEST_CONTAINER

echo "Recovery test completed"
```

### Document Test Results

Maintain a backup test log:

```text
Date       | Backup File          | Test Result | Data Count | Notes
-----------|----------------------|-------------|------------|------
2025-01-15 | backup-20250115.json | PASS        | 42 notebooks | All notebooks restored
2025-01-16 | backup-20250116.json | PASS        | 43 notebooks | New notebook created
...
```

---

## Recovery Procedures

### Quick Recovery (Last Backup)

```bash
#!/bin/bash
# Restore from most recent backup (5 minutes max downtime)

BACKUP_DIR="/backups/open-notebook"
LATEST_BACKUP=$(ls -t $BACKUP_DIR/backup-*.json.gz | head -1)

echo "Stopping Open Notebook..."
docker-compose down

echo "Restoring from: $LATEST_BACKUP"
gunzip -c $LATEST_BACKUP | docker run -i --rm \
  -e SURREAL_URL="ws://localhost:8000/rpc" \
  -e SURREAL_USER="root" \
  -e SURREAL_PASSWORD="root" \
  surrealdb/surrealdb:latest \
  surql --conn ws://localhost:8000 --user root --pass root

echo "Restarting Open Notebook..."
docker-compose up -d

echo "Recovery complete! Verify your data:"
docker-compose logs open_notebook | tail -20
```

### Point-in-Time Recovery

Restore from a backup from a specific date:

```bash
#!/bin/bash
# Restore from backup from 5 days ago

BACKUP_DIR="/backups/open-notebook"
TARGET_DATE=$(date -d "5 days ago" +%Y%m%d)
BACKUP_FILE="$BACKUP_DIR/backup-$TARGET_DATE-*.json.gz"

if [ ! -f $BACKUP_FILE ]; then
  echo "No backup found for date: $TARGET_DATE"
  exit 1
fi

echo "Restoring to point-in-time: $TARGET_DATE"
echo "Backup file: $BACKUP_FILE"

# Follow quick recovery procedure above with specific file
```

### Partial Data Recovery

Recover a single notebook:

```bash
# 1. Decompress backup
gunzip backup-20250115.json.gz

# 2. Extract specific notebook
jq '.notebook[] | select(.id == "your-notebook-id")' backup-20250115.json > single-notebook.json

# 3. Import just this notebook
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root < single-notebook.json
```

---

## Disaster Recovery Plan

### Complete Database Corruption

**Scenario**: Database is corrupted and won't start

**Recovery Steps**:

1. **Stop the corrupted container**:
```bash
docker-compose down
```

2. **Backup the corrupted data** (for forensics):
```bash
docker run --rm \
  -v open-notebook_surreal_data:/data \
  -v /corrupted-backup:/backup \
  alpine tar czf /backup/corrupted-$(date +%s).tar.gz -C /data .
```

3. **Remove corrupted volume**:
```bash
docker volume rm open-notebook_surreal_data
```

4. **Restore from backup**:
```bash
# Recreate empty volume
docker volume create open-notebook_surreal_data

# Restore backup
docker run --rm \
  -v open-notebook_surreal_data:/data \
  alpine sh -c 'cd /data && tar xzf /backup-location/surreal-data.tar.gz'
```

5. **Restart services**:
```bash
docker-compose up -d
```

6. **Verify integrity**:
```bash
# Check notebook count
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  'SELECT COUNT() FROM notebook;'
```

### Hardware Failure

**Scenario**: Server hard drive fails

**Prevention**:
- Off-site backup (cloud storage, external drive)
- Daily backups compressed and uploaded
- Backup in different geographic location

**Recovery**:
1. Get new hardware
2. Install Docker and Open Notebook
3. Restore latest off-site backup
4. Verify all data is present
5. Update DNS/access URLs if needed

### Accidental Data Deletion

**Scenario**: User deletes important notebook(s)

**Recovery**:
1. Identify deletion time
2. Restore from backup immediately after deletion
3. Import restored data into current instance
4. Merge if needed (some notebooks updated since backup)

---

## Best Practices & Considerations

### Backup Frequency Recommendations

| Deployment Type | Frequency | Retention | Off-Site |
|---|---|---|---|
| Personal/Test | Weekly | 4 weeks | No |
| Development | Daily | 2 weeks | Optional |
| Production | Multiple daily | 30 days | Yes |
| Critical Research | Every 4 hours | 90 days | Yes |

### The 3-2-1 Backup Rule

**Maintain**:
- **3** copies of your data
- On **2** different storage types
- With **1** copy off-site

**Example**:
1. Primary database (production)
2. Daily backup on same server (local)
3. Weekly backup uploaded to S3/cloud storage (off-site)

### Backup Storage Redundancy

**Bad**:
- All backups on same server
- Only one backup at a time
- Backups on same disk as database

**Good**:
- Backups on separate disk/volume
- Multiple backup copies at different times
- Some backups off-site (cloud, external drive)

### Encryption for Backups

```bash
# Encrypt backup before storing
gpg --symmetric --cipher-algo AES256 backup.json.gz

# Decrypt when needed
gpg --output backup.json.gz --decrypt backup.json.gz.gpg
```

### Compliance Considerations

**GDPR**: Maintain backups while respecting deletion requests
- Keep backup retention policy documented
- Can backups be identified and removed?
- Document backup lifecycle

**HIPAA**: Requires validated backups
- Test recovery monthly
- Document all backup activities
- Encrypt backups in transit and at rest

**Audit Logging**:
```bash
# Log all backup activities
echo "[$(date)] Backup started" >> /var/log/open-notebook-backup.log
# ... backup code ...
echo "[$(date)] Backup completed: $BACKUP_FILE" >> /var/log/open-notebook-backup.log
```

### Cost Optimization

**Cloud Storage Costs**:
- Use cold storage tiers for old backups ($5/TB/month vs $23/TB/month hot)
- Delete backups after retention period
- Compress backups (80-90% reduction typical)
- Estimate: ~$0.50/month for 100GB compressed backups on cold storage

**Example Cost Breakdown**:
- Daily backups: 50MB each
- Compressed: ~10MB each
- 30 days kept: 300MB
- Cost: ~$0.01/month

---

## Troubleshooting

### Backup Fails: "Cannot Connect to Database"

**Cause**: SurrealDB container not running

**Solution**:
```bash
docker-compose ps
docker-compose logs surreal

# Check if port 8000 is listening
netstat -an | grep 8000
```

### Backup File Too Small

**Cause**: Export command returned empty result

**Check**:
```bash
# Verify database has data
docker exec open-notebook surql \
  --conn ws://localhost:8000 \
  --user root \
  --pass root \
  'SELECT COUNT() FROM notebook;'
```

### Recovery Fails: "Permission Denied"

**Cause**: Backup file has wrong permissions

**Solution**:
```bash
chmod 644 /path/to/backup-file.json.gz
chown $(whoami) /path/to/backup-file.json.gz
```

### Disk Space Full

**Cause**: Backups accumulating without cleanup

**Solution**:
```bash
# Delete old backups
find /backups/open-notebook -name "backup-*.json.gz" -mtime +30 -delete

# Check disk usage
du -sh /backups/open-notebook/
```

---

## Command Reference

### Backup Commands

```bash
# Quick backup
docker exec open-notebook surql --conn ws://localhost:8000 --user root --pass root EXPORT | gzip > backup.json.gz

# Verify backup
gunzip -t backup.json.gz && echo "Backup OK"

# List backups
ls -lh /backups/open-notebook/

# Size of backups
du -sh /backups/open-notebook/
```

### Recovery Commands

```bash
# Restore backup
gunzip -c backup.json.gz | docker exec -i open-notebook surql --conn ws://localhost:8000 --user root --pass root

# Verify recovery
docker exec open-notebook surql --conn ws://localhost:8000 --user root --pass root 'SELECT COUNT() FROM notebook;'
```

### Monitoring

```bash
# Check backup file size
stat -c%s /backups/open-notebook/backup-latest.json.gz

# Monitor backup in progress
watch -n 1 'du -h /backups/open-notebook/backup-*.json.gz | tail -5'

# Check when last backup was
ls -lt /backups/open-notebook/ | head -5
```

---

## Getting Help

**If something goes wrong**:

1. **Check the logs**: `docker-compose logs open_notebook`
2. **Verify backups exist**: `ls -lh /backups/open-notebook/`
3. **Test recovery separately**: Use test container approach above
4. **Ask in Discord**: https://discord.gg/37XJPXfz2w
5. **Review this guide**: Search for your error message

---

## Summary

✅ **You should now**:
- Understand backup strategies suitable for your deployment
- Have a working backup script
- Know how to verify backups work
- Be able to recover from common failure scenarios
- Follow best practices for data protection

✅ **Your next steps**:
1. Implement one backup strategy from this guide
2. Test recovery this week
3. Set up automated backups
4. Document your backup procedures
5. Test recovery monthly

**Your research data is precious. Protect it.** 🛡️

---

*Last Updated: 2025-11-26*
*For latest version, see: https://github.com/lfnovo/open-notebook/docs/deployment/backup-recovery.md*
