# AI Content Creator Agent - Wiki

Welcome to the comprehensive wiki for the AI Content Creator Agent! This document serves as your complete guide to understanding, setting up, and mastering the automated content creation workflow.

## 📚 Table of Contents

- [Quick Start Guide](#-quick-start-guide)
- [Architecture Overview](#-architecture-overview)
- [Detailed Setup Guides](#-detailed-setup-guides)
- [Workflow Components](#-workflow-components)
- [API Integrations](#-api-integrations)
- [Customization Guide](#-customization-guide)
- [Troubleshooting](#-troubleshooting)
- [Advanced Configuration](#-advanced-configuration)
- [Performance Optimization](#-performance-optimization)
- [Use Cases & Examples](#-use-cases--examples)
- [FAQ](#-frequently-asked-questions)
- [Glossary](#-glossary)

## 🚀 Quick Start Guide

### What You'll Need (5 minutes)

1. A server or local machine with Docker
2. A domain name (for SSL setup)
3. API accounts for: Gemini, WordPress, LinkedIn, Google Drive

### Fastest Setup (15 minutes)

```bash
# 1. Clone and setup
git clone https://github.com/beydah/AI-Agent_Content-Creator.git
cd AI-Agent_Content-Creator

# 2. Run automated setup
chmod +x setup.sh
./setup.sh your-domain.com

# 3. Import workflow to n8n
# Visit https://your-domain.com
# Import AI-Agent_Content-Creator_Public.json
```

### First Content Generation (5 minutes)

1. Configure API credentials in n8n
2. Click the manual trigger
3. Watch your content get created and published!

## 🏗️ Architecture Overview

### System Components

```mermaid
graph TB
    A[Manual Trigger] --> B[WordPress Content Fetch]
    B --> C[AI Content Generation]
    C --> D[Image Generation]
    C --> E[Content Processing]
    D --> F[Google Drive Upload]
    E --> G[WordPress Publishing]
    E --> H[LinkedIn Publishing]

    subgraph "External APIs"
        I[Google Gemini AI]
        J[WordPress API]
        K[LinkedIn API]
        L[Google Drive API]
    end

    C --> I
    G --> J
    H --> K
    F --> L
```

### Data Flow

1. **Input**: Manual trigger or scled execution
2. **Context**: Retrieves latest WordPress post for context
3. **Generation**: AI creates title, content, and image prompt
4. **Processing**: Content is cleaned and formatted
5. **Publishing**: Simultaneous publishing to multiple platforms
6. **Storage**: Images stored in Google Drive for future use

### Technology Stack

| Component            | Technology    | Purpose                      |
| -------------------- | ------------- | ---------------------------- |
| **Orchestration**    | n8n           | Workflow automation          |
| **AI Engine**        | Google Gemini | Content and image generation |
| **Database**         | PostgreSQL    | n8n data storage             |
| **Web Server**       | Nginx         | Reverse proxy and SSL        |
| **Containerization** | Docker        | Application deployment       |
| **SSL**              | Let's Encrypt | HTTPS certificates           |

## 📖 Detailed Setup Guides

### 1. Infrastructure Setup

#### Server Requirements

- **Minimum**: 2 CPU cores, 4GB RAM, 20GB storage
- **Recommended**: 4 CPU cores, 8GB RAM, 50GB storage
- **OS**: Ubuntu 20.04+, CentOS 8+, or Docker-compatible system

#### Domain Configuration

```bash
# DNS A Record setup
your-domain.com    A    YOUR_SERVER_IP
www.your-domain.com CNAME your-domain.com
```

### 2. Docker Environment

#### Production Docker Compose

```yaml
version: "3.8"

services:
  traefik:
    image: traefik:v2.9
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.myresolver.acme.tlschallenge=true"
      - "--certificatesresolvers.myresolver.acme.email=your-email@domain.com"
      - "--certificatesresolvers.myresolver.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "./letsencrypt:/letsencrypt"
    labels:
      - "traefik.http.routers.api.rule=Host(`traefik.your-domain.com`)"

  postgres:
    image: postgres:13-alpine
    restart: always
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h localhost -U n8n"]
      interval: 5s
      timeout: 5s
      retries: 10

  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    environment:
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${DB_PASSWORD}
      - N8N_HOST=your-domain.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://your-domain.com/
      - GENERIC_TIMEZONE=UTC
      - N8N_LOG_LEVEL=info
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.n8n.rule=Host(`your-domain.com`)"
      - "traefik.http.routers.n8n.tls=true"
      - "traefik.http.routers.n8n.tls.certresolver=myresolver"

volumes:
  postgres_data:
  n8n_data:
```

### 3. API Configuration Deep Dive

#### Google Gemini API Setup

```bash
# 1. Enable APIs in Google Cloud Console
gcloud services enable aiplatform.googleapis.com
gcloud services enable generativelanguage.googleapis.com

# 2. Create API key
gcloud alpha services api-keys create \
    --display-name="n8n-content-creator" \
    --api-target=service=generativelanguage.googleapis.com

# 3. Set environment variable
export GEMINI_API_KEY="your-api-key-here"
```

#### WordPress API Advanced Setup

```php
// Add to WordPress functions.php for enhanced security
function restrict_api_access($result) {
    if (!is_user_logged_in() && !current_user_can('edit_posts')) {
        return new WP_Error('rest_forbidden', 'Access denied', array('status' => 401));
    }
    return $result;
}
add_filter('rest_authentication_errors', 'restrict_api_access');

// Custom endpoint for content creation
function register_content_creation_endpoint() {
    register_rest_route('custom/v1', '/create-post', array(
        'methods' => 'POST',
        'callback' => 'handle_content_creation',
        'permission_callback' => function() {
            return current_user_can('edit_posts');
        }
    ));
}
add_action('rest_api_init', 'register_content_creation_endpoint');
```

#### LinkedIn API Company Page Setup

```javascript
// LinkedIn API configuration for company pages
const linkedinConfig = {
  clientId: "your-client-id",
  clientSecret: "your-client-secret",
  redirectUri: "https://your-domain.com/auth/linkedin/callback",
  scope: ["w_member_social", "w_organization_social"],
  companyId: "your-company-id",
};

// Post to company page
const postToCompany = async (content, companyId) => {
  const response = await fetch("https://api.linkedin.com/v2/shares", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${accessToken}`,
      "Content-Type": "application/json",
      "X-Restli-Protocol-Version": "2.0.0",
    },
    body: JSON.stringify({
      owner: `urn:li:organization:${companyId}`,
      text: { text: content },
      distribution: {
        linkedInDistributionTarget: {},
      },
    }),
  });
};
```

## 🔧 Workflow Components

### Node Breakdown

#### 1. Manual Trigger Node

```json
{
  "name": "Manual Trigger",
  "type": "n8n-nodes-base.manualTrigger",
  "purpose": "Initiates the workflow execution",
  "configuration": {
    "schedule": "Optional cron expression for automation"
  }
}
```

#### 2. WordPress Content Fetcher

```json
{
  "name": "Get Latest Post",
  "type": "n8n-nodes-base.wordpress",
  "purpose": "Retrieves context from latest WordPress post",
  "parameters": {
    "operation": "getAll",
    "limit": 1,
    "options": {
      "categories": [1, 5, 6, 220, 3],
      "order": "desc",
      "status": "publish"
    }
  }
}
```

#### 3. AI Content Generator

```json
{
  "name": "Content Creator",
  "type": "@n8n/n8n-nodes-langchain.agent",
  "purpose": "Generates blog content using Gemini AI",
  "systemMessage": "Professional content creator prompt...",
  "outputParser": "Structured JSON parser for consistent output"
}
```

#### 4. Image Generator

```json
{
  "name": "Image Creator",
  "type": "@n8n/n8n-nodes-langchain.googleGemini",
  "purpose": "Creates blog images using Gemini",
  "parameters": {
    "resource": "image",
    "modelId": "models/gemini-2.0-flash-preview-image-generation",
    "options": {
      "sampleCount": 1,
      "binaryPropertyOutput": "data"
    }
  }
}
```

### Memory Management System

The workflow includes intelligent memory management:

```javascript
// Memory node configuration
{
  "sessionIdType": "customKey",
  "sessionKey": "={{ $('Get Content').item.json.title }}",
  "memoryType": "bufferWindow",
  "maxTokenLimit": 2000
}

// Memory logic in system prompt
const memoryRule = `
If the last 3 topics in memory are the same,
create a new but relevant topic within the same categories
to ensure content variety.
`;
```

## 🔌 API Integrations

### Rate Limiting and Error Handling

#### Gemini API

```javascript
// Rate limiting configuration
const geminiLimits = {
  requestsPerMinute: 60,
  requestsPerDay: 1500,
  retryDelay: 1000,
  maxRetries: 3,
};

// Error handling
const handleGeminiError = (error) => {
  if (error.status === 429) {
    // Rate limit exceeded
    return { retry: true, delay: 60000 };
  } else if (error.status === 403) {
    // API key issue
    return { retry: false, error: "Invalid API key" };
  }
  return { retry: true, delay: 5000 };
};
```

#### WordPress API

```javascript
// WordPress connection with retry logic
const wordpressConfig = {
  baseURL: "https://your-site.com/wp-json/wp/v2/",
  timeout: 30000,
  retries: 3,
  retryDelay: 2000,
};

// Custom error handling
const handleWordPressError = (error) => {
  switch (error.status) {
    case 401:
      return "Authentication failed - check credentials";
    case 403:
      return "Insufficient permissions";
    case 404:
      return "Endpoint not found";
    default:
      return `WordPress API error: ${error.message}`;
  }
};
```

### Webhook Configuration

#### Setting Up Webhooks

```javascript
// Webhook URL structure
const webhookURL = "https://your-domain.com/webhook/content-trigger";

// Webhook security
const validateWebhook = (req) => {
  const signature = req.headers["x-webhook-signature"];
  const payload = JSON.stringify(req.body);
  const expectedSignature = crypto
    .createHmac("sha256", process.env.WEBHOOK_SECRET)
    .update(payload)
    .digest("hex");

  return signature === expectedSignature;
};
```

## 🎨 Customization Guide

### Content Templates

#### Blog Post Templates

```javascript
// Technology focus template
const techTemplate = {
  introduction: "Brief overview of the technology/concept",
  whatIsIt: "Clear definition and explanation",
  howItWorks: "Step-by-step process or mechanism",
  advantages: "Benefits and positive aspects",
  disadvantages: "Limitations and challenges",
  useCases: "Real-world applications",
  conclusion: "Summary and future outlook",
};

// Tutorial template
const tutorialTemplate = {
  prerequisites: "What you need before starting",
  stepByStep: "Detailed instructions",
  codeExamples: "Practical code snippets",
  troubleshooting: "Common issues and solutions",
  nextSteps: "What to do after completion",
};
```

#### Image Prompt Templates

```javascript
const imagePrompts = {
  technology:
    "Modern, minimalist illustration of {topic} with clean lines, professional color scheme, 1:1 aspect ratio, tech-focused design",
  tutorial:
    "Step-by-step visual guide for {topic}, clean infographic style, professional layout, 1:1 square format",
  comparison:
    "Side-by-side comparison visualization of {topic}, modern design, clear distinctions, professional color palette",
};
```

### Multi-Language Support

#### Language Configuration

```javascript
// Language settings
const languageConfig = {
  primary: "en",
  supported: ["en", "tr", "es", "fr", "de"],
  contentLength: {
    en: 2500,
    tr: 2200,
    es: 2400,
    fr: 2300,
    de: 2100,
  },
};

// Dynamic system message
const getSystemMessage = (language) => {
  const messages = {
    en: "Generate high-quality, SEO-friendly blog content in English...",
    tr: "Türkçe olarak yüksek kaliteli, SEO dostu blog içeriği oluştur...",
    es: "Genera contenido de blog de alta calidad y optimizado para SEO en español...",
  };
  return messages[language] || messages["en"];
};
```

### Custom Categories and Topics

#### Category Management

```javascript
// Dynamic category system
const categories = {
  technology: {
    subcategories: ["AI", "Web Development", "Mobile Apps", "DevOps"],
    keywords: ["artificial intelligence", "machine learning", "automation"],
    contentStyle: "technical-professional",
  },
  business: {
    subcategories: ["Entrepreneurship", "Marketing", "Finance"],
    keywords: ["startup", "growth", "strategy"],
    contentStyle: "business-casual",
  },
};

// Topic generation logic
const generateTopic = (category, memory) => {
  const recentTopics = memory.getRecentTopics(3);
  const availableTopics = categories[category].subcategories.filter(
    (topic) => !recentTopics.includes(topic)
  );

  return availableTopics[Math.floor(Math.random() * availableTopics.length)];
};
```

## 🔧 Troubleshooting

### Common Issues and Solutions

#### 1. Workflow Import Errors

```bash
# Issue: Workflow fails to import
# Solution: Check n8n version compatibility
docker exec n8n-container n8n --version

# Update n8n if needed
docker-compose pull n8n
docker-compose up -d n8n
```

#### 2. API Authentication Failures

```javascript
// Debug API connections
const testAPIConnection = async (apiType, credentials) => {
  const tests = {
    gemini: () => testGeminiConnection(credentials.apiKey),
    wordpress: () =>
      testWordPressConnection(
        credentials.url,
        credentials.username,
        credentials.password
      ),
    linkedin: () => testLinkedInConnection(credentials.accessToken),
    googledrive: () => testGoogleDriveConnection(credentials.serviceAccount),
  };

  try {
    const result = await tests[apiType]();
    console.log(`✅ ${apiType} connection successful`);
    return result;
  } catch (error) {
    console.error(`❌ ${apiType} connection failed:`, error.message);
    throw error;
  }
};
```

#### 3. Content Generation Issues

```javascript
// Debug content generation
const debugContentGeneration = {
  checkPrompt: (prompt) => {
    console.log("System prompt length:", prompt.length);
    console.log(
      "Contains required sections:",
      prompt.includes("title") &&
        prompt.includes("content") &&
        prompt.includes("img_prompt")
    );
  },

  validateOutput: (output) => {
    try {
      const parsed = JSON.parse(output);
      return {
        valid: true,
        hasTitle: !!parsed.title,
        hasContent: !!parsed.content,
        hasImagePrompt: !!parsed.img_prompt,
        contentLength: parsed.content?.length || 0,
      };
    } catch (error) {
      return { valid: false, error: error.message };
    }
  },
};
```

### Performance Issues

#### Memory Optimization

```yaml
# Docker memory limits
services:
  n8n:
    deploy:
      resources:
        limits:
          memory: 2G
        reservations:
          memory: 1G
    environment:
      - NODE_OPTIONS="--max-old-space-size=2048"
```

#### Database Optimization

```sql
-- PostgreSQL optimization
-- Increase shared_buffers
ALTER SYSTEM SET shared_buffers = '256MB';

-- Optimize work_mem
ALTER SYSTEM SET work_mem = '64MB';

-- Enable query optimization
ALTER SYSTEM SET effective_cache_size = '1GB';

-- Reload configuration
SELECT pg_reload_conf();
```

## ⚡ Advanced Configuration

### Scaling and Load Balancing

#### Multi-Instance Setup

```yaml
# docker-compose.scale.yml
version: "3.8"

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    deploy:
      replicas: 3
    environment:
      - N8N_EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
    depends_on:
      - redis
      - postgres

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

  nginx-lb:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx-lb.conf:/etc/nginx/nginx.conf
    depends_on:
      - n8n

volumes:
  redis_data:
```

#### Load Balancer Configuration

```nginx
# nginx-lb.conf
upstream n8n_backend {
    least_conn;
    server n8n_1:5678;
    server n8n_2:5678;
    server n8n_3:5678;
}

server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://n8n_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Monitoring and Alerting

#### Prometheus Monitoring

```yaml
# monitoring/docker-compose.yml
version: "3.8"

services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

  node-exporter:
    image: prom/node-exporter
    ports:
      - "9100:9100"

volumes:
  prometheus_data:
  grafana_data:
```

#### Custom Metrics

```javascript
// n8n custom metrics
const metrics = {
  workflowExecutions: new prometheus.Counter({
    name: "n8n_workflow_executions_total",
    help: "Total number of workflow executions",
    labelNames: ["workflow_name", "status"],
  }),

  contentGenerated: new prometheus.Counter({
    name: "content_generated_total",
    help: "Total content pieces generated",
    labelNames: ["type", "language"],
  }),

  apiCalls: new prometheus.Counter({
    name: "api_calls_total",
    help: "Total API calls made",
    labelNames: ["service", "status"],
  }),
};
```

## 📊 Performance Optimization

### Content Generation Optimization

#### Batch Processing

```javascript
// Process multiple content requests in batches
const batchContentGeneration = async (topics, batchSize = 3) => {
  const batches = [];
  for (let i = 0; i < topics.length; i += batchSize) {
    batches.push(topics.slice(i, i + batchSize));
  }

  const results = [];
  for (const batch of batches) {
    const batchResults = await Promise.all(
      batch.map((topic) => generateContent(topic))
    );
    results.push(...batchResults);

    // Rate limiting delay between batches
    await new Promise((resolve) => setTimeout(resolve, 2000));
  }

  return results;
};
```

#### Caching Strategy

```javascript
// Redis caching for generated content
const cacheConfig = {
  redis: {
    host: "redis",
    port: 6379,
    ttl: 3600, // 1 hour
  },
};

const cacheContent = async (key, content) => {
  await redis.setex(key, cacheConfig.redis.ttl, JSON.stringify(content));
};

const getCachedContent = async (key) => {
  const cached = await redis.get(key);
  return cached ? JSON.parse(cached) : null;
};
```

### Database Performance

#### Query Optimization

```sql
-- Create indexes for better performance
CREATE INDEX idx_executions_workflow_id ON executions_entity(workflow_id);
CREATE INDEX idx_executions_started_at ON executions_entity(started_at);
CREATE INDEX idx_executions_status ON executions_entity(finished);

-- Partition large tables
CREATE TABLE executions_2024 PARTITION OF executions_entity
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

#### Connection Pooling

```javascript
// PostgreSQL connection pooling
const poolConfig = {
  user: "n8n",
  host: "postgres",
  database: "n8n",
  password: process.env.DB_PASSWORD,
  port: 5432,
  max: 20, // maximum number of clients
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
};

const pool = new Pool(poolConfig);
```

## 💡 Use Cases & Examples

### 1. Tech Blog Automation

```javascript
// Configuration for technology blog
const techBlogConfig = {
  categories: ["AI", "Web Development", "DevOps", "Mobile"],
  contentStyle: "technical-detailed",
  targetAudience: "developers",
  seoKeywords: ["tutorial", "guide", "best practices"],
  publishingSchedule: "daily",
  platforms: ["wordpress", "linkedin", "medium"],
};
```

### 2. Marketing Content Pipeline

```javascript
// Marketing-focused content generation
const marketingConfig = {
  categories: ["Digital Marketing", "SEO", "Social Media"],
  contentStyle: "engaging-promotional",
  targetAudience: "marketers",
  callToAction: true,
  brandVoice: "professional-friendly",
  platforms: ["wordpress", "linkedin", "twitter"],
};
```

### 3. Educational Content Series

```javascript
// Educational content workflow
const educationConfig = {
  series: "Web Development Fundamentals",
  episodes: [
    "HTML Basics",
    "CSS Styling",
    "JavaScript Fundamentals",
    "React Introduction",
  ],
  contentStyle: "tutorial-step-by-step",
  includeCodeExamples: true,
  difficulty: "beginner",
};
```

### 4. Multi-Language Content

```javascript
// Multi-language content generation
const multiLangConfig = {
  primaryLanguage: "en",
  translations: ["tr", "es", "fr"],
  localizeContent: true,
  culturalAdaptation: true,
  seoOptimization: {
    en: "global-keywords",
    tr: "turkish-market",
    es: "spanish-market",
  },
};
```

## ❓ Frequently Asked Questions

### General Questions

**Q: Can I run this on a shared hosting?**
A: No, this requires Docker and root access. You need a VPS or dedicated server.

**Q: How much does it cost to run?**
A: Server costs vary ($5-50/month), plus API costs (Gemini is free tier available, others vary).

**Q: Can I customize the content style?**
A: Yes, modify the system prompt in the AI Content Generator node.

**Q: How do I add more platforms?**
A: Add new nodes for additional platforms (Twitter, Facebook, etc.) and connect them to the content processing flow.

### Technical Questions

**Q: Why is my content generation slow?**
A: Check API rate limits, server resources, and network connectivity. Consider upgrading your server or optimizing the workflow.

**Q: Can I use different AI models?**
A: Yes, you can replace Gemini with other models like OpenAI GPT, Claude, or local models.

**Q: How do I backup my data?**
A: Backup the Docker volumes and database regularly:

```bash
docker-compose exec postgres pg_dump -U n8n n8n > backup.sql
docker run --rm -v n8n_data:/data -v $(pwd):/backup alpine tar czf /backup/n8n-backup.tar.gz /data
```

**Q: Can I schedule content generation?**
A: Yes, replace the Manual Trigger with a Cron Trigger node and set your desired schedule.

### Troubleshooting Questions

**Q: My workflow fails with "API key invalid"**
A: Verify your API keys are correct and have the necessary permissions. Check the API provider's dashboard for usage limits.

**Q: Images aren't being generated**
A: Ensure your Gemini API key has image generation permissions and check the model availability in your region.

**Q: WordPress posts aren't being created**
A: Verify your WordPress credentials, check user permissions, and ensure the REST API is enabled.

## 📖 Glossary

**API (Application Programming Interface)**: A set of protocols and tools for building software applications.

**Docker**: A platform for developing, shipping, and running applications in containers.

**n8n**: An open-source workflow automation tool that connects different services.

**OAuth2**: An authorization framework that enables applications to obtain limited access to user accounts.

**PostgreSQL**: An open-source relational database management system.

**Rate Limiting**: A technique to control the rate of requests sent or received by a network interface controller.

**SSL/TLS**: Security protocols that provide communications security over a computer network.

**Webhook**: A method of augmenting or altering the behavior of a web page or web application with custom callbacks.

**Workflow**: A sequence of industrial, administrative, or other processes through which a piece of work passes from initiation to completion.

---

## 📞 Support and Community

- **Documentation**: This wiki and README.md
- **Issues**: GitHub Issues for bug reports
- **Discussions**: GitHub Discussions for questions
- **Security**: info.beydahsaglam@gmail.com for security issues

---

**Last Updated**: 18.10.2025  
**Version**: 1.0  
**Maintainers**: Ilkay Beydah Saglam

_Happy Content Creating! 🚀_
