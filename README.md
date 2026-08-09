

```markdown
# PhotoPipe — Event-Driven Image Processing

## Overview
Event-driven image processing pipeline using Azure Event Grid and Azure Functions. Uploads to Blob Storage automatically trigger metadata extraction and audit logging.

## Architecture
```
Upload → Blob Storage → Event Grid → process-image → image-results
                                  → audit-log    → Table Storage
```

## Azure Resources

### Storage Account
| Container | Purpose | Access |
|-----------|---------|--------|
| `image-uploads` | User uploads | Blob (public) |
| `image-results` | Processed metadata | Private |
| `processinglog` | Audit log (Table) | Auto-created |

### Event Grid Subscriptions
| Name | Filter | Endpoint |
|------|--------|----------|
| `process-image-sub` | `.png` | process-image |
| `process-image-jpg-sub` | `.jpg` | process-image |
| `audit-log-sub` | All files | audit-log |

### Function Endpoints
| Endpoint | Description |
|----------|-------------|
| `/api/health` | Health check |
| `/api/get-results` | Processing results |
| `/api/get-audit-log` | Audit log entries |

## Setup Instructions

### 1. Create Storage Account
- Name: `yournamephotopipe` (unique)
- Enable **Allow Blob anonymous access**
- Create containers: `image-uploads` (Blob access), `image-results` (Private)
- Configure CORS: `*` with GET, PUT, OPTIONS, HEAD
- Copy connection string from Access Keys

### 2. Deploy Function App
- Runtime: Python 3.10/3.12
- Plan: Flex Consumption (Linux)
- Add environment variable: `STORAGE_CONNECTION_STRING`
- Configure CORS: `*`

### 3. Create Event Grid System Topic
- Type: Storage Accounts
- Name: `photopipe-blob-events`
- Resource: Your storage account

### 4. Create Subscriptions
| Name | Subject Begins With | Subject Ends With | Endpoint |
|------|-------------------|-------------------|----------|
| `process-image-sub` | `/blobServices/default/containers/image-uploads` | `.png` | process-image |
| `process-image-jpg-sub` | `/blobServices/default/containers/image-uploads` | `.jpg` | process-image |
| `audit-log-sub` | `/blobServices/default/containers/image-uploads` | (empty) | audit-log |

### 5. Configure Web Client
Open `client.html` and set:
- Storage account name
- SAS token (generate from Shared Access Signature)
- Function App URL: `https://yourname-photopipe-func.azurewebsites.net`

## Testing
| File Type | Results Tab | Audit Log Tab |
|-----------|-------------|---------------|
| `.jpg` | ✅ | ✅ |
| `.png` | ✅ | ✅ |
| `.txt` / `.pdf` | ❌ | ✅ |

## Files
| File | Description |
|------|-------------|
| `function_app.py` | Azure Functions code |
| `client.html` | Web client interface |
| `requirements.txt` | Python dependencies |
| `test-function.http` | REST client tests |
| `host.json` | Functions host config |

## Environment Variables
| Variable | Description |
|----------|-------------|
| `STORAGE_CONNECTION_STRING` | Storage account connection string |

## Deployment
From VS Code:
```
F1 → Azure Functions: Deploy to Function App
```

## Author
CST8917 — Serverless Applications | Spring/Summer 2026
```

---
##  Video Demo
[Video Demo Link](https://youtu.be/pKuP5pM6Au0)

## Add to Your Repository

```bash
cd ~/PhotoPipeFunctionApp
cat > README.md << 'EOF'
[PASTE THE ABOVE CONTENT HERE]
EOF

# Add and commit
git add README.md
git commit -m "Add README with setup instructions"
git push
```

---

