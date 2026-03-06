# Workflow: OCI Project Setup

## Purpose
Set up OCI tenancy structure, compartments, IAM, and local development environment for an AI workload.

## Prerequisites
- OCI tenancy with required service limits
- OCI CLI installed: `pip install oci-cli && oci setup config`
- Terraform installed (for infrastructure as code)

---

## Step 1: Compartment Structure

```bash
# Create compartment hierarchy
oci iam compartment create \
  --compartment-id $TENANCY_OCID \
  --name "ai-workloads" \
  --description "AI and GenAI workloads"

# Note the compartment OCID from the output
export COMPARTMENT_ID="ocid1.compartment.oc1..xxx"
```

Or via Terraform (see `workflows/35-oci-security-review.md` for full IAM Terraform).

---

## Step 2: API Key Setup

```bash
# Generate API key pair (development use)
mkdir -p ~/.oci
openssl genrsa -out ~/.oci/oci_api_key.pem 2048
chmod 600 ~/.oci/oci_api_key.pem
openssl rsa -pubout -in ~/.oci/oci_api_key.pem -out ~/.oci/oci_api_key_public.pem

# Upload public key to OCI Console:
# Identity → Users → [your user] → API Keys → Add API Key
```

Config file `~/.oci/config`:
```ini
[DEFAULT]
user=ocid1.user.oc1..xxx
fingerprint=xx:xx:xx:xx:xx
tenancy=ocid1.tenancy.oc1..xxx
region=us-chicago-1
key_file=~/.oci/oci_api_key.pem
```

---

## Step 3: Environment Variables

```bash
# Add to ~/.bashrc or ~/.zshrc
export OCI_COMPARTMENT_ID="ocid1.compartment.oc1..xxx"
export OCI_REGION="us-chicago-1"
export OCI_GENAI_ENDPOINT="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"

# For Oracle AI Database 26ai (ADB)
export ADB_WALLET_PATH="$HOME/.oci/adb_wallet"
export ADB_DSN="your_db_low"  # From wallet tnsnames.ora
export ADB_USER="ADMIN"
```

---

## Step 4: Python SDK Setup

```bash
pip install oci oracledb python-dotenv
```

Test connectivity:
```python
import oci

config = oci.config.from_file()
identity = oci.identity.IdentityClient(config)
tenancy = identity.get_tenancy(config["tenancy"])
print(f"Connected to: {tenancy.data.name}")
print(f"Home region: {tenancy.data.home_region_key}")
```

---

## Step 5: OCI GenAI Connectivity Test

```python
import oci
from oci.generative_ai_inference import GenerativeAiInferenceClient
from oci.generative_ai_inference import models as genai_models

config = oci.config.from_file()

# IMPORTANT: Verify current model IDs at:
# https://docs.oracle.com/en-us/iaas/Content/generative-ai/pretrained-models.htm
TEST_MODEL_ID = "cohere.command-a-03-2025"  # Replace with verified current ID
COMPARTMENT_ID = config.get("tenancy")  # Or your specific compartment

client = GenerativeAiInferenceClient(
    config=config,
    service_endpoint=f"https://inference.generativeai.{config['region']}.oci.oraclecloud.com"
)

chat_request = genai_models.CohereChatRequest(
    message="Hello! Are you working?",
    max_tokens=50
)

response = client.chat(genai_models.ChatDetails(
    compartment_id=COMPARTMENT_ID,
    serving_mode=genai_models.OnDemandServingMode(model_id=TEST_MODEL_ID),
    chat_request=chat_request
))

print("OCI GenAI connected:", response.data.chat_response.text[:100])
```

---

## Step 6: Oracle AI Database 26ai Connection

```python
import oracledb
import os

# Thick mode required for wallets
oracledb.init_oracle_client()

connection = oracledb.connect(
    user=os.environ["ADB_USER"],
    password=os.environ["ADB_PASSWORD"],
    dsn=os.environ["ADB_DSN"],
    wallet_location=os.environ["ADB_WALLET_PATH"],
    wallet_password=os.environ["ADB_WALLET_PASSWORD"]
)

cursor = connection.cursor()
cursor.execute("SELECT BANNER FROM V$VERSION WHERE ROWNUM = 1")
row = cursor.fetchone()
print(f"Connected to: {row[0]}")  # Should show: Oracle AI Database 26ai
```

---

## Step 7: Verify Service Limits

```bash
# Check GenAI service limits in your region
oci limits value list \
  --compartment-id $TENANCY_OCID \
  --service-name generative-ai \
  --output table

# Check if you need to request limit increases before starting
# Limits to watch: on-demand token rate, embedding requests per minute
```

---

## Project Folder Structure

```
your-project/
├── AGENTS.md                    # This config (auto-loaded by Codex)
├── src/
│   ├── genai/                   # OCI GenAI integration
│   ├── rag/                     # RAG pipeline
│   ├── agents/                  # Agent definitions
│   └── utils/                   # Shared utilities
├── terraform/                   # Infrastructure as code
├── workflows/                   # Reference to this repo's workflows
├── clients/                     # Customer deliverables (gitignored)
│   └── [CODE]/
└── .env.example                 # Template (never commit .env)
```

`.env.example`:
```
OCI_COMPARTMENT_ID=ocid1.compartment.oc1..xxx
OCI_REGION=us-chicago-1
ADB_DSN=your_db_low
ADB_USER=ADMIN
ADB_WALLET_PATH=/path/to/wallet
```
