# AWS Infrastructure

## Overview
RunOn! uses AWS as its primary cloud infrastructure provider, implementing a serverless architecture for scalability, cost-effectiveness, and maintainability.

## Architecture Diagram
```
┌─────────────────┐     ┌──────────────┐     ┌────────────────┐
│   API Gateway   │────▶│    Lambda    │────▶│    DynamoDB    │
└─────────────────┘     └──────────────┘     └────────────────┘
         ▲                      │                     ▲
         │                      ▼                     │
┌─────────────────┐     ┌──────────────┐     ┌────────────────┐
│  Mobile Client  │     │  EventBridge │────▶│    Lambda      │
└─────────────────┘     └──────────────┘     │  (Scraping)    │
         │                      ▲             └────────────────┘
         ▼                      │                     │
┌─────────────────┐            │             ┌────────────────┐
│    Cognito      │            └─────────────│     S3        │
└─────────────────┘                          └────────────────┘
```

## Core Services

### 1. Authentication & Authorization
#### AWS Cognito
```yaml
CognitoUserPool:
  Type: AWS::Cognito::UserPool
  Properties:
    UserPoolName: RunOnUserPool
    AutoVerifiedAttributes:
      - email
    Policies:
      PasswordPolicy:
        MinimumLength: 8
        RequireUppercase: true
        RequireNumbers: true
        RequireSymbols: true
    Schema:
      - Name: email
        Required: true
        Mutable: true
```

### 2. API Layer
#### API Gateway
- **REST API Configuration**
- **Endpoints:**
  ```yaml
  /events:
    get:
      summary: Get events list
      parameters:
        - name: location
          in: query
          required: false
        - name: date
          in: query
          required: false
      responses:
        200:
          description: Success
    post:
      summary: Create new event
  ```

### 3. Compute Layer
#### Lambda Functions
1. **Event Management:**
```python
def handle_event(event, context):
    """
    Handle event-related operations
    """
    operation = event['operation']
    if operation == 'LIST':
        return list_events(event['filters'])
    elif operation == 'CREATE':
        return create_event(event['data'])
```

2. **Web Scraping:**
```python
def scrape_events(event, context):
    """
    Scheduled web scraping for event discovery
    """
    sources = get_source_configs()
    for source in sources:
        events = scrape_source(source)
        store_events(events)
```

### 4. Data Storage
#### DynamoDB Tables
1. **Events Table:**
```yaml
EventsTable:
  Type: AWS::DynamoDB::Table
  Properties:
    TableName: Events
    AttributeDefinitions:
      - AttributeName: eventId
        AttributeType: S
      - AttributeName: date
        AttributeType: S
    KeySchema:
      - AttributeName: eventId
        KeyType: HASH
    GlobalSecondaryIndexes:
      - IndexName: DateIndex
        KeySchema:
          - AttributeName: date
            KeyType: HASH
```

2. **User Preferences Table:**
```yaml
UserPreferencesTable:
  Type: AWS::DynamoDB::Table
  Properties:
    TableName: UserPreferences
    AttributeDefinitions:
      - AttributeName: userId
        AttributeType: S
    KeySchema:
      - AttributeName: userId
        KeyType: HASH
```

### 5. Storage
#### S3 Buckets
```yaml
EventImagesBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: runon-event-images
    CorsConfiguration:
      CorsRules:
        - AllowedHeaders: ['*']
          AllowedMethods: [GET]
          AllowedOrigins: ['*']
```

## Security Configuration

### 1. IAM Roles and Policies
```yaml
LambdaExecutionRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Version: '2012-10-17'
      Statement:
        - Effect: Allow
          Principal:
            Service: lambda.amazonaws.com
          Action: sts:AssumeRole
```

### 2. Network Security
- VPC Configuration
- Security Groups
- Network ACLs

### 3. Encryption
- At-rest encryption for DynamoDB
- S3 bucket encryption
- SSL/TLS for API endpoints

## Monitoring and Logging

### 1. CloudWatch Configuration
```yaml
CloudWatchLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: /aws/lambda/runon-functions
    RetentionInDays: 14
```

### 2. Metrics and Alarms
```yaml
APILatencyAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: APIHighLatency
    MetricName: Latency
    Namespace: AWS/ApiGateway
    Threshold: 1000
    Period: 300
    EvaluationPeriods: 2
```

## Cost Optimization

### 1. Auto Scaling
```yaml
DynamoDBAutoScaling:
  Type: AWS::ApplicationAutoScaling::ScalableTarget
  Properties:
    MaxCapacity: 100
    MinCapacity: 5
    ResourceId: table/Events
    ScalableDimension: dynamodb:table:ReadCapacityUnits
    ServiceNamespace: dynamodb
```

### 2. Resource Limits
- Lambda concurrent executions
- API Gateway throttling
- DynamoDB provisioned capacity

## Deployment Configuration

### 1. CloudFormation Template
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'RunOn! Application Infrastructure'

Resources:
  # ... (previously defined resources)

Outputs:
  ApiEndpoint:
    Description: API Gateway endpoint URL
    Value: !Sub https://${ApiGateway}.execute-api.${AWS::Region}.amazonaws.com/prod
```

### 2. CI/CD Pipeline
```yaml
CodePipeline:
  Type: AWS::CodePipeline::Pipeline
  Properties:
    Name: RunOnDeploymentPipeline
    Stages:
      - Name: Source
        Actions:
          - Name: Source
            ActionTypeId:
              Category: Source
              Provider: GitHub
      - Name: Deploy
        Actions:
          - Name: Deploy
            ActionTypeId:
              Category: Deploy
              Provider: CloudFormation
```

## Disaster Recovery

### 1. Backup Strategy
- DynamoDB point-in-time recovery
- S3 versioning
- Regular snapshot scheduling

### 2. Recovery Procedures
- Data restoration process
- Service failover configuration
- Incident response plan

## Future Considerations

### 1. Scalability
- Multi-region deployment
- Enhanced caching strategy
- Performance optimization

### 2. Feature Expansion
- Real-time updates with WebSocket API
- Machine learning integration
- Enhanced analytics capabilities
