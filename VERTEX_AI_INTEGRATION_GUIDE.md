# Symfony AI Platform & Agent Integration with Google Vertex AI

## Table of Contents
1. [Overview](#overview)
2. [Service Account Authentication Setup](#service-account-authentication-setup)
3. [Platform Integration](#platform-integration)
4. [Agent Framework](#agent-framework)
5. [Advanced Features](#advanced-features)
6. [Examples](#examples)
7. [Best Practices](#best-practices)
8. [Deployment](#deployment)

## Overview

Symfony AI provides enterprise-grade integration with Google's Vertex AI using service account authentication, enabling secure deployment in GCP environments with proper IAM controls.

### Key Differences: Vertex AI vs Gemini API
- **Vertex AI**: Enterprise solution using GCP service accounts, regional endpoints, IAM controls
- **Gemini API**: Simple API key authentication, global endpoint, suitable for development

### Supported Models in Vertex AI
- `GEMINI_2_5_FLASH` - Latest fast model
- `GEMINI_1_5_FLASH` - Balanced performance
- `GEMINI_1_5_PRO` - High-capability model
- `TEXT_EMBEDDING_005` - Latest embeddings model

## Service Account Authentication Setup

### Prerequisites

```bash
# Install required packages
composer require symfony/ai-platform symfony/ai-agent google/auth
```

### 1. Create Service Account in GCP

```bash
# Set your project ID
export PROJECT_ID="your-project-id"
export SERVICE_ACCOUNT_NAME="symfony-ai-service"

# Create service account
gcloud iam service-accounts create $SERVICE_ACCOUNT_NAME \
    --display-name="Symfony AI Service Account" \
    --project=$PROJECT_ID

# Grant Vertex AI User role
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:$SERVICE_ACCOUNT_NAME@$PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/aiplatform.user"

# Create and download key
gcloud iam service-accounts keys create ~/symfony-ai-key.json \
    --iam-account=$SERVICE_ACCOUNT_NAME@$PROJECT_ID.iam.gserviceaccount.com
```

### 2. Enable Required APIs

```bash
# Enable Vertex AI API
gcloud services enable aiplatform.googleapis.com --project=$PROJECT_ID

# Enable IAM API (if not already enabled)
gcloud services enable iam.googleapis.com --project=$PROJECT_ID
```

### 3. Configure Application Default Credentials

#### Option A: Using Service Account Key File
```bash
# Set environment variable pointing to key file
export GOOGLE_APPLICATION_CREDENTIALS="~/symfony-ai-key.json"
```

#### Option B: Using Workload Identity (GKE)
```yaml
# kubernetes/service-account.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: symfony-app
  annotations:
    iam.gke.io/gcp-service-account: symfony-ai-service@PROJECT_ID.iam.gserviceaccount.com
```

#### Option C: Using Compute Engine Default Service Account
```bash
# When running on Compute Engine, App Engine, or Cloud Run
# No configuration needed - uses default service account
```

### 4. Environment Configuration

```bash
# .env
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=us-central1  # Choose your region
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account-key.json
```

## Platform Integration

### Basic Setup with Service Account

```php
use Symfony\AI\Platform\Bridge\VertexAi\PlatformFactory;
use Symfony\AI\Platform\Bridge\VertexAi\Gemini\Model;
use Google\Auth\ApplicationDefaultCredentials;
use Symfony\Component\HttpClient\HttpClient;

// Create HTTP client with ADC authentication
function createAuthenticatedHttpClient(): HttpClientInterface
{
    $credentials = ApplicationDefaultCredentials::getCredentials([
        'https://www.googleapis.com/auth/cloud-platform'
    ]);
    
    return HttpClient::create([
        'auth_bearer' => $credentials->fetchAuthToken()['access_token']
    ]);
}

// Initialize Vertex AI platform
$platform = PlatformFactory::create(
    location: $_ENV['GOOGLE_CLOUD_LOCATION'],
    projectId: $_ENV['GOOGLE_CLOUD_PROJECT'],
    httpClient: createAuthenticatedHttpClient()
);

// Create model instance
$model = new Model(Model::GEMINI_2_5_FLASH);
```

### Token Refresh Handler

```php
use Google\Auth\CredentialsLoader;
use Symfony\Component\HttpClient\HttpClient;
use Symfony\Contracts\HttpClient\HttpClientInterface;

class VertexAiHttpClient
{
    private CredentialsLoader $credentials;
    private HttpClientInterface $httpClient;
    
    public function __construct()
    {
        $this->credentials = ApplicationDefaultCredentials::getCredentials([
            'https://www.googleapis.com/auth/cloud-platform'
        ]);
    }
    
    public function create(): HttpClientInterface
    {
        // Automatically refresh token on each request
        return HttpClient::create([
            'auth_bearer' => function() {
                $token = $this->credentials->fetchAuthToken();
                return $token['access_token'] ?? null;
            }
        ]);
    }
}
```

### Simple Chat Completion

```php
use Symfony\AI\Platform\Message\Message;
use Symfony\AI\Platform\Message\MessageBag;

$messages = new MessageBag(
    Message::forSystem('You are a helpful assistant.'),
    Message::ofUser('Explain Vertex AI advantages')
);

$result = $platform->invoke($model, $messages);
echo $result->getResult()->getContent();
```

## Agent Framework

### Agent with Vertex AI

```php
use Symfony\AI\Agent\Agent;
use Symfony\AI\Agent\Toolbox\AgentProcessor;
use Symfony\AI\Agent\Toolbox\Toolbox;
use Symfony\AI\Agent\Toolbox\Tool\Clock;
use Psr\Log\LoggerInterface;

// Create agent with Vertex AI backend
$agent = new Agent(
    platform: $platform,
    model: $model,
    inputProcessors: [],
    outputProcessors: [],
    name: 'vertex-agent',
    logger: $logger
);

// Use agent
$result = $agent->call($messages);
```

### Server-Side Tools (Code Execution)

Vertex AI supports server-side code execution for enhanced capabilities:

```php
// Enable code execution tool
$options = [
    'server_tools' => [
        'code_execution' => []
    ]
];

$messages = new MessageBag(
    Message::ofUser('Calculate the factorial of 10 using Python')
);

$result = $platform->invoke($model, $messages, $options);
```

### Custom Tools with IAM Permissions

```php
use Symfony\AI\Agent\Toolbox\Attribute\AsTool;
use Google\Cloud\Storage\StorageClient;

class GCSFileLister
{
    private StorageClient $storage;
    
    public function __construct()
    {
        // Uses service account credentials automatically
        $this->storage = new StorageClient([
            'projectId' => $_ENV['GOOGLE_CLOUD_PROJECT']
        ]);
    }
    
    #[AsTool(
        name: 'list_gcs_files',
        description: 'List files in a GCS bucket'
    )]
    public function listFiles(string $bucketName): array
    {
        $bucket = $this->storage->bucket($bucketName);
        $objects = $bucket->objects();
        
        $files = [];
        foreach ($objects as $object) {
            $files[] = $object->name();
        }
        
        return ['files' => $files];
    }
}
```

## Advanced Features

### Regional Endpoints & Data Residency

```php
// Use specific regional endpoint for data residency
$locations = [
    'us-central1',     // Iowa
    'europe-west4',    // Netherlands
    'asia-northeast1', // Tokyo
    'australia-southeast1' // Sydney
];

$platform = PlatformFactory::create(
    location: 'europe-west4', // Keep data in EU
    projectId: $_ENV['GOOGLE_CLOUD_PROJECT'],
    httpClient: createAuthenticatedHttpClient()
);
```

### VPC Service Controls

```php
// Configure for VPC-SC protected projects
class VPCServiceControlsHttpClient
{
    public function create(): HttpClientInterface
    {
        $credentials = ApplicationDefaultCredentials::getCredentials([
            'https://www.googleapis.com/auth/cloud-platform'
        ]);
        
        return HttpClient::create([
            'auth_bearer' => $credentials->fetchAuthToken()['access_token'],
            'headers' => [
                'X-Goog-User-Project' => $_ENV['GOOGLE_CLOUD_PROJECT'],
            ],
            'proxy' => $_ENV['HTTPS_PROXY'] ?? null, // For private endpoints
        ]);
    }
}
```

### Embeddings with Vertex AI

```php
use Symfony\AI\Platform\Bridge\VertexAi\Embeddings\Model as EmbeddingModel;
use Symfony\AI\Platform\Bridge\VertexAi\Embeddings\TaskType;

$embeddingModel = new EmbeddingModel(
    model: EmbeddingModel::TEXT_EMBEDDING_005,
    taskType: TaskType::RETRIEVAL_DOCUMENT
);

// Generate embeddings
$text = "Symfony is a PHP web framework";
$result = $platform->invoke($embeddingModel, $text);
$embedding = $result->getResult()->getEmbedding();
```

### Structured Output with Response Schema

```php
class AnalysisResult
{
    public string $summary;
    public array $keyPoints;
    public float $confidenceScore;
    public array $recommendations;
}

$options = [
    'response_format' => [
        'json_schema' => [
            'schema' => [
                'type' => 'object',
                'properties' => [
                    'summary' => ['type' => 'string'],
                    'keyPoints' => [
                        'type' => 'array',
                        'items' => ['type' => 'string']
                    ],
                    'confidenceScore' => ['type' => 'number'],
                    'recommendations' => [
                        'type' => 'array',
                        'items' => ['type' => 'string']
                    ]
                ],
                'required' => ['summary', 'keyPoints', 'confidenceScore']
            ]
        ]
    ]
];

$result = $platform->invoke($model, $messages, $options);
$analysis = json_decode($result->getResult()->getContent());
```

### Batch Processing with Vertex AI

```php
class BatchProcessor
{
    private PlatformInterface $platform;
    private Model $model;
    
    public function processBatch(array $items): array
    {
        $results = [];
        
        // Process in parallel with rate limiting
        $chunks = array_chunk($items, 5); // Process 5 at a time
        
        foreach ($chunks as $chunk) {
            $promises = [];
            
            foreach ($chunk as $key => $item) {
                $messages = new MessageBag(
                    Message::ofUser($item)
                );
                
                $promises[$key] = $this->platform->invoke(
                    $this->model,
                    $messages,
                    ['async' => true]
                );
            }
            
            // Wait for chunk to complete
            foreach ($promises as $key => $promise) {
                $results[$key] = $promise->wait();
            }
            
            // Rate limiting between chunks
            usleep(100000); // 100ms delay
        }
        
        return $results;
    }
}
```

## Examples

### 1. Enterprise RAG System with Vertex AI

```php
use Google\Cloud\Storage\StorageClient;
use Symfony\AI\Platform\Bridge\VertexAi\Embeddings\Model as EmbeddingModel;

class EnterpriseRAG
{
    private PlatformInterface $platform;
    private StorageClient $storage;
    private Model $chatModel;
    private Model $embeddingModel;
    
    public function __construct()
    {
        // All using service account auth
        $httpClient = createAuthenticatedHttpClient();
        
        $this->platform = PlatformFactory::create(
            $_ENV['GOOGLE_CLOUD_LOCATION'],
            $_ENV['GOOGLE_CLOUD_PROJECT'],
            $httpClient
        );
        
        $this->storage = new StorageClient([
            'projectId' => $_ENV['GOOGLE_CLOUD_PROJECT']
        ]);
        
        $this->chatModel = new Model(Model::GEMINI_1_5_PRO);
        $this->embeddingModel = new EmbeddingModel(EmbeddingModel::TEXT_EMBEDDING_005);
    }
    
    public function indexDocument(string $content, string $metadata): void
    {
        // Generate embedding
        $result = $this->platform->invoke($this->embeddingModel, $content);
        $embedding = $result->getResult()->getEmbedding();
        
        // Store in GCS
        $bucket = $this->storage->bucket('embeddings-bucket');
        $object = $bucket->upload(json_encode([
            'content' => $content,
            'embedding' => $embedding,
            'metadata' => $metadata,
            'timestamp' => time()
        ]), [
            'name' => 'embeddings/' . uniqid() . '.json'
        ]);
    }
    
    public function query(string $question): string
    {
        // Embed question
        $result = $this->platform->invoke($this->embeddingModel, $question);
        $queryEmbedding = $result->getResult()->getEmbedding();
        
        // Search similar documents (simplified)
        $relevantDocs = $this->searchSimilarDocuments($queryEmbedding);
        
        // Generate answer with context
        $context = implode("\n\n", $relevantDocs);
        $messages = new MessageBag(
            Message::forSystem("Answer based on this context:\n$context"),
            Message::ofUser($question)
        );
        
        $response = $this->platform->invoke($this->chatModel, $messages);
        return $response->getResult()->getContent();
    }
}
```

### 2. Compliance-Aware Agent

```php
class ComplianceAgent
{
    private Agent $agent;
    private LoggerInterface $auditLogger;
    
    public function __construct()
    {
        $platform = PlatformFactory::create(
            location: 'europe-west4', // EU data residency
            projectId: $_ENV['GOOGLE_CLOUD_PROJECT'],
            httpClient: $this->createAuditedHttpClient()
        );
        
        $model = new Model(Model::GEMINI_1_5_PRO);
        
        $this->agent = new Agent(
            platform: $platform,
            model: $model,
            inputProcessors: [new ComplianceInputProcessor()],
            outputProcessors: [new PIIRedactionProcessor()],
            logger: $this->auditLogger
        );
    }
    
    private function createAuditedHttpClient(): HttpClientInterface
    {
        return new AuditingHttpClient(
            createAuthenticatedHttpClient(),
            $this->auditLogger
        );
    }
    
    public function process(string $input, array $context): string
    {
        // Log request for compliance
        $this->auditLogger->info('AI request initiated', [
            'user' => $context['user_id'],
            'department' => $context['department'],
            'timestamp' => time(),
            'data_classification' => $context['classification']
        ]);
        
        $messages = new MessageBag(
            Message::forSystem('Follow GDPR and data protection guidelines.'),
            Message::ofUser($input)
        );
        
        $result = $this->agent->call($messages);
        
        // Log response for audit
        $this->auditLogger->info('AI response generated', [
            'user' => $context['user_id'],
            'response_length' => strlen($result->getContent()),
            'timestamp' => time()
        ]);
        
        return $result->getContent();
    }
}
```

### 3. Multi-Region Failover System

```php
class MultiRegionVertexAI
{
    private array $platforms = [];
    private array $regions = [
        'primary' => 'us-central1',
        'secondary' => 'europe-west4',
        'tertiary' => 'asia-northeast1'
    ];
    
    public function __construct()
    {
        $httpClient = createAuthenticatedHttpClient();
        
        foreach ($this->regions as $priority => $region) {
            $this->platforms[$priority] = PlatformFactory::create(
                location: $region,
                projectId: $_ENV['GOOGLE_CLOUD_PROJECT'],
                httpClient: $httpClient
            );
        }
    }
    
    public function invoke(Model $model, MessageBag $messages): ResultInterface
    {
        foreach ($this->platforms as $priority => $platform) {
            try {
                return $platform->invoke($model, $messages);
            } catch (\Exception $e) {
                $this->logger->warning("Region {$this->regions[$priority]} failed", [
                    'error' => $e->getMessage()
                ]);
                
                if ($priority === 'tertiary') {
                    throw new \RuntimeException('All regions failed');
                }
            }
        }
    }
}
```

## Best Practices

### 1. Service Account Security

```php
class SecureVertexAIFactory
{
    public static function create(): Platform
    {
        // Validate service account has minimum required permissions
        self::validateServiceAccountPermissions();
        
        // Use short-lived tokens
        $credentials = ApplicationDefaultCredentials::getCredentials([
            'https://www.googleapis.com/auth/cloud-platform'
        ]);
        
        // Create HTTP client with automatic token refresh
        $httpClient = HttpClient::create([
            'auth_bearer' => function() use ($credentials) {
                $token = $credentials->fetchAuthToken();
                
                // Check token expiry
                if (isset($token['expires_in']) && $token['expires_in'] < 60) {
                    // Force refresh if expiring soon
                    $credentials->updateToken();
                    $token = $credentials->fetchAuthToken();
                }
                
                return $token['access_token'];
            }
        ]);
        
        return PlatformFactory::create(
            location: $_ENV['GOOGLE_CLOUD_LOCATION'],
            projectId: $_ENV['GOOGLE_CLOUD_PROJECT'],
            httpClient: $httpClient
        );
    }
    
    private static function validateServiceAccountPermissions(): void
    {
        // Check that service account has required roles
        $requiredRoles = [
            'roles/aiplatform.user',
            'roles/logging.logWriter' // For audit logs
        ];
        
        // Implementation would check IAM policies
    }
}
```

### 2. IAM Best Practices

```yaml
# terraform/iam.tf
resource "google_service_account" "symfony_ai" {
  account_id   = "symfony-ai-service"
  display_name = "Symfony AI Service Account"
  project      = var.project_id
}

# Minimum required role
resource "google_project_iam_member" "vertex_ai_user" {
  project = var.project_id
  role    = "roles/aiplatform.user"
  member  = "serviceAccount:${google_service_account.symfony_ai.email}"
}

# Additional role for logging
resource "google_project_iam_member" "log_writer" {
  project = var.project_id
  role    = "roles/logging.logWriter"
  member  = "serviceAccount:${google_service_account.symfony_ai.email}"
}

# Custom role with minimal permissions
resource "google_project_iam_custom_role" "symfony_ai_minimal" {
  role_id     = "symfonyAiMinimal"
  title       = "Symfony AI Minimal Permissions"
  permissions = [
    "aiplatform.endpoints.predict",
    "aiplatform.endpoints.explain"
  ]
}
```

### 3. Monitoring & Logging

```php
class MonitoredVertexAI
{
    private MetricsInterface $metrics;
    private LoggerInterface $logger;
    
    public function invoke(Model $model, MessageBag $messages): ResultInterface
    {
        $startTime = microtime(true);
        $requestId = uniqid('vertex-ai-');
        
        $this->logger->info('Vertex AI request started', [
            'request_id' => $requestId,
            'model' => $model->getName(),
            'location' => $_ENV['GOOGLE_CLOUD_LOCATION'],
            'project' => $_ENV['GOOGLE_CLOUD_PROJECT']
        ]);
        
        try {
            $result = $this->platform->invoke($model, $messages);
            
            $duration = microtime(true) - $startTime;
            
            // Send metrics
            $this->metrics->increment('vertex_ai.requests.success');
            $this->metrics->histogram('vertex_ai.request.duration', $duration);
            
            // Log success
            $this->logger->info('Vertex AI request completed', [
                'request_id' => $requestId,
                'duration' => $duration,
                'tokens' => $result->getMetadata()['token_usage'] ?? null
            ]);
            
            return $result;
            
        } catch (\Exception $e) {
            $this->metrics->increment('vertex_ai.requests.error');
            
            $this->logger->error('Vertex AI request failed', [
                'request_id' => $requestId,
                'error' => $e->getMessage(),
                'duration' => microtime(true) - $startTime
            ]);
            
            throw $e;
        }
    }
}
```

### 4. Cost Optimization

```php
class CostOptimizedVertexAI
{
    private array $modelTiers = [
        'simple' => Model::GEMINI_2_5_FLASH,    // Cheapest
        'balanced' => Model::GEMINI_1_5_FLASH,   // Balanced
        'complex' => Model::GEMINI_1_5_PRO       // Most capable
    ];
    
    public function selectModel(string $query): Model
    {
        // Analyze query complexity
        $wordCount = str_word_count($query);
        $hasCode = preg_match('/```/', $query);
        $hasComplexRequest = preg_match('/analyze|compare|evaluate/i', $query);
        
        if ($wordCount < 50 && !$hasCode && !$hasComplexRequest) {
            return new Model($this->modelTiers['simple']);
        } elseif ($wordCount < 200 && !$hasComplexRequest) {
            return new Model($this->modelTiers['balanced']);
        } else {
            return new Model($this->modelTiers['complex']);
        }
    }
}
```

## Deployment

### 1. Cloud Run Deployment

```dockerfile
# Dockerfile
FROM php:8.3-fpm

# Install dependencies
RUN apt-get update && apt-get install -y \
    git \
    zip \
    unzip

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Copy application
WORKDIR /app
COPY . .

# Install PHP dependencies
RUN composer install --no-dev --optimize-autoloader

# No need to copy service account key - uses metadata server
ENV GOOGLE_APPLICATION_CREDENTIALS=""

CMD ["php-fpm"]
```

```yaml
# cloud-run-service.yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: symfony-ai-app
spec:
  template:
    metadata:
      annotations:
        run.googleapis.com/execution-environment: gen2
    spec:
      serviceAccountName: symfony-ai-service@PROJECT_ID.iam.gserviceaccount.com
      containers:
      - image: gcr.io/PROJECT_ID/symfony-ai-app
        env:
        - name: GOOGLE_CLOUD_PROJECT
          value: PROJECT_ID
        - name: GOOGLE_CLOUD_LOCATION
          value: us-central1
```

### 2. GKE Deployment with Workload Identity

```yaml
# kubernetes/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: symfony-ai
spec:
  replicas: 3
  selector:
    matchLabels:
      app: symfony-ai
  template:
    metadata:
      labels:
        app: symfony-ai
    spec:
      serviceAccountName: symfony-ai-ksa
      containers:
      - name: app
        image: gcr.io/PROJECT_ID/symfony-ai:latest
        env:
        - name: GOOGLE_CLOUD_PROJECT
          value: PROJECT_ID
        - name: GOOGLE_CLOUD_LOCATION
          value: us-central1
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

```bash
# Setup Workload Identity
kubectl create serviceaccount symfony-ai-ksa

kubectl annotate serviceaccount symfony-ai-ksa \
    iam.gke.io/gcp-service-account=symfony-ai-service@PROJECT_ID.iam.gserviceaccount.com

gcloud iam service-accounts add-iam-policy-binding \
    symfony-ai-service@PROJECT_ID.iam.gserviceaccount.com \
    --role roles/iam.workloadIdentityUser \
    --member "serviceAccount:PROJECT_ID.svc.id.goog[default/symfony-ai-ksa]"
```

### 3. App Engine Deployment

```yaml
# app.yaml
runtime: php83
env: standard

instance_class: F2

automatic_scaling:
  min_instances: 1
  max_instances: 10

env_variables:
  GOOGLE_CLOUD_PROJECT: "PROJECT_ID"
  GOOGLE_CLOUD_LOCATION: "us-central1"

# Service account specified in deploy command
```

```bash
# Deploy with service account
gcloud app deploy --service-account=symfony-ai-service@PROJECT_ID.iam.gserviceaccount.com
```

## Troubleshooting

### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| "Permission denied" error | Check service account has `roles/aiplatform.user` role |
| "Invalid authentication credentials" | Verify GOOGLE_APPLICATION_CREDENTIALS path |
| "API not enabled" | Run `gcloud services enable aiplatform.googleapis.com` |
| Token expiry errors | Implement automatic token refresh |
| Regional availability | Check model availability in your region |
| Quota exceeded | Request quota increase in Cloud Console |
| VPC-SC violations | Add project to VPC-SC perimeter |

### Debug Authentication

```php
// Debug helper to check authentication
class AuthDebugger
{
    public static function checkAuth(): array
    {
        try {
            $credentials = ApplicationDefaultCredentials::getCredentials([
                'https://www.googleapis.com/auth/cloud-platform'
            ]);
            
            $token = $credentials->fetchAuthToken();
            
            return [
                'authenticated' => true,
                'token_exists' => isset($token['access_token']),
                'expires_in' => $token['expires_in'] ?? null,
                'service_account' => $credentials->getClientName()
            ];
        } catch (\Exception $e) {
            return [
                'authenticated' => false,
                'error' => $e->getMessage()
            ];
        }
    }
}
```

## Resources

- [Vertex AI Documentation](https://cloud.google.com/vertex-ai/docs)
- [Service Account Best Practices](https://cloud.google.com/iam/docs/service-account-best-practices)
- [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [Vertex AI Quotas & Limits](https://cloud.google.com/vertex-ai/docs/quotas)
- [Regional Endpoints](https://cloud.google.com/vertex-ai/docs/general/locations)
- [VPC Service Controls](https://cloud.google.com/vpc-service-controls/docs)