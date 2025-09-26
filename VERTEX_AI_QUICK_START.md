# Vertex AI Quick Start Guide with Service Account Auth

## 5-Minute Setup with GCloud CLI

### Prerequisites
- Google Cloud Project with billing enabled
- `gcloud` CLI installed and configured
- PHP 8.1+ with Composer

### 1. Quick Setup Script

```bash
#!/bin/bash
# save as: setup-vertex-ai.sh

# Set your configuration
PROJECT_ID="your-project-id"
SERVICE_ACCOUNT="symfony-ai"
KEY_PATH="./service-account-key.json"
LOCATION="us-central1"

# Create service account
gcloud iam service-accounts create $SERVICE_ACCOUNT \
    --display-name="Symfony AI Service" \
    --project=$PROJECT_ID

# Grant Vertex AI permissions
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:$SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/aiplatform.user"

# Enable Vertex AI API
gcloud services enable aiplatform.googleapis.com --project=$PROJECT_ID

# Create key
gcloud iam service-accounts keys create $KEY_PATH \
    --iam-account=$SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com

echo "Setup complete! Key saved to: $KEY_PATH"
```

### 2. Install Dependencies

```bash
composer require symfony/ai-platform symfony/ai-agent google/auth
```

### 3. Environment Setup

```bash
# .env
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_APPLICATION_CREDENTIALS=./service-account-key.json
```

### 4. Test Connection

```php
<?php
// test-vertex.php
require 'vendor/autoload.php';

use Symfony\AI\Platform\Bridge\VertexAi\PlatformFactory;
use Symfony\AI\Platform\Bridge\VertexAi\Gemini\Model;
use Symfony\AI\Platform\Message\Message;
use Symfony\AI\Platform\Message\MessageBag;
use Google\Auth\ApplicationDefaultCredentials;
use Symfony\Component\HttpClient\HttpClient;

// Load environment variables
$dotenv = new \Symfony\Component\Dotenv\Dotenv();
$dotenv->load(__DIR__.'/.env');

// Create authenticated HTTP client
function getAuthClient() {
    $credentials = ApplicationDefaultCredentials::getCredentials([
        'https://www.googleapis.com/auth/cloud-platform'
    ]);
    
    return HttpClient::create([
        'auth_bearer' => $credentials->fetchAuthToken()['access_token']
    ]);
}

try {
    // Initialize Vertex AI
    $platform = PlatformFactory::create(
        location: $_ENV['GOOGLE_CLOUD_LOCATION'],
        projectId: $_ENV['GOOGLE_CLOUD_PROJECT'],
        httpClient: getAuthClient()
    );
    
    $model = new Model(Model::GEMINI_2_5_FLASH);
    
    // Test message
    $messages = new MessageBag(
        Message::ofUser('Say "Hello from Vertex AI!"')
    );
    
    $result = $platform->invoke($model, $messages);
    echo "✅ Success: " . $result->getResult()->getContent() . PHP_EOL;
    
} catch (\Exception $e) {
    echo "❌ Error: " . $e->getMessage() . PHP_EOL;
}
```

Run: `php test-vertex.php`

## Production Deployment Options

### Option A: Cloud Run (Serverless)

```bash
# Deploy to Cloud Run (no key file needed)
gcloud run deploy symfony-ai \
    --source . \
    --service-account=$SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com \
    --region=$LOCATION \
    --set-env-vars="GOOGLE_CLOUD_PROJECT=$PROJECT_ID,GOOGLE_CLOUD_LOCATION=$LOCATION"
```

### Option B: GKE with Workload Identity

```bash
# Create GKE cluster with Workload Identity
gcloud container clusters create symfony-cluster \
    --workload-pool=$PROJECT_ID.svc.id.goog \
    --region=$LOCATION

# Bind service accounts
kubectl annotate serviceaccount default \
    iam.gke.io/gcp-service-account=$SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com

gcloud iam service-accounts add-iam-policy-binding \
    $SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com \
    --role=roles/iam.workloadIdentityUser \
    --member="serviceAccount:$PROJECT_ID.svc.id.goog[default/default]"
```

### Option C: Compute Engine

```bash
# Create VM with service account
gcloud compute instances create symfony-ai-vm \
    --service-account=$SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com \
    --scopes=https://www.googleapis.com/auth/cloud-platform \
    --zone=$LOCATION-a
```

## Common Examples

### 1. Basic Chat

```php
use Symfony\AI\Platform\Bridge\VertexAi\PlatformFactory;
use Symfony\AI\Platform\Bridge\VertexAi\Gemini\Model;
use Symfony\AI\Platform\Message\Message;
use Symfony\AI\Platform\Message\MessageBag;

$platform = PlatformFactory::create(
    $_ENV['GOOGLE_CLOUD_LOCATION'],
    $_ENV['GOOGLE_CLOUD_PROJECT'],
    getAuthClient()
);

$model = new Model(Model::GEMINI_2_5_FLASH);

$messages = new MessageBag(
    Message::ofUser('What are the benefits of using Vertex AI?')
);

$result = $platform->invoke($model, $messages);
echo $result->getResult()->getContent();
```

### 2. With Agent & Tools

```php
use Symfony\AI\Agent\Agent;
use Symfony\AI\Agent\Toolbox\AgentProcessor;
use Symfony\AI\Agent\Toolbox\Tool\Clock;
use Symfony\AI\Agent\Toolbox\Toolbox;

$toolbox = new Toolbox([new Clock()]);
$processor = new AgentProcessor($toolbox);

$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [$processor],
    outputProcessors: [$processor]
);

$messages = new MessageBag(
    Message::ofUser('What time is it?')
);

$result = $agent->call($messages);
echo $result->getContent();
```

### 3. Multimodal Input

```php
use Symfony\AI\Platform\Message\Content\Image;

$messages = new MessageBag(
    Message::ofUser([
        'Analyze this image:',
        Image::fromPath('/path/to/image.jpg')
    ])
);

$result = $platform->invoke($model, $messages);
```

### 4. Embeddings

```php
use Symfony\AI\Platform\Bridge\VertexAi\Embeddings\Model as EmbeddingModel;

$embeddingModel = new EmbeddingModel(EmbeddingModel::TEXT_EMBEDDING_005);

$text = "Symfony is a PHP web framework";
$result = $platform->invoke($embeddingModel, $text);
$embedding = $result->getResult()->getEmbedding();

echo "Embedding dimension: " . count($embedding) . PHP_EOL;
```

## Authentication Methods Comparison

| Method | Use Case | Pros | Cons |
|--------|----------|------|------|
| Service Account Key | Development, On-premises | Easy setup | Key management required |
| Application Default Credentials | Cloud environments | No key files | Cloud-only |
| Workload Identity | GKE | Most secure | Complex setup |
| Compute Engine Default | GCE VMs | Automatic | Limited to GCE |

## Security Checklist

- [ ] Never commit service account keys to git
- [ ] Use least privilege IAM roles
- [ ] Rotate keys regularly (if using key files)
- [ ] Enable audit logging
- [ ] Use VPC Service Controls for sensitive data
- [ ] Implement request/response logging
- [ ] Monitor API usage and costs

## Troubleshooting

### Quick Diagnosis Script

```php
<?php
// diagnose.php
require 'vendor/autoload.php';

use Google\Auth\ApplicationDefaultCredentials;

echo "=== Vertex AI Diagnosis ===\n\n";

// Check environment variables
echo "1. Environment Variables:\n";
$required = ['GOOGLE_CLOUD_PROJECT', 'GOOGLE_CLOUD_LOCATION'];
foreach ($required as $var) {
    $value = $_ENV[$var] ?? 'NOT SET';
    echo "   $var: $value\n";
}

// Check credentials
echo "\n2. Credentials:\n";
try {
    $keyFile = $_ENV['GOOGLE_APPLICATION_CREDENTIALS'] ?? null;
    if ($keyFile) {
        echo "   Key file: $keyFile\n";
        echo "   Exists: " . (file_exists($keyFile) ? 'Yes' : 'No') . "\n";
    }
    
    $credentials = ApplicationDefaultCredentials::getCredentials([
        'https://www.googleapis.com/auth/cloud-platform'
    ]);
    $token = $credentials->fetchAuthToken();
    echo "   Auth: SUCCESS\n";
    echo "   Token expires in: " . ($token['expires_in'] ?? 'unknown') . " seconds\n";
} catch (\Exception $e) {
    echo "   Auth: FAILED - " . $e->getMessage() . "\n";
}

// Check API connectivity
echo "\n3. API Connectivity:\n";
try {
    $platform = PlatformFactory::create(
        $_ENV['GOOGLE_CLOUD_LOCATION'],
        $_ENV['GOOGLE_CLOUD_PROJECT'],
        getAuthClient()
    );
    echo "   Platform: CREATED\n";
    
    $model = new Model(Model::GEMINI_2_5_FLASH);
    $messages = new MessageBag(Message::ofUser('test'));
    $result = $platform->invoke($model, $messages);
    echo "   API Call: SUCCESS\n";
} catch (\Exception $e) {
    echo "   API Call: FAILED - " . $e->getMessage() . "\n";
}
```

Run: `php diagnose.php`

## Next Steps

1. **Add monitoring**: Implement logging and metrics
2. **Setup CI/CD**: Automate deployments
3. **Add caching**: Reduce API calls and costs
4. **Implement retry logic**: Handle transient failures
5. **Review security**: Follow GCP security best practices

## Useful Commands

```bash
# List service accounts
gcloud iam service-accounts list

# Check API status
gcloud services list --enabled | grep aiplatform

# View quotas
gcloud compute project-info describe --project=$PROJECT_ID

# Test authentication
gcloud auth application-default print-access-token

# View audit logs
gcloud logging read "resource.type=aiplatform.googleapis.com"
```

## Links

- [Vertex AI Pricing](https://cloud.google.com/vertex-ai/pricing)
- [Service Account Setup](https://cloud.google.com/iam/docs/service-account-creds)
- [Vertex AI Quotas](https://cloud.google.com/vertex-ai/docs/quotas)
- [PHP Google Auth Library](https://github.com/googleapis/google-auth-library-php)