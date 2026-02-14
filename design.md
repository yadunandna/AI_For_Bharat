# RetailGenius AI – Technical Design Document

## 1. High-Level Architecture

RetailGenius AI follows a cloud-native, agent-centric architecture deployed on AWS. The system consists of:

- **Presentation Layer**: React web application
- **API Layer**: Amazon API Gateway with Amazon Cognito authentication
- **Application Layer**: FastAPI backend services on Amazon ECS (Fargate)
- **AI/ML Layer**: Apriori engine + Multi-agent system + Bedrock AgentCore orchestration
- **Data Layer**: Amazon S3 (object storage) + Amazon RDS PostgreSQL (relational data)
- **Integration Layer**: External APIs (Maps, Festival, Weather, Market)
- **Infrastructure Layer**: VPC, IAM, CloudWatch

### Architecture Principles

1. **Agent-Centric Design**: Business intelligence decisions are made by specialized AI agents
2. **Cloud-Native**: Fully serverless/containerized on AWS
3. **Separation of Concerns**: Clear boundaries between data, ML, agents, and orchestration
4. **API-First**: All services communicate via well-defined APIs
5. **Security by Design**: Authentication, encryption, and least privilege throughout

## 2. Component-Level Design

### 2.1 Frontend Design (React Web Application)

**Technology Stack**:
- React 18+ with TypeScript
- React Router for navigation
- Axios for API calls
- Recharts for data visualization
- Material-UI or Tailwind CSS for UI components

**Key Components**:

1. **Authentication Module**
   - Login/Register pages
   - Integration with Amazon Cognito
   - JWT token management
   - Password reset flow

2. **Data Upload Module**
   - File upload component with drag-and-drop
   - CSV/Excel validation
   - Upload progress indicator
   - Error handling and retry logic

3. **Business Profile Module**
   - Location input (city/area/pincode)
   - Business information form
   - Profile management

4. **Dashboard Module**
   - KPI cards (total sales, top products, etc.)
   - Apriori association rules visualization
   - Location heatmap
   - Inventory recommendations table
   - Product arrangement diagram
   - Marketing campaign timeline

5. **Reports Module**
   - Report generation trigger
   - PDF download
   - Report history
   - Share functionality

**User Flow**:
1. User authenticates via Cognito
2. User uploads historical sales CSV
3. User enters business location
4. System processes data and triggers analysis
5. User views dashboard with insights
6. User generates and downloads PDF report
7. User provides feedback on recommendations

### 2.2 Backend Design (FastAPI on ECS Fargate)

**Technology Stack**:
- FastAPI (Python 3.11+)
- Pydantic for data validation
- SQLAlchemy for ORM
- boto3 for AWS SDK
- pandas/numpy for data processing
- mlxtend for Apriori algorithm
- Strands Agents SDK for multi-agent orchestration

**Service Architecture**:

The backend is decomposed into microservices running as ECS tasks:

1. **API Service** (Main FastAPI application)
   - Handles all HTTP requests
   - Routes to appropriate handlers
   - Manages authentication tokens
   - Coordinates with other services

2. **Data Ingestion Service**
   - Receives uploaded files from S3
   - Validates data format and schema
   - Performs data cleaning and normalization
   - Stores processed data in RDS

3. **External Data Service**
   - Fetches data from Map APIs
   - Retrieves festival/holiday information
   - Pulls weather data
   - Gets market pricing data
   - Implements caching and rate limiting

4. **Apriori Processing Service**
   - Transforms sales data into transaction format
   - Executes Apriori algorithm
   - Generates association rules
   - Stores results in RDS

5. **Agent Orchestration Service**
   - Initializes Strands Agents SDK
   - Invokes individual agents with context
   - Manages agent communication
   - Coordinates with Bedrock AgentCore

6. **Report Generation Service**
   - Aggregates agent recommendations
   - Generates PDF reports
   - Creates dashboard data
   - Stores reports in S3

**API Endpoints**:

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/reset-password

POST   /api/v1/data/upload
GET    /api/v1/data/status/{upload_id}
GET    /api/v1/data/history

POST   /api/v1/profile/location
GET    /api/v1/profile
PUT    /api/v1/profile

POST   /api/v1/analysis/trigger
GET    /api/v1/analysis/status/{analysis_id}
GET    /api/v1/analysis/results/{analysis_id}

GET    /api/v1/dashboard/metrics
GET    /api/v1/dashboard/apriori-rules
GET    /api/v1/dashboard/location-insights
GET    /api/v1/dashboard/inventory-recommendations
GET    /api/v1/dashboard/marketing-campaigns

POST   /api/v1/reports/generate
GET    /api/v1/reports/{report_id}
GET    /api/v1/reports/list

POST   /api/v1/feedback
```

### 2.3 Data Flow Design

**End-to-End Process**:

1. **User Input Phase**
   - User uploads CSV file → S3 bucket (raw-data/)
   - User enters location → Stored in RDS (user_profiles table)
   - API returns upload_id and triggers processing

2. **Data Extraction Phase**
   - Data Ingestion Service reads CSV from S3
   - Validates schema (date, product, quantity, price columns)
   - Cleans data (removes nulls, duplicates, outliers)
   - Stores in RDS (sales_transactions table)

3. **External Data Enrichment Phase**
   - External Data Service fetches:
     - Location data (lat/lon, demographics, competitors)
     - Festival/holiday calendar for region
     - Weather history and forecast
     - Market pricing for products
   - Stores in RDS (external_data table)

4. **Preprocessing Phase**
   - Transform sales data into transaction format
   - Create transaction matrix (transaction_id, items[])
   - Engineer features (day_of_week, season, weather_category)
   - Store in RDS (processed_transactions table)

5. **Apriori Execution Phase**
   - Apriori Processing Service loads transactions
   - Runs Apriori with min_support=0.01, min_confidence=0.3
   - Generates frequent itemsets and association rules
   - Stores rules in RDS (apriori_rules table)

6. **Agent Reasoning Phase**
   - Agent Orchestration Service initializes agents
   - Each agent receives:
     - Apriori rules
     - External data (location, festivals, weather, market)
     - Historical sales data
     - User profile
   - Agents execute reasoning logic:
     - **Location Agent**: Analyzes demographics, foot traffic, competitors
     - **Inventory Agent**: Calculates optimal stock levels using Apriori + seasonality
     - **Product Arrangement Agent**: Creates layout based on association rules
     - **Marketing Agent**: Identifies campaign opportunities from festivals + weather
   - Agents return structured recommendations

7. **LLM Orchestration Phase**
   - Bedrock AgentCore receives all agent outputs
   - Claude LLM synthesizes insights:
     - Resolves conflicts between agents
     - Prioritizes recommendations by impact
     - Generates natural language explanations
     - Creates coherent narrative
   - Returns unified business intelligence report

8. **Report Generation Phase**
   - Report Generation Service receives orchestrated insights
   - Creates PDF with sections:
     - Executive Summary
     - Location Recommendations
     - Inventory Optimization
     - Product Arrangement Strategy
     - Marketing Campaigns
     - Apriori Insights
   - Generates dashboard JSON for frontend
   - Stores PDF in S3 (reports/)
   - Updates RDS (reports table)

9. **Feedback Loop Phase**
   - User views recommendations in dashboard
   - User provides feedback (thumbs up/down, comments)
   - Feedback stored in RDS (feedback table)
   - System logs for future model improvement

### 2.4 Market Basket Analysis (Apriori) Design

**Dataset Structure**:

Input: Sales transactions CSV
```
date,product,quantity,price
2024-01-15,Bread,2,3.50
2024-01-15,Butter,1,4.00
2024-01-15,Milk,1,2.50
```

Transformed to transaction format:
```
transaction_id,items
txn_001,['Bread', 'Butter', 'Milk']
txn_002,['Bread', 'Eggs']
```

**Apriori Algorithm Configuration**:
- **Minimum Support**: 0.01 (1% of transactions)
- **Minimum Confidence**: 0.3 (30% likelihood)
- **Minimum Lift**: 1.0 (positive correlation)

**Output: Association Rules**:
```
{antecedent} → {consequent}
Support: 0.05 (5% of transactions contain both)
Confidence: 0.6 (60% of antecedent purchases include consequent)
Lift: 2.5 (2.5x more likely than random)
```

**Example Rules**:
- {Bread} → {Butter}: Support=0.08, Confidence=0.65, Lift=2.1
- {Coffee} → {Sugar}: Support=0.12, Confidence=0.70, Lift=3.0
- {Chips, Soda} → {Dip}: Support=0.04, Confidence=0.55, Lift=1.8

**Usage by Agents**:
- **Inventory Agent**: Stock consequent items when antecedent items sell well
- **Product Arrangement Agent**: Place associated items near each other
- **Marketing Agent**: Bundle associated items in promotions

### 2.5 Multi-Agent System Design

**Agent Framework**: Strands Agents SDK

**Agent Architecture**:

Each agent is a Python class with:
- **Input Schema**: Structured data (Apriori rules, external data, sales history)
- **Reasoning Logic**: Domain-specific algorithms and heuristics
- **Output Schema**: Structured recommendations with confidence scores

**Agent Definitions**:

#### 2.5.1 Location Intelligence Agent

**Responsibility**: Recommend optimal business locations

**Input**:
- User's current/proposed location
- Map data (demographics, foot traffic, accessibility)
- Competitor locations and performance
- Festival/event calendar
- Weather patterns

**Reasoning Logic**:
1. Score locations based on:
   - Population density and demographics match
   - Proximity to complementary businesses
   - Distance from direct competitors (not too close, not too far)
   - Accessibility (parking, public transport)
   - Foot traffic patterns
2. Factor in seasonal events and festivals
3. Consider weather impact on foot traffic
4. Rank top 3-5 locations

**Output**:
```json
{
  "recommendations": [
    {
      "location": "Downtown Market District",
      "score": 8.5,
      "rationale": "High foot traffic, near metro station, 3 festivals/year",
      "pros": ["Demographics match", "Low competition"],
      "cons": ["Higher rent"],
      "confidence": 0.85
    }
  ]
}
```

#### 2.5.2 Inventory Optimization Agent

**Responsibility**: Suggest optimal stock levels for products

**Input**:
- Historical sales data
- Apriori association rules
- Seasonal trends
- Festival/holiday calendar
- Weather forecasts
- Market pricing data

**Reasoning Logic**:
1. Calculate baseline demand from historical sales
2. Adjust for seasonality (e.g., ice cream in summer)
3. Incorporate Apriori insights (stock consequent items when antecedent items sell)
4. Factor in upcoming festivals/holidays
5. Consider weather impact (e.g., hot beverages in cold weather)
6. Calculate reorder points and quantities
7. Optimize for cost vs. stockout risk

**Output**:
```json
{
  "recommendations": [
    {
      "product": "Bread",
      "current_stock": 50,
      "recommended_stock": 75,
      "reorder_point": 20,
      "reorder_quantity": 55,
      "rationale": "High association with butter (Apriori), festival next week",
      "confidence": 0.78
    }
  ]
}
```

#### 2.5.3 Product Arrangement Agent

**Responsibility**: Optimize shelf layout for cross-selling

**Input**:
- Apriori association rules
- Store layout constraints
- Product categories
- Sales velocity data

**Reasoning Logic**:
1. Identify strong product associations from Apriori
2. Group associated products in proximity
3. Place high-velocity items in accessible locations
4. Create impulse-buy zones near checkout
5. Respect product category conventions
6. Generate visual layout diagram

**Output**:
```json
{
  "layout": {
    "zones": [
      {
        "zone_name": "Bakery Section",
        "products": ["Bread", "Butter", "Jam"],
        "rationale": "Strong Apriori association (Bread→Butter)",
        "placement": "Near entrance for high visibility"
      }
    ]
  },
  "confidence": 0.72
}
```

#### 2.5.4 Marketing Strategy Agent

**Responsibility**: Recommend promotional campaigns

**Input**:
- Apriori association rules
- Festival/holiday calendar
- Weather forecasts
- Historical campaign performance
- Market pricing data
- Seasonal trends

**Reasoning Logic**:
1. Identify campaign opportunities:
   - Upcoming festivals/holidays
   - Weather-driven demand (e.g., BBQ items in summer)
   - Slow-moving inventory
2. Leverage Apriori for bundle offers
3. Time campaigns with external events
4. Suggest discount levels based on market pricing
5. Estimate campaign impact

**Output**:
```json
{
  "campaigns": [
    {
      "name": "Summer BBQ Bundle",
      "timing": "June 15-30",
      "products": ["Burgers", "Buns", "Ketchup"],
      "offer": "Buy 2 get 1 free",
      "rationale": "Strong Apriori association, summer weather, holiday weekend",
      "expected_impact": "+25% sales for bundled items",
      "confidence": 0.80
    }
  ]
}
```

#### 2.5.5 Context-Aware Strategy Agent

**Responsibility**: Coordinate and resolve conflicts between agents

**Input**:
- Outputs from all other agents
- Business constraints (budget, space, resources)
- User preferences

**Reasoning Logic**:
1. Identify conflicts (e.g., inventory vs. marketing budget)
2. Prioritize recommendations by ROI
3. Ensure consistency across recommendations
4. Adapt to business constraints
5. Create integrated strategy

**Output**:
```json
{
  "integrated_strategy": {
    "priority_actions": [
      "Implement BBQ bundle campaign (high ROI)",
      "Increase bread stock by 50% (low cost, high impact)",
      "Relocate butter near bread (zero cost)"
    ],
    "conflicts_resolved": [
      "Marketing budget allocated to BBQ campaign over generic discount"
    ]
  }
}
```

**Agent Communication**:
- Agents do not communicate directly
- Strands SDK manages agent lifecycle
- Bedrock AgentCore orchestrates final synthesis

**Conflict Resolution Strategy**:
1. Prioritize by confidence scores
2. Favor low-cost, high-impact recommendations
3. Defer to user preferences when available
4. Use LLM to generate compromise solutions

### 2.6 Orchestration Design (Bedrock AgentCore)

**Integration Architecture**:

```
Agent Outputs → Bedrock AgentCore → Claude LLM → Unified Report
```

**Bedrock AgentCore Configuration**:
- **Model**: Claude 3 Sonnet or Claude 3.5 Sonnet
- **Temperature**: 0.3 (balanced creativity and consistency)
- **Max Tokens**: 4096
- **System Prompt**: Defines role as business intelligence synthesizer

**LLM Prompt Structure**:

```
System: You are a business intelligence advisor for small retailers. 
Synthesize recommendations from multiple AI agents into a coherent, 
actionable business strategy. Resolve conflicts, prioritize by impact, 
and explain rationale clearly.

User: Here are recommendations from 4 specialized agents:

Location Agent: [JSON output]
Inventory Agent: [JSON output]
Product Arrangement Agent: [JSON output]
Marketing Agent: [JSON output]

Business Context:
- Location: [city]
- Budget: [amount]
- Store Size: [sq ft]
- Current Challenges: [user input]

Generate a unified business intelligence report with:
1. Executive Summary (3-5 key insights)
2. Prioritized Action Plan (top 5 actions)
3. Detailed Recommendations (by category)
4. Expected Outcomes (quantified where possible)
5. Implementation Timeline
```

**Insight Synthesis Logic**:
1. **Aggregate**: Collect all agent recommendations
2. **Analyze**: Identify themes, conflicts, and synergies
3. **Prioritize**: Rank by impact, cost, and feasibility
4. **Synthesize**: Create narrative connecting recommendations
5. **Explain**: Provide clear rationale for each suggestion
6. **Quantify**: Estimate impact where possible

**Decision Prioritization**:
- **High Priority**: Low cost, high impact, high confidence
- **Medium Priority**: Moderate cost/impact, good confidence
- **Low Priority**: High cost, uncertain impact, lower confidence

**Output Format**:
```json
{
  "executive_summary": "Your business shows strong potential...",
  "key_insights": [
    "Bread and butter have 65% co-purchase rate",
    "Summer festivals drive 30% sales spike"
  ],
  "action_plan": [
    {
      "action": "Launch BBQ bundle campaign",
      "priority": "High",
      "impact": "+25% sales",
      "cost": "Low",
      "timeline": "2 weeks"
    }
  ],
  "detailed_recommendations": {
    "location": "...",
    "inventory": "...",
    "arrangement": "...",
    "marketing": "..."
  }
}
```

### 2.7 Deployment Architecture

**AWS Infrastructure**:

#### 2.7.1 Networking (VPC)
- **VPC**: 10.0.0.0/16
- **Public Subnets**: 10.0.1.0/24, 10.0.2.0/24 (for ALB)
- **Private Subnets**: 10.0.10.0/24, 10.0.11.0/24 (for ECS, RDS)
- **NAT Gateway**: For private subnet internet access
- **Internet Gateway**: For public subnet access

#### 2.7.2 Compute (ECS Fargate)
- **Cluster**: retailgenius-cluster
- **Services**:
  - api-service (2 tasks, 0.5 vCPU, 1GB RAM)
  - data-ingestion-service (1 task, 1 vCPU, 2GB RAM)
  - apriori-service (1 task, 1 vCPU, 2GB RAM)
  - agent-orchestration-service (1 task, 1 vCPU, 2GB RAM)
  - report-generation-service (1 task, 0.5 vCPU, 1GB RAM)
- **Auto Scaling**: Target CPU 70%, min 1, max 5 tasks
- **Load Balancer**: Application Load Balancer (ALB)

#### 2.7.3 Authentication (Cognito)
- **User Pool**: retailgenius-users
- **App Client**: retailgenius-web-client
- **Attributes**: email, name, business_name
- **MFA**: Optional (SMS or TOTP)

#### 2.7.4 Storage
- **S3 Buckets**:
  - retailgenius-raw-data (uploaded CSVs)
  - retailgenius-reports (generated PDFs)
  - retailgenius-static (frontend assets)
- **RDS PostgreSQL**:
  - Instance: db.t3.micro (dev), db.t3.small (prod)
  - Multi-AZ: Yes (prod)
  - Automated Backups: 7 days retention
  - Encryption: AES-256

#### 2.7.5 AI/ML Services
- **Bedrock AgentCore**: Claude 3 Sonnet model
- **Strands Agents SDK**: Deployed as part of ECS services

#### 2.7.6 API Management
- **API Gateway**: REST API
- **Stages**: dev, staging, prod
- **Throttling**: 1000 requests/second
- **Caching**: 5-minute TTL for dashboard endpoints

#### 2.7.7 IAM Roles
- **ECS Task Role**: Access to S3, RDS, Bedrock, CloudWatch
- **Lambda Execution Role**: (if using Lambda for agents)
- **API Gateway Role**: Invoke ECS services
- **Cognito Role**: Send SMS for MFA

#### 2.7.8 Monitoring (CloudWatch)
- **Logs**: All ECS task logs, API Gateway logs
- **Metrics**: CPU, memory, request count, latency, error rate
- **Alarms**:
  - High error rate (>5%)
  - High latency (>3s p95)
  - Low disk space (RDS)
  - Failed health checks
- **Dashboards**: System health, business metrics

## 3. Security Architecture

### 3.1 Authentication and Authorization
- **User Authentication**: Amazon Cognito with JWT tokens
- **API Authorization**: JWT validation on all endpoints
- **Role-Based Access Control**: Retailer vs. Admin roles
- **Token Expiry**: Access token 1 hour, refresh token 30 days

### 3.2 Data Encryption
- **In Transit**: TLS 1.2+ for all API calls
- **At Rest**:
  - S3: SSE-S3 or SSE-KMS
  - RDS: AES-256 encryption
  - Secrets: AWS Secrets Manager

### 3.3 Network Security
- **VPC Isolation**: Private subnets for compute and data
- **Security Groups**:
  - ALB: Allow 443 from 0.0.0.0/0
  - ECS: Allow traffic from ALB only
  - RDS: Allow traffic from ECS only
- **NACLs**: Default allow within VPC

### 3.4 API Security
- **Rate Limiting**: 100 requests/minute per user
- **Input Validation**: Pydantic schemas for all inputs
- **SQL Injection Prevention**: SQLAlchemy ORM, parameterized queries
- **CORS**: Whitelist frontend domain only

### 3.5 Secrets Management
- **AWS Secrets Manager**: Store RDS credentials, API keys
- **Environment Variables**: Injected into ECS tasks at runtime
- **No Hardcoded Secrets**: All secrets retrieved dynamically

### 3.6 Audit and Compliance
- **CloudTrail**: Log all AWS API calls
- **Access Logs**: S3 access logs, ALB access logs
- **Data Retention**: 90 days for logs, 7 years for transactions
- **GDPR Compliance**: User data deletion API, data export

## 4. Scalability and Performance Strategy

### 4.1 Horizontal Scaling
- **ECS Auto Scaling**: Scale tasks based on CPU/memory
- **RDS Read Replicas**: Offload read queries (future)
- **S3**: Inherently scalable

### 4.2 Caching Strategy
- **API Gateway Cache**: 5-minute TTL for dashboard data
- **Application Cache**: Redis (future) for Apriori results
- **CDN**: CloudFront for static assets

### 4.3 Asynchronous Processing
- **Background Jobs**: Use SQS + Lambda for long-running tasks
- **Apriori Processing**: Async with status polling
- **Report Generation**: Async with webhook notification

### 4.4 Database Optimization
- **Indexing**: Index on user_id, date, product_id
- **Partitioning**: Partition sales_transactions by date (future)
- **Connection Pooling**: SQLAlchemy pool size 20

### 4.5 Agent Execution Optimization
- **Parallel Execution**: Run agents concurrently
- **Timeout Limits**: 30 seconds per agent
- **Caching**: Cache external API responses for 1 hour

## 5. Error Handling and Monitoring

### 5.1 Error Handling Strategy
- **Graceful Degradation**: Return partial results if some agents fail
- **Retry Logic**: Exponential backoff for external API calls (3 retries)
- **Circuit Breaker**: Disable failing external APIs temporarily
- **User-Friendly Errors**: Map technical errors to user messages

### 5.2 Logging Strategy
- **Structured Logging**: JSON format with correlation IDs
- **Log Levels**: DEBUG (dev), INFO (prod), ERROR (always)
- **Sensitive Data**: Mask PII in logs

### 5.3 Monitoring and Alerting
- **Health Checks**: /health endpoint for all services
- **Synthetic Monitoring**: Periodic test requests
- **Alerts**: PagerDuty or SNS for critical issues
- **SLA Tracking**: 99.5% uptime target

### 5.4 Failure Recovery
- **Database Backups**: Automated daily backups, 7-day retention
- **Disaster Recovery**: Multi-AZ RDS, S3 versioning
- **Rollback Strategy**: Blue-green deployment for ECS services

## 6. Data Models

### 6.1 RDS Schema

**users**
```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  cognito_sub VARCHAR(255) UNIQUE NOT NULL,
  business_name VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);
```

**user_profiles**
```sql
CREATE TABLE user_profiles (
  profile_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  location_city VARCHAR(100),
  location_area VARCHAR(100),
  location_pincode VARCHAR(20),
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

**sales_transactions**
```sql
CREATE TABLE sales_transactions (
  transaction_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  upload_id UUID,
  date DATE NOT NULL,
  product VARCHAR(255) NOT NULL,
  quantity INTEGER NOT NULL,
  price DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_date (user_id, date),
  INDEX idx_product (product)
);
```

**apriori_rules**
```sql
CREATE TABLE apriori_rules (
  rule_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  analysis_id UUID,
  antecedent TEXT NOT NULL,
  consequent TEXT NOT NULL,
  support DECIMAL(5, 4),
  confidence DECIMAL(5, 4),
  lift DECIMAL(5, 4),
  created_at TIMESTAMP DEFAULT NOW()
);
```

**agent_recommendations**
```sql
CREATE TABLE agent_recommendations (
  recommendation_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  analysis_id UUID,
  agent_name VARCHAR(100),
  recommendation_type VARCHAR(100),
  recommendation_data JSONB,
  confidence DECIMAL(3, 2),
  created_at TIMESTAMP DEFAULT NOW()
);
```

**reports**
```sql
CREATE TABLE reports (
  report_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  analysis_id UUID,
  s3_key VARCHAR(500),
  status VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);
```

**feedback**
```sql
CREATE TABLE feedback (
  feedback_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  recommendation_id UUID,
  rating INTEGER CHECK (rating BETWEEN 1 AND 5),
  comments TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## 7. Future Enhancements

### 7.1 Demand Forecasting Module
- Time series forecasting (ARIMA, Prophet)
- Predict future sales for inventory planning
- Integrate with Inventory Agent

### 7.2 Personalization Engine
- User-specific recommendations
- Learn from feedback loop
- A/B testing for recommendations

### 7.3 Real-Time Analytics
- Live dashboard updates
- Streaming data pipeline (Kinesis)
- Real-time inventory alerts

### 7.4 Multi-Store Management
- Manage multiple store locations
- Cross-store inventory optimization
- Comparative analytics

### 7.5 Mobile Application
- Native iOS/Android apps
- Push notifications for alerts
- Offline report viewing

### 7.6 Advanced Visualizations
- 3D store layout visualization
- Interactive Apriori network graph
- Geospatial heatmaps

## 8. Testing Strategy

### 8.1 Unit Testing
- Test individual functions and classes
- Mock external dependencies
- Target 80% code coverage

### 8.2 Integration Testing
- Test API endpoints end-to-end
- Test agent interactions
- Test database operations

### 8.3 Performance Testing
- Load testing with 1000 concurrent users
- Stress testing for Apriori with large datasets
- Latency testing for API endpoints

### 8.4 Security Testing
- OWASP Top 10 vulnerability scanning
- Penetration testing
- Authentication/authorization testing

### 8.5 User Acceptance Testing
- Beta testing with 10 real retailers
- Feedback collection and iteration
- Usability testing

## 9. Deployment Pipeline

### 9.1 CI/CD Workflow
1. **Code Commit**: Push to GitHub
2. **Build**: GitHub Actions builds Docker images
3. **Test**: Run unit and integration tests
4. **Push**: Push images to Amazon ECR
5. **Deploy**: Update ECS services with new images
6. **Verify**: Run smoke tests
7. **Rollback**: Automatic rollback on failure

### 9.2 Environments
- **Development**: Local Docker Compose
- **Staging**: AWS with reduced resources
- **Production**: Full AWS deployment

### 9.3 Infrastructure as Code
- **Terraform**: Provision AWS resources
- **CloudFormation**: Alternative IaC option
- **Version Control**: Store IaC in Git

## 10. Cost Estimation

### 10.1 AWS Services (Monthly, 1000 users)
- **ECS Fargate**: ~$150 (5 services, 2 tasks each)
- **RDS PostgreSQL**: ~$50 (db.t3.small)
- **S3**: ~$10 (100GB storage, 10K requests)
- **API Gateway**: ~$20 (1M requests)
- **Cognito**: ~$5 (1000 MAU)
- **Bedrock**: ~$100 (10K LLM calls)
- **CloudWatch**: ~$15 (logs and metrics)
- **Data Transfer**: ~$20

**Total**: ~$370/month

### 10.2 External APIs
- **Map API**: ~$50/month
- **Weather API**: ~$20/month
- **Festival API**: ~$10/month
- **Market Pricing API**: ~$30/month

**Total**: ~$110/month

### 10.3 Grand Total
**~$480/month** for 1000 active users

## 11. Success Metrics

### 11.1 Technical Metrics
- API latency p95 < 2 seconds
- System uptime > 99.5%
- Error rate < 1%
- Apriori processing time < 5 minutes

### 11.2 Business Metrics
- User adoption rate
- Report generation frequency
- Recommendation acceptance rate
- User retention (30-day, 90-day)

### 11.3 AI/ML Metrics
- Agent recommendation confidence scores
- Apriori rule quality (support, confidence, lift)
- LLM synthesis coherence (manual review)
- Feedback ratings (1-5 stars)

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-14  
**Author**: RetailGenius AI Team
