---
name: disaster-recovery
description: AWS-native disaster recovery using Resilience Hub, Fault Injection Service with stop conditions, multi-region failover, and validated restore testing
license: Apache-2.0
skill_category: operations
difficulty: advanced
tags: [disaster-recovery, aws, multi-region, fis, chaos-engineering, resilience-hub, automation]
related_policies:
  - Disaster_Recovery_Plan.md
  - Business_Continuity_Plan.md
  - Backup_Recovery_Policy.md
  - CLASSIFICATION.md
compliance_frameworks:
  - ISO 27001:2022 (A.17.2 Redundancies)
  - NIST CSF 2.0 (RC.RP-1, PR.IP-4)
  - CIS Controls v8.1 (11.5 Disaster Recovery Testing)
  - AWS Well-Architected Framework (Reliability Pillar)
---

# 🔥 Disaster Recovery Operations

**AWS-Native Technical Resilience Through Chaos Engineering**

## Purpose

This skill defines **AWS-native disaster recovery procedures** leveraging AWS Resilience Hub, AWS Fault Injection Service (FIS), and Systems Manager automation for systematic technical recovery validation. Disaster recovery focuses on infrastructure and data restoration while business continuity handles operational procedures.

Based on the [Disaster Recovery Plan](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Disaster_Recovery_Plan.md) from Hack23 AB's ISMS framework, this skill demonstrates how **evidence-based chaos engineering directly enables both technical resilience and competitive advantage**—providing auditable proof of recovery capabilities through continuous validation.

## Rules (Disaster Recovery MUST/MUST NOT)

### 🎯 MUST: Mandatory Disaster Recovery Requirements

#### AWS Resilience Hub Policy Enforcement
- **MUST define Resilience Hub policies** for all production applications:
  - 🎯 RTO/RPO requirements per [Classification Framework](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/CLASSIFICATION.md)
  - 🔰 Application resilience assessments (daily for critical systems)
  - 🚦 Deployment gating based on resilience compliance
  - 📊 Evidence collection and audit trail generation

#### Multi-Region Architecture
- **MUST implement multi-region failover** for critical systems:
  - 🌍 Cross-region replication (eu-west-1 ↔ eu-central-1 minimum)
  - 🔄 Automated failover mechanisms (Route 53 health checks)
  - 📦 Immutable backups in multiple regions
  - ⚡ Sub-5-minute RTO for mission-critical applications

#### Chaos Engineering with FIS
- **MUST conduct systematic chaos experiments**:
  - 🧪 Monthly chaos experiments for critical systems (100% coverage)
  - 🎯 Quarterly experiments for high-priority systems (95% coverage)
  - 📋 FIS templates with SSM automation integration
  - ✅ Automated recovery validation and evidence collection
  - 🛑 Every FIS template MUST have a CloudWatch alarm stop condition (`Source: aws:cloudwatch:alarm`); `Source: none` is prohibited
  - 🔐 FIS/SSM roles scoped to specific document ARNs and a specific `iam:PassRole` target — no `Resource: '*'` for automation, no `*FullAccess` managed policies

#### Infrastructure as Code (IaC) for Recovery
- **MUST maintain IaC for disaster recovery**:
  - 📝 CloudFormation templates for all infrastructure
  - 🔒 Version-controlled IaC in Git repositories
  - 🧪 Automated IaC testing in non-production environments
  - 🔄 Rollback procedures through IaC versioning

### ⚠ MUST NOT: Prohibited Disaster Recovery Practices

#### Untested Recovery Procedures
- **MUST NOT rely on untested DR capabilities**:
  - ❌ No assumptions about failover without validation
  - ❌ No untested backup restore procedures
  - ❌ No unvalidated cross-region replication
  - ❌ No undocumented recovery steps

#### Single-Region Dependencies
- **MUST NOT create single-region failure points** for critical systems:
  - ❌ No single-region data storage for critical data
  - ❌ No single-region compute dependencies
  - ❌ No single-region DNS resolution
  - ❌ No absence of cross-region backup replication

#### Manual Recovery Procedures
- **MUST NOT rely solely on manual recovery**:
  - ❌ No recovery procedures requiring human intervention for critical systems
  - ❌ No undocumented runbooks without automation
  - ❌ No recovery steps not encoded in SSM documents
  - ❌ No testing procedures without evidence collection

## Examples

### Example 1: AWS Fault Injection Service with SSM Automation

**Scenario**: Chaos experiment simulating API Gateway Lambda access denial

**FIS Experiment Template**:
```yaml
# cloudformation/fis-api-lambda-deny.yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'FIS Chaos Experiment - API Gateway Lambda Access Denial'

Parameters:
  FaultDuration:
    Type: String
    Default: 'PT5M'
    # Must stay below the FIS action maxDuration (PT8M) so the SSM rollback
    # step always runs inside the experiment window.
    AllowedValues: ['PT1M', 'PT2M', 'PT3M', 'PT5M']
    Description: 'Fault injection duration (ISO 8601 format)'
  TargetApplicationRoleName:
    Type: String
    Default: 'ApiGatewayLambdaRole'
    AllowedPattern: '^[A-Za-z0-9+=,.@_-]{1,64}$'
    Description: 'IAM role used by API Gateway to invoke the Lambda (fault target)'
  ApiName:
    Type: String
    AllowedPattern: '^[A-Za-z0-9 ._-]{1,128}$'
    Description: 'API Gateway API name (CloudWatch ApiName dimension) watched by the stop-condition alarm'

Resources:
  # IAM Policy to deny Lambda invocation
  LambdaDenyPolicy:
    Type: AWS::IAM::ManagedPolicy
    Properties:
      ManagedPolicyName: FIS-Lambda-Deny-Policy
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Deny
            Action:
              - 'lambda:InvokeFunction'
              - 'lambda:InvokeAsync'
            Resource: '*'

  # SSM Automation Document for IAM policy injection
  IamPolicyInjectionDocument:
    Type: AWS::SSM::Document
    Properties:
      Name: 'FIS-IAM-Policy-Attach-Detach'
      DocumentType: Automation
      Content:
        description: 'SSM Document for injecting IAM policy denial faults'
        schemaVersion: '0.3'
        assumeRole: '{{ AutomationAssumeRole }}'
        parameters:
          TargetResourceDenyPolicyArn:
            type: String
            description: 'ARN of Deny IAM Policy'
          Duration:
            type: String
            description: 'Fault injection duration (ISO 8601)'
            allowedPattern: '^PT([1-5])M$'
          TargetApplicationRoleName:
            type: String
            description: 'Target IAM role name'
          AutomationAssumeRole:
            type: String
            description: 'SSM Automation role ARN'
        mainSteps:
          - name: AttachDenyPolicy
            action: 'aws:executeAwsApi'
            inputs:
              Service: iam
              Api: AttachRolePolicy
              RoleName: '{{ TargetApplicationRoleName }}'
              PolicyArn: '{{ TargetResourceDenyPolicyArn }}'
            description: 'Attach deny policy to inject fault'
            timeoutSeconds: 10
          
          - name: FaultInjectionDuration
            action: 'aws:sleep'
            inputs:
              Duration: '{{ Duration }}'
            description: 'Maintain fault for specified duration'
            onFailure: 'step:RollbackDetachPolicy'
            onCancel: 'step:RollbackDetachPolicy'
            nextStep: RollbackDetachPolicy
          
          - name: RollbackDetachPolicy
            action: 'aws:executeAwsApi'
            inputs:
              Service: iam
              Api: DetachRolePolicy
              RoleName: '{{ TargetApplicationRoleName }}'
              PolicyArn: '{{ TargetResourceDenyPolicyArn }}'
            description: 'Remove deny policy to end fault injection'
            timeoutSeconds: 10
            isEnd: true

  # FIS Experiment Template
  FisDenyApiGatewayLambdaTemplate:
    Type: AWS::FIS::ExperimentTemplate
    Properties:
      Description: 'Deny API Gateway Lambda access via SSM automation'
      # SSM automation actions have no FIS targets, but the property is required
      Targets: {}
      Actions:
        InjectAccessDenied:
          ActionId: 'aws:ssm:start-automation-execution'
          Description: 'Inject Lambda access denial fault'
          Parameters:
            documentArn: !Sub 'arn:aws:ssm:${AWS::Region}:${AWS::AccountId}:document/${IamPolicyInjectionDocument}'
            documentParameters: !Sub |
              {
                "TargetResourceDenyPolicyArn": "${LambdaDenyPolicy}",
                "Duration": "${FaultDuration}",
                "TargetApplicationRoleName": "${TargetApplicationRoleName}",
                "AutomationAssumeRole": "${SsmAutomationRole.Arn}"
              }
            maxDuration: 'PT8M'
      RoleArn: !GetAtt FisExperimentRole.Arn
      # MANDATORY guardrail: FIS halts the experiment (and the SSM document
      # rolls back) as soon as the alarm enters ALARM. Never `Source: none`.
      StopConditions:
        - Source: 'aws:cloudwatch:alarm'
          Value: !GetAtt ApiGateway5xxAlarm.Arn
      LogConfiguration:
        LogSchemaVersion: 2
        CloudWatchLogsConfiguration:
          LogGroupArn: !GetAtt FisExperimentLogGroup.Arn
      # AWS::FIS::ExperimentTemplate Tags is a key/value MAP (not a list)
      Tags:
        Name: DENY-API-LAMBDA
        FaultType: AccessDenial
        Service: Lambda

  # IAM Role for SSM Automation
  SsmAutomationRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ssm.amazonaws.com
            Action: 'sts:AssumeRole'
      Policies:
        - PolicyName: IAMPolicyManagement
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              # Least privilege: may ONLY attach/detach the FIS deny policy, and
              # ONLY on the target application role. Never 'Resource: *' for
              # iam:AttachRolePolicy (would allow attaching AdministratorAccess
              # to any role = privilege escalation).
              - Effect: Allow
                Action:
                  - 'iam:AttachRolePolicy'
                  - 'iam:DetachRolePolicy'
                Resource: !Sub 'arn:${AWS::Partition}:iam::${AWS::AccountId}:role/${TargetApplicationRoleName}'
                Condition:
                  ArnEquals:
                    'iam:PolicyARN': !Ref LambdaDenyPolicy
              - Effect: Allow
                Action:
                  - 'iam:GetRole'
                  - 'iam:ListAttachedRolePolicies'
                Resource: !Sub 'arn:${AWS::Partition}:iam::${AWS::AccountId}:role/${TargetApplicationRoleName}'

  # IAM Role for FIS Experiment Execution
  FisExperimentRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: fis.amazonaws.com
            Action: 'sts:AssumeRole'
      # No CloudWatchLogsFullAccess and no 'Resource: *' for automation:
      # the role may only start THIS document and pass THIS automation role.
      Policies:
        - PolicyName: FISExperimentExecution
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - 'ssm:StartAutomationExecution'
                Resource: !Sub 'arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:automation-definition/${IamPolicyInjectionDocument}:*'
              - Effect: Allow
                Action:
                  - 'ssm:GetAutomationExecution'
                  - 'ssm:StopAutomationExecution'
                Resource: !Sub 'arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:automation-execution/*'
              - Effect: Allow
                Action: 'iam:PassRole'
                Resource: !GetAtt SsmAutomationRole.Arn
                Condition:
                  StringEquals:
                    'iam:PassedToService': 'ssm.amazonaws.com'
              # Experiment logging: write only to the experiment's log group.
              - Effect: Allow
                Action:
                  - 'logs:CreateLogStream'
                  - 'logs:PutLogEvents'
                Resource: !Sub '${FisExperimentLogGroup.Arn}'
              # Log-delivery setup APIs do not support resource-level permissions.
              - Effect: Allow
                Action:
                  - 'logs:CreateLogDelivery'
                  - 'logs:PutResourcePolicy'
                  - 'logs:DescribeResourcePolicies'
                  - 'logs:DescribeLogGroups'
                Resource: '*'

  # Dedicated log group for FIS experiment logs
  FisExperimentLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: '/aws/fis/deny-api-lambda'
      RetentionInDays: 90

  # CloudWatch Alarm for experiment validation (also the FIS stop condition)
  ApiGateway5xxAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: FIS-API-Gateway-5xx-Errors
      AlarmDescription: 'Detect API Gateway errors during chaos experiment'
      MetricName: 5XXError
      Namespace: AWS/ApiGateway
      # Without the ApiName dimension the metric has no data points and the
      # alarm (= FIS stop condition) would never fire.
      Dimensions:
        - Name: ApiName
          Value: !Ref ApiName
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 1
      Threshold: 10
      ComparisonOperator: GreaterThanThreshold
      TreatMissingData: notBreaching
      ActionsEnabled: true
      AlarmActions:
        - !Ref ChaosExperimentAlertTopic

  # SNS Topic for chaos experiment alerts
  ChaosExperimentAlertTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: ChaosExperimentAlerts
      DisplayName: 'FIS Chaos Experiment Notifications'
      Subscription:
        - Endpoint: 'devops@hack23.com'
          Protocol: email

Outputs:
  FisExperimentTemplateId:
    Description: 'FIS Experiment Template ID'
    Value: !GetAtt FisDenyApiGatewayLambdaTemplate.Id
    Export:
      Name: !Sub '${AWS::StackName}-FISTemplateId'

  SsmDocumentName:
    Description: 'SSM Automation Document Name'
    Value: !Ref IamPolicyInjectionDocument
```

**Python Script to Execute and Validate Experiment**:
```python
# chaos_experiment_executor.py
import boto3
import json
import time
from datetime import datetime, timedelta
from dataclasses import dataclass
from typing import Dict, List, Optional

EXPERIMENT_TIMEOUT_SECONDS = 15 * 60   # FIS maxDuration (8 min) + margin
EVIDENCE_RETENTION_YEARS = 3

@dataclass
class ExperimentResult:
    """Chaos experiment execution result"""
    experiment_id: str
    template_id: str
    start_time: datetime
    end_time: datetime
    status: str
    rto_achieved: bool
    rpo_achieved: Optional[bool]   # None = not measured (never assume compliance)
    recovery_time_seconds: float
    evidence_artifacts: List[str]

class ChaosExperimentExecutor:
    """Execute and validate AWS FIS chaos experiments"""
    
    def __init__(self, api_name: str, function_name: str,
                 ssm_document_name: str = 'FIS-IAM-Policy-Attach-Detach',
                 evidence_bucket: str = 'hack23-dr-evidence',
                 region: str = 'eu-west-1'):
        # Metrics MUST be queried with dimensions; without them CloudWatch
        # returns no data points and every health check would "pass".
        self.api_name = api_name
        self.function_name = function_name
        self.ssm_document_name = ssm_document_name
        self.evidence_bucket = evidence_bucket  # MUST have Object Lock enabled
        self.fis = boto3.client('fis', region_name=region)
        self.ssm = boto3.client('ssm', region_name=region)
        self.cloudwatch = boto3.client('cloudwatch', region_name=region)
        self.s3 = boto3.client('s3', region_name=region)
    
    def execute_chaos_experiment(
        self, 
        template_id: str,
        tags: Dict[str, str] = None
    ) -> ExperimentResult:
        """Execute FIS chaos experiment with automated validation"""
        
        print(f"🧪 Starting chaos experiment: {template_id}")
        start_time = datetime.utcnow()
        
        # Start FIS experiment
        response = self.fis.start_experiment(
            experimentTemplateId=template_id,
            tags=tags or {'ExecutedBy': 'AutomatedChaosEngineering'}
        )
        
        experiment_id = response['experiment']['id']
        print(f"📊 Experiment ID: {experiment_id}")
        
        # Monitor experiment execution
        experiment_status = self._monitor_experiment(experiment_id)
        
        # Validate recovery
        recovery_metrics = self._validate_recovery(experiment_id)
        
        end_time = datetime.utcnow()
        recovery_time = (end_time - start_time).total_seconds()
        
        # Collect evidence artifacts
        evidence = self._collect_evidence(experiment_id, start_time)
        
        result = ExperimentResult(
            experiment_id=experiment_id,
            template_id=template_id,
            start_time=start_time,
            end_time=end_time,
            status=experiment_status,
            rto_achieved=recovery_time <= 300,  # 5-minute RTO target
            rpo_achieved=(None if recovery_metrics['data_loss_seconds'] is None
                          else recovery_metrics['data_loss_seconds'] <= 60),  # 1-minute RPO
            recovery_time_seconds=recovery_time,
            evidence_artifacts=evidence
        )
        
        # Store experiment results
        self._store_experiment_results(result)
        
        return result
    
    def _monitor_experiment(self, experiment_id: str) -> str:
        """Monitor FIS experiment execution (bounded wait, fail safe)"""
        deadline = time.monotonic() + EXPERIMENT_TIMEOUT_SECONDS
        while time.monotonic() < deadline:
            response = self.fis.get_experiment(id=experiment_id)
            status = response['experiment']['state']['status']
            
            print(f"⏳ Experiment status: {status}")
            
            if status in ['completed', 'stopped', 'failed', 'cancelled']:
                return status
            
            time.sleep(10)
        
        # Never leave a fault injected: stop the experiment (FIS cancels the
        # SSM automation, whose onCancel step detaches the deny policy).
        self.fis.stop_experiment(id=experiment_id)
        return 'timed-out-stopped'
    
    def _validate_recovery(self, experiment_id: str) -> Dict[str, any]:
        """Validate system recovery after chaos experiment"""
        
        # Check API Gateway health
        api_health = self._check_api_health()
        
        # Check Lambda function health
        lambda_health = self._check_lambda_health()
        
        # Check database connectivity
        database_health = self._check_database_health()
        
        # Measure data consistency
        data_loss = self._measure_data_loss()
        
        return {
            'api_health': api_health,
            'lambda_health': lambda_health,
            'database_health': database_health,
            'data_loss_seconds': data_loss
        }
    
    def _check_api_health(self) -> bool:
        """Verify API Gateway health"""
        # Query CloudWatch metrics for API Gateway
        response = self.cloudwatch.get_metric_statistics(
            Namespace='AWS/ApiGateway',
            MetricName='5XXError',
            Dimensions=[{'Name': 'ApiName', 'Value': self.api_name}],
            StartTime=datetime.utcnow() - timedelta(minutes=5),
            EndTime=datetime.utcnow(),
            Period=300,
            Statistics=['Sum']
        )
        
        error_count = sum(dp['Sum'] for dp in response['Datapoints'])
        return error_count < 10  # Acceptable error threshold
    
    def _check_lambda_health(self) -> bool:
        """Verify Lambda function health"""
        # Check Lambda invocation metrics
        response = self.cloudwatch.get_metric_statistics(
            Namespace='AWS/Lambda',
            MetricName='Errors',
            Dimensions=[{'Name': 'FunctionName', 'Value': self.function_name}],
            StartTime=datetime.utcnow() - timedelta(minutes=5),
            EndTime=datetime.utcnow(),
            Period=300,
            Statistics=['Sum']
        )
        
        error_count = sum(dp['Sum'] for dp in response['Datapoints'])
        return error_count < 5
    
    def _check_database_health(self) -> Optional[bool]:
        """Verify database connectivity and consistency"""
        # Implement for your data store (e.g. DescribeTable status == ACTIVE).
        # Until implemented, report "not measured" — never a fake success,
        # because these results are stored as audit evidence.
        return None
    
    def _measure_data_loss(self) -> Optional[float]:
        """Measure RPO compliance (data loss in seconds)"""
        # Implement by comparing the latest restorable time / last replicated
        # write with the failure time. None = not measured.
        return None
    
    def _collect_evidence(self, experiment_id: str, start_time: datetime) -> List[str]:
        """Collect evidence artifacts for audit trail"""
        evidence = []
        
        # FIS experiment logs
        fis_logs = f'fis-experiments/{experiment_id}.json'
        evidence.append(fis_logs)
        
        # SSM automation execution logs
        # FIS does not tag automation executions with the experiment ID, and
        # 'Tag:...' is not a valid filter key: filter by document + start time.
        ssm_executions = self.ssm.list_automation_executions(
            Filters=[
                {'Key': 'DocumentNamePrefix', 'Values': [self.ssm_document_name]},
                {'Key': 'StartTimeAfter',
                 'Values': [(start_time - timedelta(minutes=1)).strftime('%Y-%m-%dT%H:%M:%SZ')]}
            ]
        )
        for execution in ssm_executions['AutomationExecutions']:
            ssm_log = f'ssm-executions/{execution["AutomationExecutionId"]}.json'
            evidence.append(ssm_log)
        
        # CloudWatch metrics snapshots
        cw_metrics = f'cloudwatch-metrics/{experiment_id}.json'
        evidence.append(cw_metrics)
        
        return evidence
    
    def _store_experiment_results(self, result: ExperimentResult):
        """Store experiment results as tamper-proof (WORM) evidence"""
        results_key = f'chaos-experiments/{result.start_time.strftime("%Y-%m")}/{result.experiment_id}.json'
        retain_until = datetime.utcnow() + timedelta(days=365 * EVIDENCE_RETENTION_YEARS)
        
        # Immutability comes from S3 Object Lock (bucket created with Object
        # Lock enabled), NOT from the storage class.
        self.s3.put_object(
            Bucket=self.evidence_bucket,
            Key=results_key,
            Body=json.dumps({
                'experiment_id': result.experiment_id,
                'template_id': result.template_id,
                'start_time': result.start_time.isoformat(),
                'end_time': result.end_time.isoformat(),
                'status': result.status,
                'rto_achieved': result.rto_achieved,
                'rpo_achieved': result.rpo_achieved,
                'recovery_time_seconds': result.recovery_time_seconds,
                'evidence_artifacts': result.evidence_artifacts
            }, indent=2),
            ContentType='application/json',
            StorageClass='GLACIER_IR',
            ServerSideEncryption='aws:kms',
            ObjectLockMode='COMPLIANCE',
            ObjectLockRetainUntilDate=retain_until,
            ChecksumAlgorithm='SHA256',
            Tagging=f'ComplianceEvidence=true&RetentionYears={EVIDENCE_RETENTION_YEARS}'
        )
        
        print(f"✅ Experiment results stored: s3://{self.evidence_bucket}/{results_key}")

# Example usage
if __name__ == '__main__':
    executor = ChaosExperimentExecutor(
        api_name='hack23-api',              # CloudWatch ApiName dimension
        function_name='hack23-api-handler'  # Lambda behind the API
    )
    
    # Execute Lambda access denial experiment
    result = executor.execute_chaos_experiment(
        template_id='EXT1234567890abcdef',
        tags={'Service': 'API Gateway', 'FaultType': 'AccessDenial'}
    )
    
    print(f"\n📊 Experiment Results:")
    print(f"  Status: {result.status}")
    print(f"  Recovery Time: {result.recovery_time_seconds:.2f}s")
    print(f"  RTO Achieved: {'✅' if result.rto_achieved else '❌'}")
    rpo_label = '⚪ not measured' if result.rpo_achieved is None else ('✅' if result.rpo_achieved else '❌')
    print(f"  RPO Achieved: {rpo_label}")
    print(f"  Evidence Artifacts: {len(result.evidence_artifacts)}")
```

### Example 2: AWS Resilience Hub Policy and Assessment

**Scenario**: Mission-critical resilience policy for multi-region Lambda architecture

**Resilience Hub CloudFormation**:
```yaml
# cloudformation/resilience-hub-policy.yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'AWS Resilience Hub Mission Critical Policy'

# The regional application stacks are deployed SEPARATELY in each region
# (e.g. by the CI pipeline, from versioned templates in this repository).
# A nested AWS::CloudFormation::Stack always deploys in the PARENT's region,
# so it cannot create the Frankfurt stack from an Ireland parent stack.
Parameters:
  IrelandStackArn:
    Type: String
    AllowedPattern: '^arn:aws:cloudformation:eu-west-1:\d{12}:stack/.+$'
  FrankfurtStackArn:
    Type: String
    AllowedPattern: '^arn:aws:cloudformation:eu-central-1:\d{12}:stack/.+$'
  IrelandApiDomainName:
    Type: String
    Description: 'Regional API Gateway custom domain target (RegionalDomainName) in eu-west-1'
  IrelandApiHostedZoneId:
    Type: String
    Description: 'Regional API Gateway hosted zone ID (RegionalHostedZoneId) in eu-west-1'
  FrankfurtApiDomainName:
    Type: String
    Description: 'Regional API Gateway custom domain target (RegionalDomainName) in eu-central-1'
  FrankfurtApiHostedZoneId:
    Type: String
    Description: 'Regional API Gateway hosted zone ID (RegionalHostedZoneId) in eu-central-1'

Resources:
  # Mission Critical Resilience Policy
  MissionCriticalPolicy:
    Type: AWS::ResilienceHub::ResiliencyPolicy
    Properties:
      PolicyName: 'Hack23-Mission-Critical-Policy'
      PolicyDescription: 'RTO < 1hr, RPO < 15min for mission-critical applications'
      Tier: MissionCritical
      DataLocationConstraint: AnyLocation
      Policy:
        Software:
          RpoInSecs: 300    # 5 minutes
          RtoInSecs: 3600   # 1 hour
        Hardware:
          RpoInSecs: 1      # Near-instant
          RtoInSecs: 1      # Near-instant
        AZ:
          RpoInSecs: 1      # Multi-AZ instant failover
          RtoInSecs: 1      # Multi-AZ instant failover
        Region:
          RpoInSecs: 5      # Cross-region minimal lag
          RtoInSecs: 3600   # 1-hour regional failover
      Tags:            # ResilienceHub Tags is a key/value MAP
        Tier: MissionCritical
        Owner: CTO

  # Resilience Hub Application Definition
  MultiRegionLambdaApp:
    Type: AWS::ResilienceHub::App
    Properties:
      Name: 'hack23-multi-region-lambda'
      Description: 'Multi-region Lambda API with global table backend'
      AppAssessmentSchedule: Daily
      ResiliencyPolicyArn: !Ref MissionCriticalPolicy
      AppTemplateBody: |
        {
          "version": 2.0,
          "resources": [
            {
              "logicalResourceId": {
                "identifier": "HealthCheckFunction",
                "logicalStackName": "IrelandStack"
              },
              "type": "AWS::Lambda::Function",
              "name": "healthcheck-function-ireland"
            },
            {
              "logicalResourceId": {
                "identifier": "HealthCheckFunction",
                "logicalStackName": "FrankfurtStack"
              },
              "type": "AWS::Lambda::Function",
              "name": "healthcheck-function-frankfurt"
            },
            {
              "logicalResourceId": {
                "identifier": "GlobalTable",
                "logicalStackName": "IrelandStack"
              },
              "type": "AWS::DynamoDB::GlobalTable",
              "name": "hack23-global-table"
            }
          ],
          "appComponents": [
            {
              "id": "ComputeComponent-Lambda",
              "name": "Lambda-HealthCheck-MultiRegion",
              "type": "AWS::ResilienceHub::ComputeAppComponent",
              "resourceNames": [
                "healthcheck-function-ireland",
                "healthcheck-function-frankfurt"
              ]
            },
            {
              "id": "DatabaseComponent-DynamoDB",
              "name": "DynamoDB-GlobalTable",
              "type": "AWS::ResilienceHub::DatabaseAppComponent",
              "resourceNames": ["hack23-global-table"]
            }
          ]
        }
      ResourceMappings:
        - LogicalStackName: 'IrelandStack'
          MappingType: CfnStack
          PhysicalResourceId:
            Identifier: !Ref IrelandStackArn
            Type: Arn
            AwsRegion: eu-west-1
            AwsAccountId: !Ref AWS::AccountId
        - LogicalStackName: 'FrankfurtStack'
          MappingType: CfnStack
          PhysicalResourceId:
            Identifier: !Ref FrankfurtStackArn
            Type: Arn
            AwsRegion: eu-central-1
            AwsAccountId: !Ref AWS::AccountId
      Tags:
        Environment: Production
        Criticality: MissionCritical

  # Route 53 Health Check for Ireland
  IrelandHealthCheck:
    Type: AWS::Route53::HealthCheck
    Properties:
      HealthCheckConfig:
        Type: HTTPS
        Port: 443
        ResourcePath: '/v1/healthcheck'
        FullyQualifiedDomainName: 'api-ireland.hack23.com'
        RequestInterval: 10
        FailureThreshold: 2
        EnableSNI: true
      HealthCheckTags:
        - Key: Region
          Value: eu-west-1
        - Key: Purpose
          Value: MultiRegionFailover

  # Route 53 Health Check for Frankfurt
  FrankfurtHealthCheck:
    Type: AWS::Route53::HealthCheck
    Properties:
      HealthCheckConfig:
        Type: HTTPS
        Port: 443
        ResourcePath: '/v1/healthcheck'
        FullyQualifiedDomainName: 'api-frankfurt.hack23.com'
        RequestInterval: 10
        FailureThreshold: 2
        EnableSNI: true
      HealthCheckTags:
        - Key: Region
          Value: eu-central-1
        - Key: Purpose
          Value: MultiRegionFailover

  # Route 53 Weighted Routing for Active-Active Multi-Region
  ApiRecordSetGroup:
    Type: AWS::Route53::RecordSetGroup
    Properties:
      HostedZoneName: 'hack23.com.'
      RecordSets:
        - Name: 'api.hack23.com.'
          Type: A
          SetIdentifier: 'api-ireland'
          Weight: 50
          HealthCheckId: !Ref IrelandHealthCheck
          AliasTarget:
            HostedZoneId: !Ref IrelandApiHostedZoneId
            DNSName: !Ref IrelandApiDomainName
            EvaluateTargetHealth: true
        - Name: 'api.hack23.com.'
          Type: A
          SetIdentifier: 'api-frankfurt'
          Weight: 50
          HealthCheckId: !Ref FrankfurtHealthCheck
          AliasTarget:
            HostedZoneId: !Ref FrankfurtApiHostedZoneId
            DNSName: !Ref FrankfurtApiDomainName
            EvaluateTargetHealth: true

Outputs:
  ResiliencyPolicyArn:
    Description: 'Mission Critical Resilience Policy ARN'
    Value: !Ref MissionCriticalPolicy
    Export:
      Name: !Sub '${AWS::StackName}-PolicyArn'

  ApplicationArn:
    Description: 'Resilience Hub Application ARN'
    Value: !GetAtt MultiRegionLambdaApp.AppArn
    Export:
      Name: !Sub '${AWS::StackName}-AppArn'

  IrelandHealthCheckId:
    Description: 'Route 53 Health Check for Ireland'
    Value: !Ref IrelandHealthCheck

  FrankfurtHealthCheckId:
    Description: 'Route 53 Health Check for Frankfurt'
    Value: !Ref FrankfurtHealthCheck
```

### Example 3: DynamoDB Point-in-Time Recovery with SSM

**Scenario**: Automated PITR recovery testing for DynamoDB global table

**SSM-Based Recovery Testing**:
```yaml
# cloudformation/dynamodb-pitr-recovery.yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'DynamoDB PITR Recovery with FIS + SSM Automation'

Parameters:
  RecoveryPointDateTime:
    Type: String
    # Must be within the table's PITR window (EarliestRestorableDateTime ..
    # LatestRestorableDateTime, max 35 days).
    AllowedPattern: '^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$'
    Description: 'Point in time to restore (UTC, ISO 8601, e.g. 2026-12-24T10:00:00Z)'

Resources:
  # FIS Experiment Template for PITR Recovery
  DynamoDBPitrRecoveryTemplate:
    Type: AWS::FIS::ExperimentTemplate
    Properties:
      Description: 'Validate DynamoDB PITR recovery capability'
      # SSM automation actions have no FIS targets, but the property is required
      Targets: {}
      Actions:
        RestoreTablePITR:
          ActionId: 'aws:ssm:start-automation-execution'
          Description: 'Restore DynamoDB table from point-in-time'
          Parameters:
            documentArn: !Sub 'arn:aws:ssm:${AWS::Region}::document/AWSResilienceHub-RestoreDynamoDBTableToPointInTimeSOP_2020-04-01'
            documentParameters: !Sub |
              {
                "DynamoDBTableSourceName": "hack23-global-table",
                "DynamoDBTableTargetName": "hack23-global-table-pitr-test",
                "RecoveryPointDateTime": "${RecoveryPointDateTime}",
                "CopyAllProperties": false,
                "AutomationAssumeRole": "${DynamoDBRecoveryRole.Arn}"
              }
            maxDuration: 'PT30M'
      # CopyAllProperties=false: the restore only needs the permissions granted
      # to DynamoDBRecoveryRole below. Setting it to true makes the SOP also copy
      # TTL, autoscaling, alarms, streams and tags, which requires extra
      # permissions: check the document's required permissions
      # (`aws ssm describe-document --name <doc>`) before enabling it.
      RoleArn: !GetAtt FisExperimentRole.Arn
      # MANDATORY guardrail: stop if the production table shows impact.
      StopConditions:
        - Source: 'aws:cloudwatch:alarm'
          Value: !GetAtt ProductionTableThrottleAlarm.Arn
      Tags:            # AWS::FIS::ExperimentTemplate Tags is a key/value MAP
        TestType: PITR-Recovery
        Service: DynamoDB

  # IAM Role for DynamoDB Recovery SSM Automation
  DynamoDBRecoveryRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: DynamoDB-PITR-Recovery-Role
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ssm.amazonaws.com
            Action: 'sts:AssumeRole'
      Policies:
        - PolicyName: DynamoDBRecoveryPermissions
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              # Source (production) table: read/restore only. No DeleteTable,
              # UpdateTable or UpdateContinuousBackups (could destroy data or
              # disable PITR = anti-recovery).
              - Effect: Allow
                Action:
                  - 'dynamodb:RestoreTableToPointInTime'
                  - 'dynamodb:DescribeTable'
                  - 'dynamodb:DescribeContinuousBackups'
                Resource: !Sub 'arn:${AWS::Partition}:dynamodb:${AWS::Region}:${AWS::AccountId}:table/hack23-global-table'
              # Restore target: only tables with the -pitr-test suffix.
              - Effect: Allow
                Action:
                  - 'dynamodb:DescribeTable'
                  - 'dynamodb:DeleteTable'
                  - 'dynamodb:Scan'
                  - 'dynamodb:Query'
                  - 'dynamodb:GetItem'
                  - 'dynamodb:PutItem'
                  - 'dynamodb:UpdateItem'
                  - 'dynamodb:DeleteItem'
                  - 'dynamodb:BatchWriteItem'
                Resource: !Sub 'arn:${AWS::Partition}:dynamodb:${AWS::Region}:${AWS::AccountId}:table/*-pitr-test'

  # IAM Role for FIS Experiment
  FisExperimentRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: FIS-DynamoDB-Recovery-Role
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: fis.amazonaws.com
            Action: 'sts:AssumeRole'
      Policies:
        - PolicyName: FISSSMExecution
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              # Only the AWS-owned PITR restore document, never 'Resource: *'
              - Effect: Allow
                Action:
                  - 'ssm:StartAutomationExecution'
                # AWS-owned document: account segment is not this account
                Resource: !Sub 'arn:${AWS::Partition}:ssm:${AWS::Region}:*:automation-definition/AWSResilienceHub-RestoreDynamoDBTableToPointInTimeSOP_2020-04-01:*'
              - Effect: Allow
                Action:
                  - 'ssm:GetAutomationExecution'
                  - 'ssm:StopAutomationExecution'
                Resource: !Sub 'arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:automation-execution/*'
              # May pass ONLY the recovery role, and only to SSM
              - Effect: Allow
                Action: 'iam:PassRole'
                Resource: !GetAtt DynamoDBRecoveryRole.Arn
                Condition:
                  StringEquals:
                    'iam:PassedToService': 'ssm.amazonaws.com'

  # Stop condition: production table read throttling (e.g. the validation
  # scans or the restore start hurting live traffic)
  ProductionTableThrottleAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: FIS-PITR-Production-Table-Throttling
      AlarmDescription: 'Stop PITR recovery test if the production table is throttled'
      Namespace: AWS/DynamoDB
      MetricName: ReadThrottleEvents
      Dimensions:
        - Name: TableName
          Value: hack23-global-table
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 1
      Threshold: 0
      ComparisonOperator: GreaterThanThreshold
      TreatMissingData: notBreaching

  # Lambda function for post-recovery validation
  RecoveryValidationFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: DynamoDB-Recovery-Validator
      Runtime: python3.11
      Handler: index.lambda_handler
      Role: !GetAtt RecoveryValidationRole.Arn
      # Invoke AFTER the FIS experiment completes (e.g. from the executor
      # script). Large restores can take longer than 15 min: in that case run
      # the validation from Step Functions with a wait loop instead.
      Timeout: 900
      Environment:
        Variables:
          SOURCE_TABLE: 'hack23-global-table'
          TARGET_TABLE: 'hack23-global-table-pitr-test'
      Code:
        ZipFile: |
          import boto3
          import json
          import os
          from decimal import Decimal
          
          dynamodb = boto3.resource('dynamodb')
          TEST_SUFFIX = '-pitr-test'
          
          def lambda_handler(event, context):
              """Validate DynamoDB PITR recovery data integrity"""
              
              # Table names come ONLY from deployment configuration, never from
              # the invocation event (an event could otherwise point the
              # cleanup step at the production table and delete it).
              source_table_name = os.environ['SOURCE_TABLE']
              target_table_name = os.environ['TARGET_TABLE']
              if (target_table_name == source_table_name
                      or not target_table_name.endswith(TEST_SUFFIX)):
                  raise ValueError('Unsafe configuration: target must be a distinct *-pitr-test table')
              
              # The restored table must be ACTIVE before it can be read
              dynamodb.meta.client.get_waiter('table_exists').wait(
                  TableName=target_table_name,
                  WaiterConfig={'Delay': 20, 'MaxAttempts': 40}
              )
              
              source_table = dynamodb.Table(source_table_name)
              target_table = dynamodb.Table(target_table_name)
              
              # Paginated counts: a single scan page stops at 1 MB, so
              # Select='COUNT' without pagination under-counts large tables.
              # (A full scan consumes read capacity on production: run off-peak;
              # the FIS stop condition watches for throttling.)
              source_count = count_items(source_table)
              target_count = count_items(target_table)
              
              # Allow 5% variance due to timing; an empty source cannot be validated
              if source_count == 0:
                  count_variance = 0.0 if target_count == 0 else 1.0
              else:
                  count_variance = abs(source_count - target_count) / source_count
              integrity_check = source_count > 0 and count_variance <= 0.05
              
              # Sample data integrity check
              source_sample = source_table.scan(Limit=100)['Items']
              target_sample = target_table.scan(Limit=100)['Items']
              
              # Compare sample data structure
              sample_integrity = len(source_sample) > 0 and len(target_sample) > 0
              
              result = {
                  'source_table': source_table_name,
                  'target_table': target_table_name,
                  'source_item_count': source_count,
                  'target_item_count': target_count,
                  'count_variance_percent': round(count_variance * 100, 2),
                  'integrity_check_passed': integrity_check and sample_integrity,
                  # Restore point is chosen by the operator; RPO is evidenced by
                  # the restore succeeding at RecoveryPointDateTime, not assumed.
                  'restore_validated': integrity_check and sample_integrity
              }
              
              print(json.dumps(result, indent=2, default=decimal_default))
              
              # Cleanup test table after validation (re-checked right before the
              # destructive call; IAM also limits DeleteTable to *-pitr-test)
              if integrity_check and sample_integrity:
                  if not target_table.name.endswith(TEST_SUFFIX) or target_table.name == source_table_name:
                      raise ValueError('Refusing to delete a non-test table')
                  target_table.delete()
                  result['test_table_cleaned_up'] = True
              
              return result
          
          def count_items(table):
              """Count items across all scan pages"""
              total = 0
              kwargs = {'Select': 'COUNT'}
              while True:
                  page = table.scan(**kwargs)
                  total += page['Count']
                  if 'LastEvaluatedKey' not in page:
                      return total
                  kwargs['ExclusiveStartKey'] = page['LastEvaluatedKey']
          
          def decimal_default(obj):
              """JSON serializer for Decimal types"""
              if isinstance(obj, Decimal):
                  return float(obj)
              raise TypeError

  RecoveryValidationRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole'
      Policies:
        - PolicyName: DynamoDBValidation
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              # Read-only on the production table
              - Effect: Allow
                Action:
                  - 'dynamodb:Scan'
                  - 'dynamodb:Query'
                  - 'dynamodb:DescribeTable'
                Resource: !Sub 'arn:${AWS::Partition}:dynamodb:${AWS::Region}:${AWS::AccountId}:table/hack23-global-table'
              # DeleteTable ONLY on restore-test tables
              - Effect: Allow
                Action:
                  - 'dynamodb:Scan'
                  - 'dynamodb:Query'
                  - 'dynamodb:DescribeTable'
                  - 'dynamodb:DeleteTable'
                Resource: !Sub 'arn:${AWS::Partition}:dynamodb:${AWS::Region}:${AWS::AccountId}:table/*-pitr-test'

Outputs:
  FisRecoveryTemplateId:
    Description: 'FIS PITR Recovery Template ID'
    Value: !GetAtt DynamoDBPitrRecoveryTemplate.Id

  ValidationFunctionArn:
    Description: 'Recovery Validation Lambda Function ARN'
    Value: !GetAtt RecoveryValidationFunction.Arn
```

## Related ISMS Policies

### Core Disaster Recovery Framework
- [🆘 Disaster Recovery Plan](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Disaster_Recovery_Plan.md) — Complete AWS-native technical recovery strategy
- [🏷 Classification Framework](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/CLASSIFICATION.md) — RTO/RPO requirements and recovery prioritization

### Business Continuity Integration
- [🏢 Business Continuity Plan](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Business_Continuity_Plan.md) — Operational continuity and work area recovery
- [💾 Backup Recovery Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Backup_Recovery_Policy.md) — Data protection and backup validation

### Technical Implementation
- [💻 Asset Register](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Asset_Register.md) — Infrastructure inventory and dependencies
- [🚨 Incident Response Plan](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Incident_Response_Plan.md) — Crisis management and emergency response
- [🌐 Network Security Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Network_Security_Policy.md) — Network recovery and security restoration

### Governance and Compliance
- [🔐 Information Security Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Information_Security_Policy.md) — Overall security governance
- [📊 Security Metrics](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Security_Metrics.md) — Recovery performance measurement

## Compliance Mapping

### ISO 27001:2022
- **A.17.2 Redundancies** - Information processing facilities redundancy
- **A.8.13 Information Backup** - Backup management and testing
- **A.17.1 Business Continuity** - Continuity and disaster recovery integration

### NIST Cybersecurity Framework 2.0
- **RC.RP-1** - Recovery planning processes and procedures executed
- **PR.IP-4** - Backups of information maintained and tested
- **DE.CM-7** - Monitoring for unauthorized changes and recovery validation

### CIS Controls v8.1
- **Control 11.5** - Establish and maintain disaster recovery process
- **Control 11.4** - Establish and maintain isolated instance of recovery data
- **Control 14.9** - Develop and maintain recovery plans

### AWS Well-Architected Framework
- **Reliability Pillar** - Recover from infrastructure or service disruptions
- **Operational Excellence Pillar** - Automated recovery and chaos engineering
- **Security Pillar** - Protect data through backup and recovery

## Key Takeaways

✅ **AWS-Native Automation**: FIS + SSM + Resilience Hub for systematic chaos engineering and recovery validation  
✅ **Multi-Region Resilience**: Cross-region replication and active-active architecture for regional failures  
✅ **Evidence-Based Validation**: Automated chaos experiments with immutable audit trail in S3 Glacier  
✅ **Infrastructure as Code**: CloudFormation-based recovery procedures for consistent, repeatable deployments  
✅ **Continuous Testing**: Monthly chaos experiments for critical systems, quarterly for high-priority systems  
✅ **RTO/RPO Enforcement**: Resilience Hub policies enforce recovery objectives with deployment gating

**Remember**: Disaster recovery is **not just backups**—it's continuous chaos engineering, automated failover, and evidence-based validation ensuring technical resilience through systematic testing.
